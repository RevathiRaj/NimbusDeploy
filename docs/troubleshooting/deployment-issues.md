## Deployment Issues

Deployment issues occur when applications fail to start or remain in a pending state.

These issues are typically related to resource constraints or service availability.

## Symptoms
- Deployment status remains Pending
- Application containers are not created

## Diagnosis
1. Check deployment status:

    `curl http://localhost:8080/status/sample-app`
2. Inspect container logs:

    `docker logs <*container_id*>`

## Resolution
- Ensure Worker Service is running
- Verify system resources (CPU, memory)
- Correct configuration errors

## Verification
- Deployment status changes to Running
- Application containers are visible

> **Note**: Address underlying errors before retrying deployment.