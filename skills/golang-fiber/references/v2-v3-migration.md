# Fiber v2 → v3 migration

Upstream ships a migration guide (`https://docs.gofiber.io/next/whats_new/`) and a CLI helper:

```bash
go install github.com/gofiber/cli/fiber@latest
fiber migrate --to v3
```

The CLI rewrites most mechanical changes; the items below need human review.

## Version check first

```bash
grep gofiber go.mod
go list -m github.com/gofiber/fiber/v2 github.com/gofiber/fiber/v3
```

- v3 requires **Go 1.26+**.
- Do not run v2 and v3 imports in the same module; migrate one service at a time.

## Breaking changes that matter in real services

### 1. `c.Context()` changed meaning

| Version | `c.Context()` returns |
| --- | --- |
| v2 | `*fasthttp.RequestCtx` |
| v3 | `context.Context` |

v2 code that passes `c.Context()` to a database or gRPC call was passing a fasthttp context, not a Go one. In v2 the Go context is `c.UserContext()` / `c.SetUserContext(ctx)`; in v3 use `c.Context()`.

```go
// v2
ctx := c.UserContext()
db.WithContext(ctx).Find(&users)

// v3
ctx := c.Context()
db.WithContext(ctx).Find(&users)
```

### 2. Binding API

```go
// v2
var req CreateUserRequest
if err := c.BodyParser(&req); err != nil { ... }
if err := c.QueryParser(&filters); err != nil { ... }
if err := c.ParamsParser(&params); err != nil { ... }

// v3
var req CreateUserRequest
if err := c.Bind().Body(&req); err != nil { ... }
if err := c.Bind().Query(&filters); err != nil { ... }
if err := c.Bind().URI(&params); err != nil { ... }
// or bind everything: c.Bind().All(&req)
```

Available v3 methods include `Body`, `Query`, `URI`, `Form`, `Header`, `Cookie`, `JSON`, `MsgPack`, `CBOR`, `Custom`, `All`; `SkipValidation(true)` opts out of struct validation, and `WithAutoHandling()` turns bind failures into HTTP 400 responses.

### 3. `App.Listen` and TLS

```go
// v2
app.Listen(":3000")
app.ListenTLS(":3443", "cert.pem", "key.pem")

// v3
app.Listen(":3000")
app.Listen(":3443", fiber.ListenConfig{
    TLSConfig: &tls.Config{ /* ... */ },
})
```

`ListenTLS`, `ListenTLSWithCertificate`, `ListenMutualTLS`, and `ListenMutualTLSWithCertificate` were removed. Prefork, startup-message, route-printing, and listener-network options moved into `ListenConfig`.

### 4. `App.Test` signature

```go
// v2
resp, err := app.Test(req, 5000) // milliseconds

// v3
resp, err := app.Test(req) // optional fiber.TestConfig
```

### 5. `app.Static` removed

Use the static middleware from `github.com/gofiber/fiber/v3/middleware/static`.

### 6. `app.Mount` removed

Compose apps with `app.Use` instead.

### 7. Middleware import paths

```go
// v2
import "github.com/gofiber/fiber/v2/middleware/logger"

// v3
import "github.com/gofiber/fiber/v3/middleware/logger"
```

Middleware APIs changed too (logger, cache, session, CSRF, keyauth, proxy, monitor). Read each middleware's v3 docs rather than assuming the config is source-compatible.

### 8. Hooks

- `OnShutdown` was replaced by `OnPreShutdown` / `OnPostShutdown`.
- New: `OnPreStartupMessage`, `OnPostStartupMessage`.
- `Listen` runs in a goroutine when shutdown hooks are used; otherwise `Shutdown` is never reached.

### 9. Behavior changes worth knowing

- Default `ReadBufferSize` / `WriteBufferSize` is now **8192** (was 4096 in v2).
- Request paths are normalized per RFC 3986 before routing; `.` and `..` segments are removed.
- `TrustProxy` was extended: `ProxyHeader` alone no longer trusts forwarded IPs; see `TrustProxyConfig`.
- `StreamRequestBody` changes multipart pre-parsing and `BodyLimit` enforcement.
- `GETOnly`, unknown methods, and malformed requests get stricter protocol-level responses.

## Migration checklist

- [ ] Branch from trunk; do not mix other refactors.
- [ ] Bump `go.mod` to v3 and Go 1.26+.
- [ ] Run `fiber migrate --to v3` and review every diff by hand.
- [ ] Fix all `c.Context()` call sites (the compiler will not catch the semantic change).
- [ ] Port binding to `c.Bind()`.
- [ ] Port middleware imports and configs; check auth, logger, cache, session.
- [ ] Port tests to the new `app.Test` signature.
- [ ] Replace `app.Static`, `app.Mount`, TLS helpers.
- [ ] Run `go build ./...`, `go vet ./...`, `go test ./... -race`.
- [ ] Load-test before/after; v3 router and buffer defaults changed.
- [ ] Deploy canary; watch 4xx/5xx and latency.

## Sources

- Upstream migration guide: `https://docs.gofiber.io/next/whats_new/`
- API docs: `https://docs.gofiber.io/next/api/`
- For exact signatures in your version: `godig symbol doc github.com/gofiber/fiber/v3 <Symbol> -o md`
