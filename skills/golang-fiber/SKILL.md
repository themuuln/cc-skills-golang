---
name: golang-fiber
description: "Build and review HTTP services with Fiber (gofiber/fiber v2 and v3) in Go: app configuration, middleware ordering, routing, binding and validation, error handling, graceful shutdown, app.Test handler tests, production hardening, and the v2-to-v3 migration. Apply when a Go project imports github.com/gofiber/fiber/v2 or /v3, or when writing, reviewing, or debugging Fiber handlers, middleware, routes, or tests."
user-invocable: true
license: MIT
compatibility: Designed for Claude Code, Codex or similar harness. Requires go.
metadata:
  author: themuuln
  version: "1.0.0"
  openclaw:
    emoji: "⚡"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
    install: []
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent AskUserQuestion
paths:
  - "**/*.go"
---

**Persona:** You are a Go backend engineer running Fiber in production. You treat Fiber as its own runtime built on fasthttp, not as net/http with a nicer router, and you know where that difference bites: context, buffer lifetime, proxy IPs, and error handling.

**Modes:**

- **Build mode** — new Fiber routes, handlers, middleware, or a whole service.
- **Review mode** — audit existing Fiber code for correctness, security, and operability.

**First check the version.** Read `go.mod` for `github.com/gofiber/fiber/v2` or `/v3`; the APIs differ. Never mix imports of both major versions in one module. Fiber v3 requires Go 1.26+.

## Mental model: fasthttp, not net/http

Fiber is built on `fasthttp`. Most subtle bugs in Fiber code come from forgetting that:

1. **`fiber.Ctx` and its byte slices are pooled and reused.** `c.Body()`, `c.Params()`, `c.Query()` values may be invalidated after the handler returns. If you retain them (goroutine, cache key, struct field), copy first: `append([]byte(nil), c.Body()...)`, or enable `fiber.Config{Immutable: true}` to trade allocation for safety.
2. **There is no `net/http` request behind it.** `c.Context()` means different things per version (below). net/http middleware must be adapted (`adaptor.HTTPMiddleware`), not passed to `app.Use` directly.
3. **A handler blocks its connection's goroutine.** There is no per-request goroutine to burn. Slow database or upstream calls need deadlines, not just a request timeout in the server config.
4. **fasthttp owns request parsing.** Header limits, body limits, and read timeouts are server-level concerns (`fiber.Config`), not middleware concerns.

### Request-scoped context

| Version | What you use | Signature |
| --- | --- | --- |
| v2 | `c.UserContext()` / `c.SetUserContext(ctx)` | `context.Context` |
| v2 | `c.Context()` | `*fasthttp.RequestCtx` (not a Go context!) |
| v3 | `c.Context()` | `context.Context` |

Pass the Go context into every downstream call (`db.WithContext(ctx)`, gRPC calls, HTTP clients). See `samber/cc-skills-golang@golang-context`.

## App configuration

```go
app := fiber.New(fiber.Config{
    ReadTimeout:  10 * time.Second, // slow headers/bodies
    WriteTimeout: 10 * time.Second,
    IdleTimeout:  60 * time.Second,
    BodyLimit:    1 << 20, // 1 MiB; zero falls back to the 4 MiB default
    ErrorHandler: errorHandler,
    StructValidator: validator, // optional; Fiber has none by default
    // Only behind a proxy you control:
    TrustProxy:  true,
    ProxyHeader: fiber.HeaderXForwardedFor,
})
```

- v3 moved several options into `ListenConfig` (`EnablePrefork`, `DisableStartupMessage`, `EnablePrintRoutes`, `ListenerNetwork`) and extended `TrustProxy` with `TrustProxyConfig`.
- `c.IP()` reads a client-supplied header when `ProxyHeader` is set without `TrustProxy`. Never trust forwarded headers from the open internet.
- Register a `StructValidator` if you rely on `validate` tags during binding; otherwise tags are silently ignored.

## Routing and middleware order

Order is execution order. A sane chain:

```go
app.Use(recover.New())        // never let a panic kill the process
app.Use(requestid.New())
app.Use(logger.New())         // structured logs with request id
app.Use(metricsMiddleware)    // Prometheus/OTel
app.Use(cors.New(cors.Config{AllowOrigins: allowedOrigins}))
app.Use(limiter.New())        // rate limit before expensive work
app.Use(authMiddleware)       // authenticate, then authorize per route
app.Group("/api/v1", func(r fiber.Router) { ... })
```

