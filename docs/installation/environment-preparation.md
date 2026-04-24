# Environment Preparation

NimbusDeploy runs as a set of containerized services. The host system must support container runtime and networking required for service communication.

Preparing the environment ensures that all platform components can start and communicate correctly.

## Prerequisites
| Requirement |	Details |
|-------------|---------|
| Docker	| Version 20.10 or later |
| Docker Compose |	v2 |
| Memory |	Minimum 8 GB |
| Ports	| 8080, 5432 available |

## Procedure
1. Install Docker and Docker Compose on the host system.
2. Verify installation:
    ```
    docker --version
    docker compose version
    ```
3. Ensure required ports are available:
`
netstat -an | find "8080"
`
## Result
- Container runtime is available
- Required system resources are allocated

## Verification
- Docker commands return version information
- No conflicts on required ports

> **Note**: Refer to Docker documentation for installation steps specific to your OS.