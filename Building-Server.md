RoadRunner builds using service bus model, this allows you to tweak and extend application functionality for each separate project.

You can achieve that by simply locating `main.go` file in the root of your project.

```golang

package main

import (
	// colorful logging
	"github.com/sirupsen/logrus"
	
	rr "github.com/spiral/roadrunner/cmd/rr/cmd"

	// services (plugins)
	"github.com/spiral/roadrunner/service/env"
	"github.com/spiral/roadrunner/service/http"
	"github.com/spiral/roadrunner/service/rpc"
	"github.com/spiral/roadrunner/service/static"

	// additional command handlers
	_ "github.com/spiral/roadrunner/cmd/rr/http"
)

func main() {
	rr.Logger.Formatter = &logrus.TextFormatter{ForceColors: true}

	rr.Container.Register(env.ID, env.NewService(map[string]string{"rr": "custom-build"}))

	rr.Container.Register(rpc.ID, &rpc.Service{})
	rr.Container.Register(http.ID, &http.Service{})
	rr.Container.Register(static.ID, &static.Service{})

	// you can register additional commands using cmd.CLI
	rr.Execute()
}
```

You can now start your server without building `go run main.go serve -v -d`.

Use `rr.Container.Register` to add more services:

```golang
rr.Container.Register(custom.ID, &custom.Service{})
```

> See how to create [middlewares](Middlewares) in order to intercept HTTP flow.