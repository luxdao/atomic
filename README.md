<p align="center"><img src=".github/hero.svg" alt="atomic" width="880"></p>

# atomic [![GoDoc][doc-img]][doc] [![Build Status][ci-img]][ci] [![Coverage Status][cov-img]][cov] [![Go Report Card][reportcard-img]][reportcard]

[![Open in Hanzo](https://hanzo.app/badges/open-in-hanzo.svg)](https://hanzo.app/dev/open?repo=lux.network/atomic&ref=main&action=open) [![Edit with Hanzo](https://hanzo.app/badges/edit-with-hanzo.svg)](https://hanzo.app/dev/open?repo=lux.network/atomic&ref=main&action=edit)

Simple wrappers for primitive types to enforce atomic access.

## Installation

```shell
$ go get -u lux.network/atomic@v1
```

### Legacy Import Path

As of v1.5.0, the import path `lux.network/atomic` is the only supported way
of using this package. If you are using Go modules, this package will fail to
compile with the legacy import path path `lux.network/atomic`.

We recommend migrating your code to the new import path but if you're unable
to do so, or if your dependencies are still using the old import path, you
will have to add a `replace` directive to your `go.mod` file downgrading the
legacy import path to an older version.

```
replace lux.network/atomic => lux.network/atomic v1.4.0
```

You can do so automatically by running the following command.

```shell
$ go mod edit -replace lux.network/atomic=lux.network/atomic@v1.4.0
```

## Usage

The standard library's `sync/atomic` is powerful, but it's easy to forget which
variables must be accessed atomically. `lux.network/atomic` preserves all the
functionality of the standard library, but wraps the primitive types to
provide a safer, more convenient API.

```go
var atom atomic.Uint32
atom.Store(42)
atom.Sub(2)
atom.CompareAndSwap(40, 11)
```

See the [documentation][doc] for a complete API specification.

## Development Status

Stable.

---

Released under the [MIT License](LICENSE.txt).

[doc-img]: https://pkg.go.dev/lux.network/atomic?status.svg
[doc]: https://pkg.go.dev/lux.network/atomic
[ci-img]: https://github.com/luxdao/atomic/actions/workflows/go.yml/badge.svg
[ci]: https://github.com/luxdao/atomic/actions/workflows/go.yml
[cov-img]: https://codecov.io/gh/luxdao/atomic/branch/master/graph/badge.svg
[cov]: https://codecov.io/gh/luxdao/atomic
[reportcard-img]: https://goreportcard.com/badge/lux.network/atomic
[reportcard]: https://goreportcard.com/report/lux.network/atomic
