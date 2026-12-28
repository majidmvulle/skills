---
name: go-conventions
description: "Conventions for writing, reviewing and refactoring Go code (Go 1.27): naming, errors, concurrency, interfaces, testing with mockgen, sqlc, security and observability. Use when working on any .go file or Go module."
metadata:
  version: 4.0.0
  go: "1.27"
  sources: Effective Go, Uber Go Style Guide, Go release notes up to 1.27, standard library documentation
---

# Go Conventions

Follow these when writing, refactoring or reviewing Go. A project's own rules (such as its `AGENTS.md`) take precedence.

## 1. Core Philosophy & Style

### Simplicity First
- **Idiomatic Go:** Write code that is simple, readable, and maintainable. Favor clarity over cleverness.
- **Less is More:** Solve problems with the smallest amount of code that remains clear. Avoid abstractions until they're needed.
- **Errors are Values:** Treat errors as normal return values, not exceptional conditions.

### Code Formatting & Organization
- **Formatting:** All code MUST pass `gofmt` (or `gofumpt` for stricter formatting). Use `goimports` for automatic import management.
- **Linting:** Code must pass `golangci-lint` with a strict ruleset including `gosec`, `gocritic`, and `revive`.
- **Standard Project Layout:**
  ```
  myproject/
  ├── cmd/              # Main applications (one subdir per binary)
  │   └── server/
  │       └── main.go
  ├── internal/         # Private application & library code
  │   ├── config/
  │   ├── handler/
  │   └── service/
  ├── pkg/              # Public library code (use sparingly)
  ├── api/              # OpenAPI/Protobuf definitions
  ├── web/              # Web assets (if applicable)
  ├── scripts/          # Build/deployment scripts
  ├── go.mod
  └── go.work          # For multi-module development
  ```

### Import Grouping
Group imports into THREE blocks separated by blank lines:
```go
import (
    // 1. Standard library
    "context"
    "log/slog"
    "uuid"

    // 2. External dependencies
    "golang.org/x/sync/errgroup"

    // 3. Internal packages
    "github.com/myorg/myproject/internal/config"
    "github.com/myorg/myproject/pkg/validator"
)
```

## 2. Naming Conventions (Strict Enforcement)

### Variable & Function Names
- **Scope-Based Length:** 
  - Loop counters: `i`, `j`, `k`
  - Common types: `r` (*http.Request), `w` (http.ResponseWriter), `ctx` (context.Context)
  - Longer scopes: descriptive names (`userRepository`, `transactionID`)
- **MixedCaps Only:** Use `camelCase` for internal, `PascalCase` for exported. NEVER use `snake_case`.
- **Acronyms:** Keep them in same case (`userID`, `HTTPServer`, `URLPath` not `userId`, `HttpServer`)

### Special Rules
- **NO Getter Prefixes:**
  ```go
  // ❌ Bad
  func (u *User) GetName() string
  func (u *User) GetEmail() string
  
  // ✅ Good
  func (u *User) Name() string
  func (u *User) Email() string
  ```

- **Interface Naming:**
  - Single-method: end in `-er` (`Reader`, `Writer`, `Stringer`, `Closer`)
  - Multi-method: descriptive name (`UserRepository`, `PaymentProcessor`)
  - Avoid generic names like `Manager`, `Helper`, `Util`

- **Package Names:**
  - Short, single word, lowercase, no underscores
  - Good: `http`, `user`, `auth`, `payment`
  - Bad: `http_util`, `userManagement`, `Auth_Package`

## 3. Error Handling (Critical Priority)

### Error Checking Pattern
```go
// ✅ Always handle errors immediately
if err := doSomething(); err != nil {
    return fmt.Errorf("failed to do something: %w", err)
}
// Success path continues unindented

// ❌ Never nest success in else
if err := doSomething(); err == nil {
    // success logic nested
} else {
    return err
}
```

### Error Wrapping & Context
- **Always wrap errors** with `%w` to maintain error chain:
  ```go
  if err := db.Query(ctx, query); err != nil {
      return fmt.Errorf("query user %s: %w", userID, err)
  }
  ```

- **Use `errors.Is()` and `errors.AsType()`** for error checking (`errors.AsType` replaces `errors.As` in new code):
  ```go
  if errors.Is(err, sql.ErrNoRows) {
      return ErrUserNotFound
  }
  
  if validationErr, ok := errors.AsType[*ValidationError](err); ok {
      return handleValidationError(validationErr)
  }
  ```

