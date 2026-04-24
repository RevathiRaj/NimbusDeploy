# Monitor Application

NimbusDeploy provides APIs to monitor application status and health.

Monitoring ensures that deployed applications are running as expected.

## Prerequisites

- Application is deployed
- API Service is accessible

## Procedure

1. Retrieve application status:

`curl http://localhost:8080/status/sample-app`

## Result

The system returns deployment status and runtime details.

## Verification

Example output fields:

| Field	| Description |
|-------|-------------|
| status	| Running / Pending / Failed |
| replicas	| Number of active instances |

> **Note**: Use container logs for deeper diagnostics if issues occur.