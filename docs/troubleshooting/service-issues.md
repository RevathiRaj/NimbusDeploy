## Service Issues

Service issues occur when one or more NimbusDeploy components fail to start or become unreachable.

These issues can prevent the platform from processing requests.

## Symptoms
- API endpoint not reachable
- Services not listed in running containers

## Diagnosis

1. Check running containers:

    `docker ps`
2. Identify missing or stopped services.

## Resolution

1. Restart services:

    `docker compose restart`
2. Verify port availability and system resources.

## Verification
- All services appear in docker ps
- API endpoint is accessible

> **Note**: Review container logs if services fail to restart.
