# Testing Fiber applications

`app.Test` runs a request through the real router, middleware chain, binder, and error handler without opening a port. Use it for handler/contract tests; use a real listener only when the test depends on actual HTTP behavior (streaming, timeouts, TLS, keep-alive).

## Test app setup

Build the same app the server builds, so tests exercise the production middleware:

```go
func newTestApp(t *testing.T) *fiber.App {
    t.Helper()
    app := fiber.New(fiber.Config{ErrorHandler: errorHandler})
    app.Use(recover.New())
    app.Use(requestid.New())
    registerRoutes(app, testDeps(t)) // same function main uses
    return app
}
```

Do not build a bare `fiber.New()` with only the handler under test unless the test is specifically about the handler in isolation.

## Table-driven handler test

```go
func TestCreateUser(t *testing.T) {
    app := newTestApp(t)

    tests := []struct {
        name       string
        body       string
        wantStatus int
    }{
        {"ok", `{"name":"Ada","email":"ada@example.com"}`, http.StatusCreated},
        {"bad json", `{`, http.StatusBadRequest},
        {"missing name", `{"email":"x@example.com"}`, http.StatusUnprocessableEntity},
        {"duplicate", `{"name":"Ada","email":"ada@example.com"}`, http.StatusConflict},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            req := httptest.NewRequest(http.MethodPost, "/users", strings.NewReader(tt.body))
            req.Header.Set("Content-Type", "application/json")

            resp, err := app.Test(req) // v3: app.Test(req, fiber.TestConfig{...})
            require.NoError(t, err)
            defer resp.Body.Close()

            require.Equal(t, tt.wantStatus, resp.StatusCode)
        })
    }
}
```

## Decoding typed responses

```go
func decodeBody[T any](t *testing.T, resp *http.Response) T {
    t.Helper()
    var out T
    require.NoError(t, json.NewDecoder(resp.Body).Decode(&out))
    return out
}
```

Prefer decoding into the response DTO and asserting fields over comparing raw JSON strings; string comparison breaks on key order and whitespace.

## Middleware and auth failures

Test the chain, not just the handler:

```go
func TestListUsersRequiresAuth(t *testing.T) {
    app := newTestApp(t)
    req := httptest.NewRequest(http.MethodGet, "/users", nil)
    // no Authorization header

    resp, err := app.Test(req)
    require.NoError(t, err)
    defer resp.Body.Close()
    require.Equal(t, http.StatusUnauthorized, resp.StatusCode)
}
```

Cover one failure per guard: missing token, expired token, wrong role, rate limited, not found, invalid input.

## Integration test with a real listener

Use this when the behavior depends on the network stack (timeouts, streaming, TLS, HTTP/2):

```go
func TestServerSmoke(t *testing.T) {
    app := fiber.New()
    app.Get("/health", func(c fiber.Ctx) error { return c.SendString("ok") })

    ln, err := net.Listen("tcp", "127.0.0.1:0")
    require.NoError(t, err)

    go func() { _ = app.Listener(ln) }()
    t.Cleanup(func() { _ = app.Shutdown() })

    resp, err := http.Get("http://" + ln.Addr().String() + "/health")
    require.NoError(t, err)
    defer resp.Body.Close()
    require.Equal(t, http.StatusOK, resp.StatusCode)
}
```

`app.Listener` blocks, so it must run in a goroutine. `Shutdown` waits for in-flight requests; use `ShutdownWithContext` in tests that can hang.

## Goroutine leaks

If the app starts background workers, verify they stop after shutdown:

```go
func TestMain(m *testing.M) {
    goleak.VerifyTestMain(m) // from go.uber.org/goleak
}
```

Fiber/fasthttp may keep internal goroutines alive briefly; add explicit ignores only after observing a real false positive, and document why.

## Version differences in tests

| | v2 | v3 |
| --- | --- | --- |
| Signature | `app.Test(req, msTimeout ...int)` | `app.Test(req, config ...TestConfig)` |
| Timeout | milliseconds as `int` | config; `0` or less disables it |
| Request type | `*http.Request` | `*http.Request` |

Both versions accept `httptest.NewRequest`, so test code mostly ports unchanged.
