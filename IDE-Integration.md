RoadRunner uses PHP scripts in daemon mode, this means that you have to reload server every time you change your codebase. 

If you use any modern IDE you can achieve that by adding file watcher which automatically invokes command `rr http:reset`.