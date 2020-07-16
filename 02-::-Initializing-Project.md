# Initializing Project

## Go mod
When starting a new controller, it's wise to initialize `go mod`.

```bash
go mod init
# OUTPUT: go: creating new go.mod: module github.com/gdbu/hello-world
```

## Adding `gdbu/dbl`
To utilize `gdbu/dbl`, it has to be added to `go mod`

```bash
hello-world % go get github.com/gdbu/dbl
# OUTPUT: go: github.com/gdbu/dbl upgrade => v0.5.3
```