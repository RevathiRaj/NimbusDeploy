# Install NimbusDeploy

Installing NimbusDeploy initializes all NimbusDeploy services, including the API Service, Scheduler, Worker Service, and Database.

This process sets up the platform and prepares it to accept application deployment requests.

## Prerequisites
- Environment preparation is complete
- Docker services are running

## Procedure
1. Clone the NimbusDeploy repository:
    `
    git clone https://github.com/example/nimbus-deploy.git 
    `
2. Navigate to the repository:

    `cd nimbus-deploy`
3. Start platform services:

    `docker compose up -d`

## Result
- All platform services are started
- Internal service network is created
- API Service becomes accessible

## Verification
1. Check running containers:

    `docker ps`
2. Access the API endpoint:
    `http://localhost:8080`

> **Warning!**
>
> Ensure that port 8080 is not in use before starting services.