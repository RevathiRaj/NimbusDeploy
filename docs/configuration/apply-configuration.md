# Apply Configuration

NimbusDeploy loads configuration settings during service startup.

Any updates require restarting platform services.

## Prerequisites
- Configuration file is updated
- Services are running

## Procedure
1. Navigate to the deployment directory:

    `cd nimbus-deploy`
2. Restart services:

    `docker compose restart`

## Result
- Updated configuration is applied
- Services restart with new settings

## Verification
docker ps
docker logs <api_container_id>

> **Warning!**
>
> Restarting services may interrupt active workloads.