### Sentinel Errors
Define package-level error variables for domain errors:
```go
var (
    ErrUserNotFound     = errors.New("user not found")
    ErrInvalidInput     = errors.New("invalid input")
    ErrUnauthorized     = errors.New("unauthorized")
    ErrAlreadyClaimed   = errors.New("job already claimed")
)
```

### Database Concurrency & Conflict Error Classification
When updating single-claimer resources or preventing race conditions:
```go
// 1. Use conditional atomic updates rather than pre-checking with separate SELECTs:
// UPDATE jobs SET claimed_at = now() WHERE id = $1 AND claimed_at IS NULL RETURNING *;

// 2. Classify pgx.ErrNoRows on atomic conditional updates as domain conflict (409) rather than generic 500:
_, err := qtx.ClaimJob(ctx, jobID)
if err != nil {
    if errors.Is(err, pgx.ErrNoRows) {
        return ErrAlreadyClaimed
    }
    return fmt.Errorf("claim job %s: %w", jobID, err)
}
```

### Custom Error Types
For errors needing additional context:
```go
type ValidationError struct {
    Field   string
    Message string
    Err     error
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("validation failed on field %s: %s", e.Field, e.Message)
}

func (e *ValidationError) Unwrap() error {
    return e.Err
}
```

### Panic Usage
- **NEVER panic in library code or request handlers**
- **ONLY acceptable in:**
  - `init()` for unrecoverable startup failures
  - `main()` for configuration errors before server start
  - Test code with `t.Fatal()` or `panic()` for setup failures

## 4. Concurrency & Context Management

### Context as First Argument
```go
// ✅ Context is ALWAYS the first parameter
func FetchUser(ctx context.Context, id string) (*User, error)

// ❌ Never bury context in structs or skip it
func FetchUser(id string) (*User, error)
```

### Context Usage Patterns
```go
// Timeout contexts
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

// Cancellation
ctx, cancel := context.WithCancel(context.Background())
defer cancel()

// Values (use sparingly, only for request-scoped data)
ctx = context.WithValue(ctx, keyRequestID, uuid.New().String()) // standard library uuid
```

### Goroutine Management
```go
// ✅ Always know how goroutines will stop
func (s *Server) Start(ctx context.Context) error {
    errCh := make(chan error, 1)
    
    go func() {
        errCh <- s.httpServer.ListenAndServe()
    }()
    
    select {
    case err := <-errCh:
        return err
    case <-ctx.Done():
        return s.httpServer.Shutdown(context.Background())
    }
}

// ❌ Never launch unmanaged goroutines
go doSomething() // How will this stop? When? Leaks!
```

### Channel vs Mutex Guidelines
- **Use Channels for:**
  - Transferring ownership of data
  - Distributing work to workers
  - Signaling completion or cancellation
  
- **Use sync.Mutex for:**
  - Guarding internal state (caches, counters)
  - Short critical sections
  - When you need to lock multiple fields together

### Synchronization Patterns
```go
// Bounded concurrency that returns the first error and cancels the rest.
func processItems(ctx context.Context, items []Item) error {
    g, ctx := errgroup.WithContext(ctx)
    g.SetLimit(10)

    for _, item := range items {
        g.Go(func() error {
            return process(ctx, item)
        })
    }

    return g.Wait()
}

// When there are no errors to collect, use WaitGroup.Go (no Add or Done).
var wg sync.WaitGroup
for _, item := range items {
    wg.Go(func() { warmCache(item) })
}
wg.Wait()
```

## 5. Modern Go Features (up to Go 1.27)

### Structured Logging with log/slog
```go
import "log/slog"

// Initialize with JSON handler for production
logger := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
    Level: slog.LevelInfo,
    AddSource: true,
}))

// Log with structured attributes
logger.Info("processing request",
    "user_id", userID,
    "request_id", requestID,
    "duration_ms", duration.Milliseconds(),
)

// Log errors with context
logger.Error("failed to fetch user",
    "error", err,
    "user_id", userID,
)

// Log groups for related fields
logger.Info("request completed",
    slog.Group("request",
        "method", r.Method,
        "path", r.URL.Path,
        "remote_addr", r.RemoteAddr,
    ),
    slog.Group("response",
        "status", statusCode,
        "duration_ms", duration.Milliseconds(),
    ),
)
```

