# Day 1 notes: ClaimDesk on Kubernetes

I did this on AWS (EKS cluster `vilas-cluster` in eu-north-1, image in ECR) instead of GCP. The Kubernetes steps are the same.

## Problems we faced
- The original Docker image was large (456 MB).
- The app has to run as more than one copy, so one pod can fail while another serves.
- Our test cluster had only 3 t3.micro nodes, and each node allows just 4 pods.
- The first ClaimDesk pod kept crashing because it tried to reach PostgreSQL on `127.0.0.1`.
- Inside a pod, `127.0.0.1` is the pod itself, not the database.

## What we did
- Optimized the Dockerfile with a multi-stage build and a slim base image.
- Added a `.dockerignore` and made the app run as a non-root user.
- Added a `HEALTHCHECK` that calls `/health`.
- Pushed the image to ECR: `781863585520.dkr.ecr.eu-north-1.amazonaws.com/dev/claimdesk:day1`
- Set the database password in `config.yaml` (not pushed to GitHub).
- Set `replicas: 2` and the ECR image address in `app.yaml`.
- Fixed an indentation error in `app.yaml` that broke `kubectl apply`.
- Deployed Postgres and the app, then seeded the sample claims.
- Deleted an app pod and the Postgres pod on purpose to see what happens.

## What changed after that
- Image content size went from **456 MB to 60.6 MB** (about **86.7% smaller**).
- `docker run --rm ... whoami` printed `appuser`, so the container does not run as root.
- All 3 pods reached `1/1 Running` with 0 restarts: 2 app pods and 1 Postgres pod.
- `GET /claims` returned the 4 sample claims (ids 1 to 4).
- (I seeded twice by mistake at first, which gave 8 claims. I fixed this later.)

## Deleting an app pod
I deleted `claimdesk-69966ddb-5z22j`, which ran on node `...6-195`.

Before:
```
claimdesk-69966ddb-5z22j    1/1 Running  0  8m31s  ...6-195
claimdesk-69966ddb-r4ldt    1/1 Running  0  8m31s  ...40-56
postgres-5b8785d7fd-85b5g   1/1 Running  0  10m    ...32-233
```

After:
```
claimdesk-69966ddb-cmtkq    1/1 Running  0  2s     ...32-233
claimdesk-69966ddb-r4ldt    1/1 Running  0  8m34s  ...40-56
postgres-5b8785d7fd-85b5g   1/1 Running  0  10m    ...32-233
```

Kubernetes created a replacement pod within 2 seconds, on a different node,
without any action from me, because the Deployment keeps 2 replicas.

## Deleting the Postgres pod
- I deleted `postgres-5b8785d7fd-85b5g`. A new pod `postgres-5b8785d7fd-tpdkz` started.
- `curl localhost:8080/claims` then returned `Internal Server Error`.
- Postgres keeps its data inside the pod, with no persistent volume, so the new
  pod started with an empty database and the old claims were lost.
- After `kubectl rollout restart deployment claimdesk` and one more seed,
  `/claims` returned the 4 sample claims again.
- Persistent storage will be fixed on Days 2 and 4.

## Commands
```bash
kubectl apply -f k8s/config.yaml -f k8s/postgres.yaml
kubectl apply -f k8s/app.yaml
kubectl get pods -o wide
kubectl port-forward svc/claimdesk 8080:80
python3 scripts/seed.py http://localhost:8080
curl localhost:8080/claims
kubectl delete pod <pod-name>
kubectl rollout restart deployment claimdesk
sudo docker run --rm rakeshkapilavayi/claimdesk:day1 whoami
```

## What I learned
- A Deployment replaces a deleted pod automatically, often on another node.
- Inside a pod, `localhost` means the pod itself, so the app needs the Postgres service name.
- A pod's own storage is lost when the pod is replaced, so databases need a volume.
- Each node has a pod limit, and small nodes fill up quickly.
- YAML is sensitive to indentation, and `--dry-run=client` catches mistakes before deploying.