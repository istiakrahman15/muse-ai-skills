---
name: go-pro
description: Write idiomatic Go: goroutines and channels, error wrapping, modules, net/http services, and testing. Use when writing, reviewing, or debugging Go code, CLIs, or APIs.
category: backend-and-apis
---

# Go Pro

## Overview

Go favours small interfaces, explicit errors, and boring code that is easy to
read under pressure. Most production bugs come from goroutines with no owner,
errors swallowed at layer boundaries, and contexts that never cancel.

## When to use

- Writing or reviewing Go services, CLIs, workers, or libraries.
- Debugging data races, deadlocks, goroutine leaks, or slow HTTP handlers.
- Structuring modules, packages, and internal boundaries.
- Adding tests, benchmarks, or fuzz targets.

## Core concepts

- **Errors are values.** Return `error`, wrap with `fmt.Errorf("...: %w", err)`
  to keep the chain, and check with `errors.Is` / `errors.As`. Never log and
  return the same error at every layer.
- **Context everywhere.** Pass `context.Context` as the first parameter of
  anything that blocks; honour cancellation in loops, queries, and HTTP calls.
  Never store a context in a struct.
- **Goroutines need an owner.** Every `go` statement needs a known exit:
  a context, a closed channel, or a `sync.WaitGroup` someone waits on.
- **Channels for coordination, mutexes for state.** Do not share memory to
  communicate when a channel is clearer, and do not build channel machinery
  to protect a simple counter.
- **Accept interfaces, return structs.** Define small interfaces where they
  are consumed, not where they are implemented.
- **Zero values should work.** Design types so the zero value is usable or
  clearly invalid; avoid constructors that only set defaults.

## Practical workflow

1. Sketch packages by responsibility, not by layer: `internal/billing`,
   not `internal/models` + `internal/utils`.
2. `go mod init`, pin the toolchain in `go.mod`, run `gofmt` and `go vet`
   in CI; add `staticcheck` when the project can afford it.
3. HTTP services: `net/http` with explicit `http.Server` timeouts
   (ReadHeaderTimeout, IdleTimeout), graceful shutdown on SIGTERM.
4. Test in layers: table-driven unit tests, `httptest` for handlers,
   `-race` in CI, benchmarks before optimising, fuzz parsers.
5. Profile with `pprof` before guessing; check allocations with
   `go test -bench . -benchmem`.

## Common pitfalls

- Loop variable capture in goroutines on old Go versions; pass values in.
- `defer` inside a long loop holding files or locks open.
- Ignoring `rows.Err()` / `scanner.Err()` after iteration.
- Unbounded goroutine fan-out against a downstream service; use a semaphore
  or `errgroup` with `SetLimit`.
- Comparing errors with `==` after wrapping; use `errors.Is`.

## Checklist

- [ ] `gofmt -l .`, `go vet ./...`, and `go test -race ./...` pass
- [ ] Every goroutine has an owner and an exit path
- [ ] Contexts propagate and cancel downstream work
- [ ] Errors wrapped with `%w`, checked with `errors.Is`/`As`
- [ ] HTTP server timeouts and graceful shutdown set