### Generics (Type Parameters)
```go
// Generic container types
type Stack[T any] struct {
    items []T
}

func (s *Stack[T]) Push(item T) {
    s.items = append(s.items, item)
}

func (s *Stack[T]) Pop() (T, bool) {
    if len(s.items) == 0 {
        var zero T
        return zero, false
    }
    item := s.items[len(s.items)-1]
    s.items = s.items[:len(s.items)-1]
    return item, true
}

// Generic utility functions
func Map[T, U any](slice []T, fn func(T) U) []U {
    result := make([]U, len(slice))
    for i, v := range slice {
        result[i] = fn(v)
    }
    return result
}

// Constraint interfaces
type Numeric interface {
    ~int | ~int64 | ~float64
}

func Sum[T Numeric](values []T) T {
    var sum T
    for _, v := range values {
        sum += v
    }
    return sum
}
```

### Built-in Functions (Go 1.21+)
```go
// min, max, clear
maxVal := max(10, 20, 30) // 30
minVal := min(1.5, 2.3, 0.8) // 0.8

// Clear maps and slices (efficient zeroing)
m := map[string]int{"a": 1, "b": 2}
clear(m) // Removes all entries

s := []int{1, 2, 3, 4, 5}
clear(s) // Zeros all elements, keeps capacity
```

### Iterators (Go 1.23)
```go
import "iter"

// Custom iterator
func Fibonacci(n int) iter.Seq[int] {
    return func(yield func(int) bool) {
        a, b := 0, 1
        for i := 0; i < n; i++ {
            if !yield(a) {
                return
            }
            a, b = b, a+b
        }
    }
}

// Usage
for num := range Fibonacci(10) {
    fmt.Println(num)
}

// Iterator adapter
func Filter[T any](seq iter.Seq[T], keep func(T) bool) iter.Seq[T] {
    return func(yield func(T) bool) {
        for v := range seq {
            if keep(v) && !yield(v) {
                return
            }
        }
    }
}

// Prefer the standard iterators before writing your own
for part := range strings.SplitSeq(csv, ",") {
    handle(part)
}
keys := slices.Sorted(maps.Keys(m))
```

### Enhanced net/http ServeMux (Go 1.22)
```go
// Method and path patterns
mux := http.NewServeMux()

// HTTP method matching
mux.HandleFunc("GET /users/{id}", handleGetUser)
mux.HandleFunc("POST /users", handleCreateUser)
mux.HandleFunc("DELETE /users/{id}", handleDeleteUser)

// Wildcard patterns
mux.HandleFunc("GET /static/{path...}", handleStaticFiles)

// Extract path parameters
func handleGetUser(w http.ResponseWriter, r *http.Request) {
    id := r.PathValue("id")
    // Use id...
}
```

### Added in Go 1.24 to 1.27
Use these in new code. Check the `go` line in `go.mod` first.

| Use | Instead of | Since |
|---|---|---|
| `for b.Loop()` | `for i := 0; i < b.N; i++` | 1.24 |
| `t.Context()` | `context.Background()` in tests | 1.24 |
| `json:",omitzero"` | `omitempty` on `time.Time` and structs | 1.24 |
| `tool` directives and `go tool <name>` | a `tools.go` file of blank imports | 1.24 |
| `os.OpenRoot` | hand-written path sanitising | 1.24 |
| `wg.Go(f)` | `wg.Add(1)` plus `defer wg.Done()` | 1.25 |
| `synctest.Test` | sleeps in concurrency tests | 1.25 |
| `http.CrossOriginProtection` | CSRF tokens for browser requests | 1.25 |
| `new(expr)` | `ptr(v)` helpers | 1.26 |
| `errors.AsType[E](err)` | `errors.As(err, &target)` | 1.26 |
| `httputil.ReverseProxy.Rewrite` | the deprecated `Director` | 1.26 |
| `go fix ./...` | hand-migrating to newer idioms | 1.26 |
| `uuid` (standard library) | a third-party UUID module, in new code | 1.27 |
| `strings.CutLast`, `bytes.CutLast` | `LastIndex` plus slicing | 1.27 |

