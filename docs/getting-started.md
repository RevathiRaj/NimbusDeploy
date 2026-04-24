# Getting Started

This guide walks you through deploying a sample application to verify that NimbusDeploy is functioning correctly.

## Prerequisites

- NimbusDeploy is installed and running
- API Service is accessible

## Procedure
1. Create a deployment configuration file:
    ```
    app:
        name: sample-app
        image: nginx:latest
        replicas: 1
    ```
2. Save the file as `app.yaml`.
3. Submit the deployment request:

    `curl -X POST http://localhost:8080/deploy -d @app.yaml`

## Result
- Deployment request is accepted
- Application container is created

## Verification
1. Check deployment status:
    
    `curl http://localhost:8080/status/sample-app`
2. Confirm the status is Running.