# Day 1 notes

Note: I did this on AWS (EKS cluster `vilas-cluster` in eu-north-1, image in ECR) instead of GCP (GKE + Artifact Registry). The Kubernetes steps are the same.

## 1. Image size and user

| Image | Size |
|---|---|
| Before (starter Dockerfile) | <FILL IN: from `docker images`> |
| After (`claimdesk:day1`) | 252MB disk usage / 60.6MB content size |

`docker run --rm rakeshkapilavayi/claimdesk:day1 whoami` printed `appuser`, so the container does not run as root. This image has the same ID (453e7c8900bf) as the one in ECR.

## 2. Deleting an app pod

Before:
<PASTE the `kubectl get pods -o wide` output with claimdesk-69966ddb-5z22j>

After:
<PASTE the output showing claimdesk-69966ddb-cmtkq>

I deleted `claimdesk-69966ddb-5z22j` (node ...6-195). Kubernetes created `claimdesk-69966ddb-cmtkq` within seconds on a different node (...32-233), because the Deployment keeps 2 replicas. I did nothing.

## 3. Deleting the Postgres pod

After I deleted `postgres-5b8785d7fd-85b5g`, a new pod `postgres-5b8785d7fd-tpdkz` started, and `curl localhost:8080/claims` returned `Internal Server Error`. The old claims were gone. Postgres stores its data inside the pod's own filesystem with no persistent volume, so the new pod started with an empty database. After restarting the app (`kubectl rollout restart deployment claimdesk`) and seeding again, `/claims` returned the 4 sample claims. Persistent storage will be fixed on Days 2 and 4.

(I seeded twice by mistake earlier, which gave 8 claims. This was before the Postgres test.)