- **Generic methods** are allowed from 1.27. Interface methods still cannot have type parameters.
- **JSON:** from 1.27 `encoding/json` runs on the v2 implementation. `encoding/json/v2` is available, and rejects invalid UTF-8 and duplicate names by default.
- **Containers:** from 1.25 `GOMAXPROCS` follows the cgroup CPU limit, so do not add a library or env var for that.

## 6. Performance & Memory Optimization

### Slice & Map Pre-allocation
```go
// ✅ Pre-allocate when size is known
users := make([]User, 0, len(userIDs)) // Capacity specified
for _, id := range userIDs {
    users = append(users, fetchUser(id))
}

// ✅ Pre-allocate maps
cache := make(map[string]string, expectedSize)

// ❌ Growing incrementally is expensive
var users []User // Causes multiple allocations
```

### String Building
```go
// ✅ Use strings.Builder for concatenation
var builder strings.Builder
builder.Grow(estimatedSize) // Pre-allocate
for _, s := range items {
    builder.WriteString(s)
    builder.WriteString("\n")
}
result := builder.String()

// ❌ Don't concatenate with +
result := ""
for _, s := range items {
    result += s + "\n" // Allocates on every iteration
}
```

### Pointer vs Value Semantics
```go
// Use pointers for:
// - Large structs (>64 bytes)
// - Mutable state
// - Shared state

type LargeConfig struct { /* many fields */ }

func ProcessConfig(cfg *LargeConfig) { /* ... */ }

// Use values for:
// - Small types
// - Immutable data
// - When copying is cheap

type Point struct {
    X, Y int
}

func Distance(p1, p2 Point) float64 { /* ... */ }
```

### Avoid Interface Conversions
```go
// ✅ Accept specific types when possible
func ProcessUsers(users []User) error

// ❌ Avoid any unless truly needed
func ProcessUsers(users []any) error
```

### Defer Performance
```go
// ✅ Defer is fine for most cases
defer file.Close()

// ⚠️ In hot loops, defer can have overhead
// Manually call cleanup if profiling shows issues
for _, file := range files {
    f, err := os.Open(file)
    if err != nil {
        continue
    }
    processFile(f)
    f.Close() // Don't defer in loop
}
```

## 7. Interface Design

### Accept Interfaces, Return Structs
```go
// ✅ Accept minimal interface
type UserStore interface {
    Get(ctx context.Context, id string) (*User, error)
}

func NewUserService(store UserStore) *UserService {
    return &UserService{store: store}
}

// ✅ Return concrete type
func NewUserStore(db *sql.DB) *PostgresUserStore {
    return &PostgresUserStore{db: db}
}
```

### Keep Interfaces Small
```go
// ✅ Single responsibility
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}

type Closer interface {
    Close() error
}

// ✅ Compose when needed
type ReadWriteCloser interface {
    Reader
    Writer
    Closer
}

// ❌ Too many methods
type DataStore interface {
    Create(ctx context.Context, data any) error
    Read(ctx context.Context, id string) (any, error)
    Update(ctx context.Context, id string, data any) error
    Delete(ctx context.Context, id string) error
    List(ctx context.Context, filters map[string]any) ([]any, error)
    Count(ctx context.Context) (int, error)
    // ... 10 more methods
}
```

### Define Interfaces at Usage Site
```go
// ✅ Define interface where you need it
package handler

type UserGetter interface {
    GetUser(ctx context.Context, id string) (*User, error)
}

func (h *Handler) HandleGetUser(store UserGetter) http.HandlerFunc {
    // Implementation
}

// ❌ Don't define interfaces in implementation package
package store

type UserStorer interface {
    GetUser(ctx context.Context, id string) (*User, error)
    // This couples the interface to the implementation
}
```

### Functional Options for Optional Dependencies
Use options for dependencies that production code sets optionally. Never add an option, setter or hook that only a test would call.
```go
type Service struct {
    logger *slog.Logger
}

type Option func(*Service)

// WithLogger is called by main() to replace the default logger.
func WithLogger(logger *slog.Logger) Option {
    return func(s *Service) {
        s.logger = logger
    }
}

func NewService(opts ...Option) *Service {
    s := &Service{logger: slog.Default()}
    for _, opt := range opts {
        opt(s)
    }
    return s
}
```

## 8. Testing Best Practices

