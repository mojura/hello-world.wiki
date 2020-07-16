# Initializing Project

## Go mod ([f451b1d](https://github.com/gdbu/hello-world/commit/f451b1df174516ccf6d59142f5fef8a2efb88c6c))
When starting a new controller, it's wise to initialize `go mod`.

```bash
go mod init
# OUTPUT: go: creating new go.mod: module github.com/gdbu/hello-world
```

## Adding `gdbu/dbl` ([f451b1d](https://github.com/gdbu/hello-world/commit/f451b1df174516ccf6d59142f5fef8a2efb88c6c))
To utilize `gdbu/dbl`, it has to be added to `go mod`

```bash
hello-world % go get github.com/gdbu/dbl
# OUTPUT: go: github.com/gdbu/dbl upgrade => v0.5.3
```