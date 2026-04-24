# Key Configuration Settings

NimbusDeploy uses a YAML configuration file to define runtime behavior.

Configuration settings control service parameters such as ports, logging, and scheduling strategy.

## Example Configuration
```
server:
  port: 8080
  logLevel: INFO

scheduler:
  strategy: least-loaded
  maxWorkers: 10
```

## Parameters
| Parameter |	Description |
|-----------|---------------|
| server.port	| Port used by API Service |
| scheduler.strategy	| Method used to assign workloads |
| scheduler.maxWorkers	| Maximum number of worker services |

## Result
- System behavior is defined through configuration
- Services use specified runtime parameters