### Table-Driven Tests
```go
func TestCalculateDiscount(t *testing.T) {
    tests := []struct {
        name           string
        price          float64
        discountPct    float64
        expectedResult float64
        expectError    bool
    }{
        {
            name:           "standard discount",
            price:          100.0,
            discountPct:    10.0,
            expectedResult: 90.0,
            expectError:    false,
        },
        {
            name:           "invalid negative price",
            price:          -100.0,
            discountPct:    10.0,
            expectedResult: 0,
            expectError:    true,
        },
        {
            name:           "discount over 100%",
            price:          100.0,
            discountPct:    150.0,
            expectedResult: 0,
            expectError:    true,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result, err := CalculateDiscount(tt.price, tt.discountPct)
            
            if tt.expectError {
                if err == nil {
                    t.Errorf("expected error but got none")
                }
                return
            }
            
            if err != nil {
                t.Errorf("unexpected error: %v", err)
            }
            
            if result != tt.expectedResult {
                t.Errorf("got %v, want %v", result, tt.expectedResult)
            }
        })
    }
}
```

### Test Package Naming (Strict External `*_test` Rule)
- **Always use `package <pkg>_test`:** All unit and integration test files MUST declare `package <pkg>_test`. This enforces clean black-box testing against the exported API and matches the Go standard library convention.
- **Never use white-box test packages:** Do not define tests inside the implementation package `package <pkg>`. Never add `export_test.go`, exported helpers or options so a test can reach internals: test through the public API and fake the external boundary (for example with `httptest`).

```go
// ✅ Always use external test package (*_test)
package user_test

import (
    "context"
    "testing"

    "github.com/myorg/myproject/internal/user"
)

func TestUserService(t *testing.T) {
    // Tests public API only
}
```

### Test Fixtures & Helpers
```go
// Helper functions
func newTestDB(t *testing.T) *sql.DB {
    t.Helper() // Marks this as helper for better error reporting
    
    db, err := sql.Open("sqlite3", ":memory:") // needs a blank-imported driver
    if err != nil {
        t.Fatalf("failed to open test db: %v", err)
    }
    
    t.Cleanup(func() {
        db.Close()
    })
    
    return db
}

// Use t.Cleanup instead of defer
func TestWithCleanup(t *testing.T) {
    db := newTestDB(t)
    // No need for defer db.Close(), handled by t.Cleanup
}
```

