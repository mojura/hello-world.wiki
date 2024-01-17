# Initializing Project

## Go mod
When starting a new controller, it's wise to initialize `go mod`.

```bash
go mod init
# go: creating new go.mod: module github.com/mojura/hello-world
# go: to add module requirements and sums:
#        go mod tidy
```

## Adding `mojura/mojura`
To utilize `mojura/mojura`, it has to be added to `go mod`

```bash
hello-world % go get github.com/mojura/mojura
# go: added github.com/edsrzf/mmap-go v1.1.0
# go: added github.com/gdbu/bolt v1.4.0
# go: added github.com/gdbu/scribe v0.5.3
# go: added github.com/gdbu/stopwatch v0.5.0
# go: added github.com/hatchify/colors v0.4.79
# go: added github.com/hatchify/cron v0.4.82
# go: added github.com/hatchify/errors v0.4.82
# go: added github.com/mojura-backends/bolt v0.2.1
# go: added github.com/mojura/backend v0.2.1
# go: added github.com/mojura/enkodo v0.5.7
# go: added github.com/mojura/kiroku v0.12.3
# go: added github.com/mojura/mojura v0.20.3
# go: added golang.org/x/sys v0.9.0
```