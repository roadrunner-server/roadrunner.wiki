All RoadRunner workers will inherit system configuration available for parent server process. In addition, you can customize the set of env variables to be passed to your workers using `env` service and `.rr` configuration file.

```yaml
env:
   key: value
```

> All keys will be automatically uppercased.

Internally, RoadRunner services receive configuration using env.Provider interface dependency. This allows you to create your own method to deliver env variables to workers:

```golang
// Provider aggregates list of environment variables. This interface can be used in custom implementation to drive
// values from external sources.
type Provider interface {
	// GetEnv must return list of env variables.
	GetEnv() (map[string]string, error)
}
```

```golang
func main() {
	rr.Logger.Formatter = &logrus.TextFormatter{ForceColors: true}

	rr.Container.Register(consul.ID, consul.NewService())

	rr.Container.Register(rpc.ID, &rpc.Service{})
	rr.Container.Register(http.ID, &http.Service{})
	rr.Container.Register(static.ID, &static.Service{})

	// you can register additional commands using cmd.CLI
	rr.Execute()
}
```