### Mocking & Interfaces: Mandatory `mockgen` via `go generate`
- **ALWAYS use MockGen:** All test doubles, stubs, and mocks MUST be generated using `mockgen` (from `go.uber.org/mock/mockgen`).
- **NEVER use manual stubs:** Never write handwritten `fake*`, `stub*`, `mock*` struct doubles, or stub methods containing `panic("unexpected...")` or `errors.New("not implemented")`.
- **Package name MUST be `<pkg>_test`:** Mock files MUST be generated into the external test package with `-package=<pkg>_test` so they seamlessly integrate with `*_test.go` test files.
- **Always use `//go:generate`:** Embed the `mockgen` command as a `//go:generate` directive in the Go source file where the interface is defined.
- **Generate via `go generate ./...`:** Run code generation using `go generate ./...` (or the project's Make target), never via unscripted ad-hoc CLI commands.

#### Step 1: Define Interface and `//go:generate` Directive in Source File
```go
// internal/user/service.go
package user

import "context"

//go:generate mockgen -source=service.go -destination=mocks_user_service_test.go -package=user_test

type userStore interface {
    Get(ctx context.Context, id string) (*User, error)
    Save(ctx context.Context, u *User) error
}

type Service struct {
    store userStore
}

func NewService(store userStore) *Service {
    return &Service{store: store}
}

func (s *Service) GetUser(ctx context.Context, id string) (*User, error) {
    return s.store.Get(ctx, id)
}
```

#### Step 2: Run Code Generation
```bash
go generate ./...
```

#### Step 3: Use Generated GoMock in `*_test.go`
```go
// internal/user/service_test.go
package user_test

import (
    "context"
    "testing"

    "github.com/myorg/myproject/internal/user"
    "go.uber.org/mock/gomock"
)

func TestService_GetUser(t *testing.T) {
    t.Parallel()

    ctrl := gomock.NewController(t)
    mockStore := NewMockuserStore(ctrl)

    mockStore.EXPECT().
        Get(gomock.Any(), "123").
        Return(&user.User{ID: "123", Name: "Test User"}, nil)

    svc := user.NewService(mockStore)
    u, err := svc.GetUser(t.Context(), "123")
    if err != nil {
        t.Fatalf("unexpected error: %v", err)
    }

    if u.Name != "Test User" {
        t.Errorf("got name %q, want %q", u.Name, "Test User")
    }
}
```

### Benchmark Tests
```go
func BenchmarkProcessData(b *testing.B) {
    data := generateTestData(1000)

    for b.Loop() { // setup above is not timed
        ProcessData(data)
    }
}

// With sub-benchmarks
func BenchmarkProcessing(b *testing.B) {
    for _, size := range []int{10, 100, 1000, 10000} {
        b.Run(fmt.Sprintf("size=%d", size), func(b *testing.B) {
            data := generateTestData(size)

            for b.Loop() {
                ProcessData(data)
            }
        })
    }
}
```

## 9. Dependency Management & Modules

### Module Best Practices
```go
// go.mod
module github.com/myorg/myproject

go 1.27

require golang.org/x/sync v0.17.0

// Developer tools are tracked here too: go get -tool <package>

// Use semantic versioning
// - Patch version changes (v1.2.3 -> v1.2.4): bug fixes
// - Minor version changes (v1.2.3 -> v1.3.0): new features, backwards compatible
// - Major version changes (v1.2.3 -> v2.0.0): breaking changes
```

### Workspace Mode (go.work)
```go
// go.work - for local multi-module development
go 1.27

use (
    ./service-a
    ./service-b
    ./shared-lib
)

// Don't commit go.work to version control
// Add to .gitignore
```

### Dependency Security
```bash
# Check for vulnerabilities
go install golang.org/x/vuln/cmd/govulncheck@latest
govulncheck ./...

# Update dependencies
go get -u ./...
go mod tidy

# Verify dependencies
go mod verify
```

## 10. Security Best Practices

### Input Validation
```go
import "github.com/go-playground/validator/v10"

type CreateUserRequest struct {
    Email    string `json:"email" validate:"required,email"`
    Username string `json:"username" validate:"required,min=3,max=32,alphanum"`
    Age      int    `json:"age" validate:"required,gte=18,lte=120"`
}

var validate = validator.New()

func ValidateRequest(req CreateUserRequest) error {
    if err := validate.Struct(req); err != nil {
        return fmt.Errorf("validation failed: %w", err)
    }
    return nil
}
```

### SQL Injection Prevention
```go
// ✅ Always use parameterized queries
func GetUser(ctx context.Context, db *sql.DB, id string) (*User, error) {
    query := "SELECT id, name, email FROM users WHERE id = $1" // PostgreSQL placeholder
    row := db.QueryRowContext(ctx, query, id)
    
    var user User
    err := row.Scan(&user.ID, &user.Name, &user.Email)
    return &user, err
}

// ❌ NEVER concatenate user input into queries
func GetUserUnsafe(ctx context.Context, db *sql.DB, id string) (*User, error) {
    query := "SELECT id, name, email FROM users WHERE id = " + id // VULNERABLE!
    // ...
}
```

### Secrets Management
```go
import "os"

// ✅ Use environment variables or secret management systems
func LoadConfig() (*Config, error) {
    dbPassword := os.Getenv("DB_PASSWORD")
    if dbPassword == "" {
        return nil, errors.New("DB_PASSWORD not set")
    }
    
    return &Config{
        DBPassword: dbPassword,
    }, nil
}

// ❌ NEVER hardcode secrets
const dbPassword = "supersecret123" // NEVER DO THIS
```

### Rate Limiting
```go
import "golang.org/x/time/rate"

type rateLimitedHandler struct {
    limiter *rate.Limiter
    handler http.Handler
}

func (h *rateLimitedHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    if !h.limiter.Allow() {
        http.Error(w, "rate limit exceeded", http.StatusTooManyRequests)
        return
    }
    h.handler.ServeHTTP(w, r)
}

func NewRateLimitedHandler(rps int, handler http.Handler) http.Handler {
    return &rateLimitedHandler{
        limiter: rate.NewLimiter(rate.Limit(rps), rps*2),
        handler: handler,
    }
}
```

## 11. Observability & Telemetry

### Structured Logging
```go
// Add request context to logger
func withRequestLogger(ctx context.Context, logger *slog.Logger, r *http.Request) context.Context {
    requestLogger := logger.With(
        "request_id", r.Header.Get("X-Request-ID"),
        "method", r.Method,
        "path", r.URL.Path,
        "remote_addr", r.RemoteAddr,
    )
    return context.WithValue(ctx, keyLogger, requestLogger)
}

func loggerFromContext(ctx context.Context) *slog.Logger {
    if logger, ok := ctx.Value(keyLogger).(*slog.Logger); ok {
        return logger
    }
    return slog.Default()
}
```

### Metrics (Prometheus)
```go
import (
    "github.com/prometheus/client_golang/prometheus"
    "github.com/prometheus/client_golang/prometheus/promauto"
)

type responseRecorder struct {
    http.ResponseWriter
    statusCode int
}

func (r *responseRecorder) WriteHeader(code int) {
    r.statusCode = code
    r.ResponseWriter.WriteHeader(code)
}

var (
    httpRequestsTotal = promauto.NewCounterVec(
        prometheus.CounterOpts{
            Name: "http_requests_total",
            Help: "Total number of HTTP requests",
        },
        []string{"method", "route", "status"},
    )
    
    httpRequestDuration = promauto.NewHistogramVec(
        prometheus.HistogramOpts{
            Name:    "http_request_duration_seconds",
            Help:    "HTTP request duration in seconds",
            Buckets: prometheus.DefBuckets,
        },
        []string{"method", "route"},
    )
)

func metricsMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        
        rec := &responseRecorder{ResponseWriter: w, statusCode: 200}
        next.ServeHTTP(rec, r)
        
        duration := time.Since(start).Seconds()
        
        // Label with the matched route, never r.URL.Path: IDs in paths
        // would create a new time series per request. ServeMux sets Pattern.
        httpRequestsTotal.WithLabelValues(
            r.Method,
            r.Pattern,
            strconv.Itoa(rec.statusCode),
        ).Inc()
        
        httpRequestDuration.WithLabelValues(
            r.Method,
            r.Pattern,
        ).Observe(duration)
    })
}
```

### Distributed Tracing
```go
import (
    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/attribute"
)

func processOrder(ctx context.Context, orderID string) error {
    tracer := otel.Tracer("order-service")
    ctx, span := tracer.Start(ctx, "processOrder")
    defer span.End()
    
    span.SetAttributes(
        attribute.String("order.id", orderID),
    )
    
    if err := validateOrder(ctx, orderID); err != nil {
        span.RecordError(err)
        return err
    }
    
    return nil
}
```

## 12. Common Anti-Patterns to Avoid

### ❌ Goroutine Leaks
```go
// BAD: Goroutine never stops
func BadExample() {
    ch := make(chan int)
    go func() {
        for {
            // No way to stop this!
            process(<-ch)
        }
    }()
}

// GOOD: Goroutine can be stopped
func GoodExample(ctx context.Context) {
    ch := make(chan int)
    go func() {
        for {
            select {
            case v := <-ch:
                process(v)
            case <-ctx.Done():
                return
            }
        }
    }()
}
```

### ❌ Premature Optimization
```go
// BAD: Complex optimization without measurement
func processItems(items []Item) []Result {
    // Overly complex concurrent processing
    // when sequential would be fine
}

// GOOD: Start simple, profile, then optimize
func processItems(items []Item) []Result {
    results := make([]Result, len(items))
    for i, item := range items {
        results[i] = process(item)
    }
    return results
}
// If profiling shows this is slow, THEN optimize
```

### ❌ Empty Interface Abuse
```go
// BAD: Loses type safety
func Process(data interface{}) interface{} {
    // Requires type assertions everywhere
}

// GOOD: Use generics or specific types
func Process[T any](data T) T {
    // Type safe
}
```

## 13. Code Review Checklist

Before submitting code, verify:

- [ ] All errors are handled explicitly
- [ ] Errors are wrapped with context using `%w`
- [ ] Context is first parameter in functions that do I/O or wait
- [ ] No goroutine leaks (all goroutines can be stopped)
- [ ] Slices/maps pre-allocated when size is known
- [ ] Defer called immediately after resource acquisition
- [ ] Interfaces are small and defined at usage site
- [ ] Tests are table-driven with subtests
- [ ] No hardcoded secrets or credentials
- [ ] Logging uses structured logging (slog)
- [ ] Exported identifiers have doc comments
- [ ] Code passes `golangci-lint` without warnings
- [ ] go.mod is tidy (`go mod tidy`)
- [ ] No TODO comments without issue numbers

## 14. Documentation Standards

### Package Documentation
```go
// Package user provides user management functionality including
// authentication, profile management, and user data storage.
//
// Example usage:
//
//     store := user.NewPostgresStore(db)
//     service := user.NewService(store, logger)
//     u, err := service.GetUser(ctx, "user-123")
//
package user
```

### Function Documentation
```go
// GetUser retrieves a user by their unique identifier.
// It returns ErrUserNotFound if no user exists with the given ID.
//
// The context is used for cancellation and timeout control.
func GetUser(ctx context.Context, id string) (*User, error) {
    // Implementation
}
```

### Exported Types
```go
// User represents a registered user in the system.
// All fields are immutable after creation except LastLoginAt.
type User struct {
    // ID is the unique identifier for this user
    ID string
    
    // Email is the user's email address (unique)
    Email string
    
    // CreatedAt is when the user account was created
    CreatedAt time.Time
    
    // LastLoginAt tracks the most recent login (may be zero)
    LastLoginAt time.Time
}
```

## 15. Build Tags & Conditional Compilation

```go
//go:build integration

package user_test

// This file only compiles when: go test -tags=integration
```

```go
//go:build linux && amd64

package platform

// Platform-specific code
```

## 16. Database Access & SQLC

### File Organization
- **Directory Structure:** Place SQL queries in `internal/repository/queries/{entity}/`.
- **File Naming:** Use one SQL file per entity, named `{entity}.sql` (e.g., `users/users.sql`).

### Naming Conventions (Strict Enforcement)
- **Single Retrieval:** `Get{Entity}` (e.g., `GetUser`, `GetProject`) for fetching a single record by ID or unique key. Returns `:one`.
- **Collection Retrieval:** `List{Entities}` (e.g., `ListUsers`, `ListProjects`) for fetching multiple records with filtering/pagination. Returns `:many`.
- **Modifications:**
  - `Create{Entity}` (returns `:one`)
  - `Update{Entity}` (returns `:one` or `:exec`)
  - `Delete{Entity}` (returns `:exec`)
- **Batch Operations:** `Batch{Action}{Entities}` (e.g., `BatchCreateUsers`).
- **Counting:** `Count{Entities}`.

### Query Best Practices
- **Explicit Columns:** Prefer selecting specific columns over `SELECT *` for clarity and performance, though `SELECT *` is acceptable in `sqlc` as it ensures type safety.
- **Named Arguments:** Use `sqlc.arg('name')` for clearer parameter binding in complex queries.
- **Nullable Arguments:** Use `sqlc.narg('name')` for nullable parameters.
- **Partial Updates:** Use `COALESCE(sqlc.narg('field'), field)` to allow partial updates where `null` input means "no change".
  ```sql
  -- name: UpdateUser :one
  UPDATE users
  SET
      name = COALESCE(sqlc.narg('name'), name),
      email = COALESCE(sqlc.narg('email'), email)
  WHERE id = sqlc.arg('id')
  RETURNING *;
  ```
- **Returning Data:** Use `RETURNING *` for `INSERT` and `UPDATE` queries to get the generated fields (IDs, timestamps) immediately.

### Go Integration
- **Use Generated Interface:** Always depend on the generated `Querier` interface, not the concrete `Queries` struct, to enable mocking.
  ```go
  type Service struct {
      q gen.Querier
  }
  ```
- **Transaction Management:** `WithTx` is a method on the generated `*Queries`, not on `Querier`. Start transactions where you hold `*gen.Queries`.
- **Error Handling:** Handle `pgx.ErrNoRows` explicitly.
- **Type Mapping:** Rely on generated types in `internal/repository/gen`.

## Summary

Modern Go development prioritizes:
1. **Simplicity** over cleverness
2. **Explicit error handling** over exceptions
3. **Small interfaces** over large abstractions
4. **Composition** over inheritance
5. **Concurrency** with proper lifecycle management
6. **Testing** as first-class concern
7. **Security** by default
8. **Observability** built-in

Follow these guidelines to write Go code that is maintainable, performant, and idiomatic.
