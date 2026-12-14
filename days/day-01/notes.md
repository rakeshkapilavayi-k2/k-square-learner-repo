
## Problems we faced
- The original Docker image was large (456 MB).
- ClaimDesk couldn't connect to PostgreSQL because the database URL used `localhost`.
- Inside a container, `localhost` points to that same container, not the PostgreSQL container.

## What we did
- Optimized the Dockerfile using a multi-stage build and a slim base image.
- Added a `.dockerignore` file and configured the app to run as a non-root user.
- Created a Docker network called `claimdesk-network`.
- Started PostgreSQL in a separate container named `postgres` and added a persistent volume.
- Changed `DATABASE_URL` to use `postgres` as the database host.
- Started ClaimDesk again and checked its logs and health endpoint.
- Tagged and pushed the image to Docker Hub.

## What changed after that
- Image content size reduced from **456 MB to 60.6 MB** (about **86.7% smaller**).
- ClaimDesk connected to PostgreSQL successfully.
- FastAPI started successfully, `/health` returned `ok`, and Docker showed the container as `healthy`.
- The image is now available on Docker Hub:

  `rakeshkapilavayi/claimdesk:day1`

## Commands
```cmd
docker ps
docker logs claimdesk-test
docker exec postgres pg_isready -U claims -d claims
docker inspect --format="{{.State.Health.Status}}" claimdesk-test
docker images
docker push rakeshkapilavayi/claimdesk:day1
```

## What I learned
- Containers on the same Docker network can communicate using container names.
- Environment variables can override default app settings.
- Docker volumes help keep database data when a container is removed.
- A container being `Up` does not automatically mean it is `healthy`; the health check must pass.
