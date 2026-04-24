# Overview Guide

This guide introduces NimbusDeploy and explains its core capabilities and components.

## Intended Audience

* Developers
* Platform engineers

## Product Overview

NimbusDeploy is a container-based deployment platform that provides a centralized control plane for managing application deployments.

It enables users to define, deploy, and monitor applications using a consistent interface.

## Architecture Overview
| Component	| Description |
|-----------|-------------|
| API Service |	Handles all incoming requests |
| Scheduler |	Assigns workloads to worker services |
| Worker Service |	Runs application containers |
| Database	| Stores system state and configuration |

## Key Benefits
- Consistent deployments using declarative configuration
- Centralized control of application lifecycle
- Simplified monitoring and troubleshooting

___
> **Note**: The separation of control plane and execution components enables scalable deployments.