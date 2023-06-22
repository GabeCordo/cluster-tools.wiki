#### What is the ETLFramework Core?
The core is defined as the entrypoint to the ETLFramework that allows developers to register new Clusters and inject custom configurations
using the *config.etl.json file*.

```go
c := core.NewCore()

m := Multiply{} 	// A structure implementing the etl.Cluster.Cluster interface
c.Cluster("multiply", m, cluster.Config{Identifier: "multiply"})

c.Run()	 // Starts the etl
```