- Auth belongs before handlers that touch the database; authorization belongs in the handler or a route-level guard.
- Middleware short-circuits by returning an error (or writing a response and returning `nil`). Returning an error and also writing a response double-writes.
- Prefer `app.Group` over prefix strings repeated in every route.
- Do not register a catch-all `app.Use` after routes and expect it to run; middleware runs in registration order, before matching handlers registered later.

## Handlers

```go
func (h *Handler) CreateUser(c fiber.Ctx) error {
    var req CreateUserRequest
    if err := c.Bind().Body(&req); err != nil { // v3; v2: c.BodyParser(&req)
        return fiber.NewError(fiber.StatusBadRequest, "invalid request body")
    }
    if err := h.validate.Struct(req); err != nil {
        return fiber.NewError(fiber.StatusUnprocessableEntity, "validation failed")
    }

    user, err := h.users.Create(c.Context(), req) // v2: c.UserContext()
    if err != nil {
        return err // let the ErrorHandler map it
    }
    return c.Status(fiber.StatusCreated).JSON(user)
}
```

- Keep handlers thin: bind, validate, call the service, map the result. Business logic must be testable without HTTP.
- Return errors instead of writing a status and then returning an error.
- Set status before writing the body (`c.Status(...).JSON(...)`).
- Prefer explicit response DTOs over leaking GORM models.

## Binding and validation

| Task | v2 | v3 |
| --- | --- | --- |
| Body | `c.BodyParser(&dst)` | `c.Bind().Body(&dst)` |
| Query | `c.QueryParser(&dst)` | `c.Bind().Query(&dst)` |
| Path params | `c.ParamsParser(&dst)` | `c.Bind().URI(&dst)` |
| Form | `c.FormParser` / `c.MultipartForm` | `c.Bind().Form(&dst)` |
| Everything | — | `c.Bind().All(&dst)` |
| Headers | `c.ReqHeaderParser(&dst)` | `c.Bind().Header(&dst)` |

- Validate after binding, before any I/O.
- Reject unknown JSON fields when the contract is strict (`json.Decoder` with `DisallowUnknownFields`, or a validator rule).
- `BodyLimit` is enforced by the server; a larger body fails before your handler sees it.
- Remember struct zero values: an omitted bool becomes `false`, an omitted int `0`. Use pointers or `Optional[T]` when "absent" differs from "zero".

## Error handling

```go
func errorHandler(c fiber.Ctx, err error) error {
    var fe *fiber.Error
    if errors.As(err, &fe) {
        return c.Status(fe.Code).JSON(fiber.Map{"error": fe.Message})
    }
    var domainErr *DomainError
    if errors.As(err, &domainErr) {
        return c.Status(domainErr.Status).JSON(fiber.Map{"error": domainErr.Public})
    }
    // Log once, with request id; never leak internals to the client.
    slog.ErrorContext(c.Context(), "unhandled", "err", err, "request_id", requestid.FromContext(c))
    return c.Status(fiber.StatusInternalServerError).JSON(fiber.Map{"error": "internal error"})
}
```

- `fiber.NewError(code, message...)` creates an `*fiber.Error`; the default handler renders it.
- One error path: either the handler writes the response or returns an error, never both.
- Log the internal cause, return a stable public message and code.
- Map domain errors to HTTP codes in one place.

## Testing

Use `app.Test` with `net/http/httptest`; it exercises routing, middleware, binding and the error handler without opening a port.

```go
req := httptest.NewRequest(http.MethodPost, "/users", strings.NewReader(`{"name":"Ada"}`))
req.Header.Set("Content-Type", "application/json")
resp, err := app.Test(req) // v3: app.Test(req, fiber.TestConfig{Timeout: 5*time.Second})
require.NoError(t, err)
require.Equal(t, http.StatusCreated, resp.StatusCode)
```

- v2 signature: `Test(req *http.Request, msTimeout ...int)`; v3: `Test(req *http.Request, config ...TestConfig)`.
- Test through the full app (with middleware) for contract tests; test services directly for business rules.
- Always cover one failure path (bad body, unauthorized, not found), not only the happy path.
- Close response bodies and decode JSON into a typed struct.
- For real HTTP behavior (streaming, timeouts, TLS), start `app.Listener` on `127.0.0.1:0` in the test.

See [Testing](./references/testing.md) for full examples.

## Graceful shutdown

```go
go func() {
    if err := app.Listen(":3000"); err != nil && !errors.Is(err, http.ErrServerClosed) {
        slog.Error("listen", "err", err)
        os.Exit(1)
    }
}()

ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
defer stop()
<-ctx.Done()

shutdownCtx, cancel := context.WithTimeout(context.Background(), 15*time.Second)
defer cancel()
if err := app.ShutdownWithContext(shutdownCtx); err != nil {
    slog.Error("shutdown", "err", err)
}
```

