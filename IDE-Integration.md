RoadRunner uses PHP scripts in daemon mode, this means that you have to reload server every time you change your codebase. 

If you use any modern IDE you can achieve that by adding file watcher which automatically invokes command `rr http:reset`.

## In Docker
You can reset rr process in docker by connecting to it using local rr client. Configure rr to listen all addresses and forward port thought Docker.

```yaml
rpc:
  listen: tcp://:6001
```