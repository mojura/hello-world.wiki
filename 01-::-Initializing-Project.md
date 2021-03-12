# Initializing Project

## Go mod
When starting a new controller, it's wise to initialize `go mod`.

```bash
go mod init
# OUTPUT: go: creating new go.mod: module github.com/mojura/hello-world
```

## Adding `mojura/mojura`
To utilize `mojura/mojura`, it has to be added to `go mod`

```bash
hello-world % go get github.com/mojura/mojura
# OUTPUT: go: github.com/mojura/mojura upgrade => v0.9.0
```