- `Listen` returns an error; handle it (v2 and v3 both return `error`).
- `ShutdownWithContext` does not close keep-alive connections; set `ReadTimeout` so idle connections cannot hold shutdown open.
- Drain background workers and close pools after the server stops.

## Production checklist

- [ ] `recover.New()` first in the chain.
- [ ] Request ID in logs and error responses.
- [ ] Metrics + tracing middleware; health endpoint (`healthcheck.New()`).
- [ ] Timeouts on server and on every outbound call.
- [ ] `BodyLimit` set to the real maximum payload.
- [ ] `TrustProxy`/`ProxyHeader` only behind a known proxy; `c.IP()` is otherwise spoofable.
- [ ] TLS/mTLS via `ListenConfig` (v3) or `ListenTLS` (v2); terminate only where you control it.
- [ ] CORS allowlist, security headers, rate limiting on auth and write endpoints.
- [ ] pprof on a private port, never the public one.
- [ ] No `app.Static` path traversal: use the static middleware with a rooted allowlist.
- [ ] Graceful shutdown wired to SIGTERM/SIGINT.
- [ ] Prefork only when state is process-safe (v3 `SharedStorage` helps).

## Performance

- Fiber's speed comes from fasthttp; copying bodies, formatting JSON repeatedly, and blocking in handlers throw it away.
- Stream large responses (`c.SendStream`, `c.SendStreamWriter`) instead of building giant byte slices.
- Reuse buffers with `sync.Pool` for hot paths; avoid retaining `c` values.
- One JSON encode per response; avoid encode-then-decode round trips.
- Profile before micro-optimizing: `go test -bench . -benchmem`, `pprof`. See `samber/cc-skills-golang@golang-benchmark`.

## Common mistakes

| Mistake | Fix |
| --- | --- |
| Retaining `c.Body()` or `c.Params()` after the handler returns | Copy the bytes, or set `Immutable: true` |
| Treating v2 `c.Context()` as a Go context | It is `*fasthttp.RequestCtx`; use `c.UserContext()` |
| Using `net/http` middleware directly in `app.Use` | Wrap with `adaptor.HTTPMiddleware` |
| Returning an error after writing the response | Choose one error path |
| Trusting `X-Forwarded-For` without `TrustProxy` | Configure `TrustProxy` + `ProxyHeader` only behind your proxy |
| Blocking handler with no timeout | Pass a deadline-bearing context downstream |
| Starting `app.Listen` in the main goroutine and expecting shutdown code to run | Run it in a goroutine |
| Registering pprof on the public listener | Private port or middleware guard |
| Mixing v2 and v3 imports | One major version per module |

## v2 → v3 quick reference

Fiber ships a migration helper: `go install github.com/gofiber/cli/fiber@latest` then `fiber migrate --to v3`.

| Area | v2 | v3 |
| --- | --- | --- |
| Binding | `c.BodyParser` / `c.QueryParser` / `c.ParamsParser` | `c.Bind().Body` / `.Query` / `.URI` / `.All` |
| Go context | `c.UserContext()` / `c.SetUserContext()` | `c.Context()` |
| `c.Context()` | `*fasthttp.RequestCtx` | `context.Context` |
| `App.Listen` | `Listen(addr string)` | `Listen(addr string, config ...ListenConfig)` |
| `App.Test` | `Test(req, msTimeout ...int)` | `Test(req, config ...TestConfig)` |
| Static files | `app.Static(...)` | static middleware |
| `app.Mount` | available | removed; use `app.Use` |
| TLS | `ListenTLS`, `ListenMutualTLS` | `app.Listen` with `ListenConfig` |
| Middleware import | `fiber/v2/middleware/...` | `fiber/v3/middleware/...` |
| Shutdown hooks | `OnShutdown` | `OnPreShutdown` / `OnPostShutdown` |
| Read/Write buffer default | 4096 | 8192 |
| Minimum Go | older | 1.26+ |

See [v2 → v3 migration](./references/v2-v3-migration.md) for details and a checklist.

## Cross-references

- → See `samber/cc-skills-golang@golang-context` for request-scoped contexts and cancellation.
- → See `samber/cc-skills-golang@golang-error-handling` for wrapping and domain errors.
- → See `samber/cc-skills-golang@golang-testing` for table-driven tests and goleak.
- → See `samber/cc-skills-golang@golang-observability` for slog, metrics, and tracing middleware.
- → See `samber/cc-skills-golang@golang-security` for input validation and headers.
- → See `samber/cc-skills-golang@golang-database` for GORM/pgx calls from handlers.
- → See `samber/cc-skills-golang@golang-grpc` when the Fiber API delegates to gRPC services.
