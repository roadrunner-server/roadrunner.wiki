#### Downloading RoadRunner
The easiest way to get the latest RoadRunner version is to use one of the pre-built release binaries which are available for
OSX, Linux, FreeBSD, and Windows. Instructions for using these binaries are on the GitHub [releases page](https://github.com/spiral/roadrunner/releases).

#### Building RoadRunner
RoadRunner can be compiled on Linux, OSX, Windows and other 64 bit environments as the only requirement is Go 1.10.

To build:

```
$ make
```

To test:

```
$ make test
```

> You can load dependencies using `vgo` or by simply running `go get ./...`.

## Quick Builds
You can also build your own version of RoadRunner locally (via Docker) using [the following tutorial](Quick Builds).