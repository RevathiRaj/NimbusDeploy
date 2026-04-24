# Deploy an Application

NimbusDeploy uses a declarative YAML configuration to define application deployments.

This approach ensures consistent, repeatable deployments across environments.

## Prerequisites
- NimbusDeploy platform is running
- API Service is accessible

## Procedure
1. Create a deployment configuration file:
    ```
    app:
        name: sample-app
        image: nginx:latest
        replicas: 2
    ```
2. Submit the deployment request:

    `
    curl -X POST http://localhost:8080/deploy -d @app.yaml
    `

## Result
- Deployment request is accepted by the API Service
- Scheduler assigns workload to Worker Service
- Application containers are created

## Verification

1. Check deployment status:

    `curl http://localhost:8080/status/sample-app`

2. Confirm that the status is Running.