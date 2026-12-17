# Day 4 Report -- Kubernetes Application Lifecycle Management

**Application:** ClaimDesk\
**Docker Hub repository:** `rakeshkapilavayi/claimdesk`\
**AWS Region:** `eu-north-1`\
**Kubernetes namespace:** `default`\
**Application Deployment:** `claimdesk`\
**Database Deployment:** `postgres`

------------------------------------------------------------------------

## 1. Objective

The objective of this assignment was to manage the ClaimDesk
application's lifecycle using Docker and Kubernetes. The work included
publishing two application versions, deploying version 1, performing a
rolling update to version 2, rolling back to version 1, manually scaling
replicas, and observing Kubernetes self-healing.

## 2. Environment and initial checks

The earlier EKS cluster endpoint saved in the EC2 machine's kubeconfig
could not be resolved. The AWS account check succeeded, but the EKS
cluster list in `eu-north-1` was empty. A scan across the available AWS
regions also returned no EKS clusters.

### Commands used

``` bash
aws sts get-caller-identity
aws eks list-clusters --region eu-north-1

for r in $(aws ec2 describe-regions --query "Regions[].RegionName" --output text); do
  echo "$r: $(aws eks list-clusters --region $r --query clusters --output text)"
done
```

The account identity output identified account `781863585520`. The
cluster list was empty in `eu-north-1` and the region scan showed no
cluster names.

### Created a replacement EKS cluster

Because no existing cluster was available, a new cluster was created
with two `t3.small` worker nodes.

``` bash
eksctl create cluster \
  --name vilas-cluster \
  --region eu-north-1 \
  --nodegroup-name workers \
  --node-type t3.small \
  --nodes 2

kubectl get nodes
```

The cluster creation completed successfully:

``` text
2026-12-17 09:57:38 [✔]  EKS cluster "vilas-cluster" in "eu-north-1" region is ready

NAME                                            STATUS   ROLES    AGE    VERSION
ip-192-168-10-1.eu-north-1.compute.internal     Ready    <none>   2m     v1.37.3-eks-ea69a9e
ip-192-168-90-235.eu-north-1.compute.internal   Ready    <none>   2m1s   v1.37.3-eks-ea69a9e
```

Both worker nodes reached the `Ready` state.

### Checked the EBS storage configuration

The repository did not contain the Day 1 YAML files on the EC2 machine
initially. The Day 1 files were retrieved by cloning the GitHub
repository. The EBS CSI add-on was enabled and the `gp2` StorageClass
was marked as the default during setup.

``` bash
aws eks create-addon \
  --cluster-name vilas-cluster \
  --addon-name aws-ebs-csi-driver \
  --region eu-north-1

kubectl patch storageclass gp2 \
  -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'

aws eks describe-addon \
  --cluster-name vilas-cluster \
  --addon-name aws-ebs-csi-driver \
  --region eu-north-1 \
  --query addon.status \
  --output text
```

Actual output:

``` text
ACTIVE
storageclass.storage.k8s.io/gp2 patched
```

The repository was cloned and the application files were located:

``` bash
git clone https://github.com/rakeshkapilavayi-k2/k-square-learner-repo.git ~/repo
cd ~/repo
find . -type f -not -path "./.git/*"
```

Relevant files found:

``` text
./claims-app/tests/test_claims.py
./claims-app/README.md
./claims-app/app/settings.py
./claims-app/app/main.py
./claims-app/app/db.py
./claims-app/Dockerfile
./claims-app/scripts/seed.py
./claims-app/k8s/app.yaml
./claims-app/k8s/postgres.yaml
./claims-app/requirements.txt
```

The `config.yaml` file was intentionally excluded from Git because it
contains sensitive configuration. A Kubernetes ConfigMap and Secret were
therefore created separately. The password value is intentionally
omitted from this report.

``` bash
kubectl apply -f k8s/config.yaml
```

Actual output:

``` text
configmap/claimdesk-config created
secret/claimdesk-secret created
```

> Note: The PostgreSQL manifest used `emptyDir` storage in this
> exercise. This means the database data persisted across ClaimDesk
> application updates and rollbacks, but it was not durable against
> deletion or replacement of the PostgreSQL Pod.

------------------------------------------------------------------------

## 3. Task 1 -- Publish ClaimDesk Version 1

The working Day 1 image was available in Amazon ECR with the tag `day1`.
It was pulled from ECR, retagged as `v1`, and pushed to Docker Hub.

### Commands

``` bash
export DH=rakeshkapilavayi
ECR=781863585520.dkr.ecr.eu-north-1.amazonaws.com

aws ecr get-login-password --region eu-north-1 \
  | docker login -u AWS --password-stdin "$ECR"

docker pull "$ECR/dev/claimdesk:day1"
docker tag "$ECR/dev/claimdesk:day1" "$DH/claimdesk:v1"

docker login -u rakeshkapilavayi
docker push rakeshkapilavayi/claimdesk:v1
```

The first Docker Hub authentication attempt failed because the supplied
credentials were rejected. Docker Hub authentication was then completed
successfully using a Personal Access Token.

### Successful output

``` text
Login Succeeded
day1: Pulling from dev/claimdesk
Digest: sha256:453e7c8900bfc26533437b6b1540de41504af380066e56bc6c0de3212f5f6c66
Status: Image is up to date for 781863585520.dkr.ecr.eu-north-1.amazonaws.com/dev/claimdesk:day1

Login Succeeded
The push refers to repository [docker.io/rakeshkapilavayi/claimdesk]
...
v1: digest: sha256:453e7c8900bfc26533437b6b1540de41504af380066e56bc6c0de3212f5f6c66 size: 856
```

**Result:** Version 1 was successfully published to Docker Hub as:

``` text
rakeshkapilavayi/claimdesk:v1
```

------------------------------------------------------------------------

## 4. Task 2 -- Build and publish ClaimDesk Version 2

The required change was to display the claim description in lowercase in
the `GET /claims` response. The stored database value was not changed;
only the returned response rows were modified.

### Code change

File: `claims-app/app/main.py`

The claim-listing logic was changed from returning the database rows
directly to converting each returned description to lowercase:

``` python
rows = conn.execute(
    "SELECT * FROM claims ORDER BY id DESC LIMIT %s",
    (limit,)
).fetchall()

for row in rows:
    row["description"] = row["description"].lower()

return rows
```

### Build and local test

``` bash
docker build -t rakeshkapilavayi/claimdesk:v2 .

docker network create t

docker run -d --name pg --network t \
  -e POSTGRES_PASSWORD=test123 \
  postgres:16-alpine

sleep 10

docker run -d --name v2 --network t -p 8081:8000 \
  -e DATABASE_URL=postgresql://postgres:test123@pg:5432/postgres \
  rakeshkapilavayi/claimdesk:v2

sleep 5
```

A test claim was submitted:

``` bash
curl -X POST localhost:8081/claims \
  -H "Content-Type: application/json" \
  -d '{"policy_number":"TEST-1","customer_name":"Test","claim_type":"motor","amount":100,"description":"HELLO World"}'
```

Actual POST response:

``` json
{"policy_number":"TEST-1","customer_name":"Test","claim_type":"motor","amount":"100.00","description":"HELLO World","id":1,"status":"submitted"}
```

Then the GET endpoint was tested:

``` bash
curl localhost:8081/claims
```

Actual GET response:

``` json
[{"policy_number":"TEST-1","customer_name":"Test","claim_type":"motor","amount":"100.00","description":"hello world","id":1,"status":"submitted"}]
```

This verified the expected behaviour: POST retained the original case,
while GET returned the description in lowercase.

### Push Version 2 to Docker Hub

``` bash
docker push rakeshkapilavayi/claimdesk:v2

docker rm -f v2 pg
docker network rm t
```

Actual push result:

``` text
The push refers to repository [docker.io/rakeshkapilavayi/claimdesk]
...
v2: digest: sha256:7a5d2805d41040310c7d7e94393c1d78d1dbba971233e30cf9ace0b4a898ac6e size: 856
```

**Result:** Both image tags were published to the Docker Hub repository:

  -----------------------------------------------------------------------
  Image                               Behaviour
  ----------------------------------- -----------------------------------
  `rakeshkapilavayi/claimdesk:v1`     GET returns the description in its
                                      original case

  `rakeshkapilavayi/claimdesk:v2`     GET returns the description in
                                      lowercase
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 5. Task 3 -- Deploy Version 1 on Kubernetes

The Kubernetes manifests in `claims-app/k8s/` were used to deploy
PostgreSQL and ClaimDesk. The application configuration and database
credentials were supplied through a ConfigMap and Secret.

### Start PostgreSQL

``` bash
kubectl apply -f k8s/postgres.yaml
kubectl rollout status deploy/postgres
```

### Configure and deploy v1

The application manifest image was changed to the Docker Hub v1 image
and applied:

``` bash
sed -i 's#image: .*claimdesk:day1#image: rakeshkapilavayi/claimdesk:v1#' k8s/app.yaml

grep "image:" k8s/app.yaml

kubectl apply -f k8s/app.yaml
kubectl rollout status deploy/claimdesk
kubectl get deploy,pods,svc
```

Actual deployment output:

``` text
image: rakeshkapilavayi/claimdesk:v1
deployment.apps/claimdesk created
service/claimdesk created
Waiting for deployment "claimdesk" rollout to finish: 0 of 2 updated replicas are available...
Waiting for deployment "claimdesk" rollout to finish: 1 of 2 updated replicas are available...
deployment "claimdesk" successfully rolled out
```

Actual Deployment status:

``` text
NAME                        READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/claimdesk   2/2     2            2           8s
deployment.apps/postgres    1/1     1            1           4m9s
```

Actual Pod status:

``` text
NAME                             READY   STATUS    RESTARTS     AGE
pod/claimdesk-644fd9687d-cq8j6   1/1     Running   1 (1s ago)   8s
pod/claimdesk-644fd9687d-ghgv9   1/1     Running   0            8s
pod/postgres-5b8785d7fd-9cnpk    1/1     Running   0            4m9s
```

Actual Service status:

``` text
NAME                 TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)    AGE
service/claimdesk    ClusterIP   10.100.186.171   <none>        80/TCP     8s
service/kubernetes   ClusterIP   10.100.0.1       <none>        443/TCP    28m
service/postgres     ClusterIP   10.100.131.78    <none>        5432/TCP   4m9s
```

The ClaimDesk Deployment had two running replicas and PostgreSQL had one
running Pod.

### Troubleshooting database connectivity

The first port-forward attempt failed because the application container
was not listening on port `8000`. The application Pods then showed
`Error` status. The logs showed:

``` text
psycopg.OperationalError: [Errno -2] Name or service not known
ERROR: Application startup failed. Exiting.
```

The database connection configuration was corrected by generating a new
alphanumeric password and updating the Kubernetes Secret and connection
URL consistently. PostgreSQL and ClaimDesk were restarted.

After the correction, both ClaimDesk Pods were reported as running with
zero restarts, and the application logs showed
`Application startup complete`.

### Test v1 using the Service

``` bash
kubectl port-forward svc/claimdesk 8080:80 >/dev/null &
```

POST request:

``` bash
curl -X POST localhost:8080/claims \
  -H "Content-Type: application/json" \
  -d '{"policy_number":"MM-POL-10234","customer_name":"Priya Nair","claim_type":"motor","amount":45000,"description":"Front WINDSHIELD Damaged"}'
```

Actual POST response:

``` json
{"policy_number":"MM-POL-10234","customer_name":"Priya Nair","claim_type":"motor","amount":"45000.00","description":"Front WINDSHIELD Damaged","id":1,"status":"submitted"}
```

GET request:

``` bash
curl localhost:8080/claims
```

Actual GET response:

``` json
[{"policy_number":"MM-POL-10234","customer_name":"Priya Nair","claim_type":"motor","amount":"45000.00","description":"Front WINDSHIELD Damaged","id":1,"status":"submitted"}]
```

**Result:** Version 1 was deployed successfully with two replicas. The
POST and GET requests worked, and the description retained its original
uppercase and lowercase characters.

------------------------------------------------------------------------

## 6. Task 4 -- Rolling update from v1 to v2

Before updating the image, a change-cause annotation was added to the
Deployment. The image was then updated to v2.

### Commands

``` bash
kubectl annotate deploy/claimdesk \
  kubernetes.io/change-cause="v1 original" --overwrite

kubectl set image deploy/claimdesk \
  claimdesk=rakeshkapilavayi/claimdesk:v2

kubectl annotate deploy/claimdesk \
  kubernetes.io/change-cause="v2 lowercase" --overwrite

kubectl rollout status deploy/claimdesk
```

Actual output:

``` text
deployment.apps/claimdesk annotated
deployment.apps/claimdesk image updated
deployment.apps/claimdesk annotated
Waiting for deployment "claimdesk" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "claimdesk" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "claimdesk" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "claimdesk" rollout to finish: 1 old replicas are pending termination...
deployment "claimdesk" successfully rolled out
```

The port-forward was restarted after the update because the previous
port-forward session was connected to an old Pod.

``` bash
pkill -f "port-forward svc/claimdesk"
kubectl port-forward svc/claimdesk 8080:80 >/dev/null &
sleep 5
curl localhost:8080/claims
```

Actual GET response:

``` json
[{"policy_number":"MM-POL-10234","customer_name":"Priya Nair","claim_type":"motor","amount":"45000.00","description":"front windshield damaged","id":1
```

The captured terminal response shows the existing claim with its
description converted to lowercase.

### Verify image and rollout history

``` bash
kubectl describe deploy claimdesk | grep Image
kubectl rollout history deploy/claimdesk
```

Actual output:

``` text
Image:      rakeshkapilavayi/claimdesk:v2

deployment.apps/claimdesk
REVISION  CHANGE-CAUSE
1         <none>
2         v1 original
3         v2 lowercase
```

**Result:** The rolling update completed successfully. Kubernetes
replaced the v1 application Pods with v2 Pods, and the existing claim
remained accessible with its description displayed in lowercase.

------------------------------------------------------------------------

## 7. Task 5 -- Rollback from v2 to v1

A rollback was performed to restore the previous working version.

### Commands

``` bash
kubectl rollout undo deploy/claimdesk
kubectl rollout status deploy/claimdesk
```

Actual output:

``` text
Warning: resource deployments/claimdesk was previously managed with 'kubectl apply'. Rolling back will not update the kubectl.kubernetes.io/last-applied-configuration annotation, which may cause unexpected behavior on future 'kubectl apply' operations. Consider using 'kubectl apply' with your previous configuration file instead.

deployment.apps/claimdesk rolled back
Waiting for deployment "claimdesk" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "claimdesk" rollout to finish: 1 old replicas are pending termination...
deployment "claimdesk" successfully rolled out
```

The port-forward was restarted and the GET endpoint was checked:

``` bash
pkill -f "port-forward svc/claimdesk"
kubectl port-forward svc/claimdesk 8080:80 >/dev/null &

sleep 5
curl localhost:8080/claims
```

Actual GET response:

``` json
[{"policy_number":"MM-POL-10234","customer_name":"Priya Nair","claim_type":"motor","amount":"45000.00","description":"Front WINDSHIELD Damaged","id":1,"status":"submitted"}]
```

### Verify the restored image and history

``` bash
kubectl describe deploy claimdesk | grep Image
kubectl rollout history deploy/claimdesk
```

Actual output:

``` text
Image:      rakeshkapilavayi/claimdesk:v1

deployment.apps/claimdesk
REVISION  CHANGE-CAUSE
1         <none>
3         v2 lowercase
4         v1 original
```

**Result:** Rollback completed successfully. The Deployment returned to
v1, and the original description format was displayed again. The claim
record remained available because the v2 code changed only the GET
response, not the stored database value.

The warning about the last-applied annotation was displayed during
rollback; the rollout itself completed successfully.

------------------------------------------------------------------------

## 8. Task 6 -- Manual scaling

The ClaimDesk Deployment was scaled up and down to observe how
Kubernetes adjusts the number of Pods to match the requested replica
count.

### Scale up: 2 to 5 replicas

``` bash
kubectl scale deploy/claimdesk --replicas=5
kubectl rollout status deploy/claimdesk
kubectl get pods -o wide
curl localhost:8080/claims
```

Actual output:

``` text
deployment.apps/claimdesk scaled
deployment "claimdesk" successfully rolled out

NAME                        READY   STATUS    RESTARTS   AGE     IP               NODE
claimdesk-6fc86b9c7-6724f   1/1     Running   0          61s     192.168.81.62    ip-192-168-90-235.eu-north-1.compute.internal
claimdesk-6fc86b9c7-9jqk9   1/1     Running   0          1s      192.168.18.95    ip-192-168-10-1.eu-north-1.compute.internal
claimdesk-6fc86b9c7-h6j7p   1/1     Running   0          1s      192.168.94.165   ip-192-168-90-235.eu-north-1.compute.internal
claimdesk-6fc86b9c7-sq57b   1/1     Running   0          1s      192.168.16.15    ip-192-168-10-1.eu-north-1.compute.internal
claimdesk-6fc86b9c7-xr88w   1/1     Running   0          62s     192.168.31.62    ip-192-168-10-1.eu-north-1.compute.internal
postgres-786c7897d5-dqr5r   1/1     Running   0          9m27s   192.168.16.116   ip-192-168-10-1.eu-north-1.compute.internal
```

The output shows five ClaimDesk Pods in the `Running` state. The GET
request also returned the existing claim with the original description.

### Scale down: 5 to 1 replica

``` bash
kubectl scale deploy/claimdesk --replicas=1
sleep 40
kubectl get pods
```

Actual output:

``` text
deployment.apps/claimdesk scaled

NAME                        READY   STATUS    RESTARTS   AGE
claimdesk-6fc86b9c7-6724f   1/1     Running   0          113s
postgres-786c7897d5-dqr5r   1/1     Running   0          10m
```

The port-forward was restarted because the Pod to which it had been
connected could have been removed.

``` bash
pkill -f "port-forward svc/claimdesk"
kubectl port-forward svc/claimdesk 8080:80 >/dev/null &

sleep 5
curl localhost:8080/claims
```

Actual response:

``` json
[{"policy_number":"MM-POL-10234","customer_name":"Priya Nair","claim_type":"motor","amount":"45000.00","description":"Front WINDSHIELD Damaged","id":1,"status":"submitted"}]
```

### Scale back to 3 replicas

``` bash
kubectl scale deploy/claimdesk --replicas=3
kubectl rollout status deploy/claimdesk
kubectl get pods
```

Actual output:

``` text
deployment.apps/claimdesk scaled
Waiting for deployment "claimdesk" rollout to finish: 2 of 3 updated replicas are available...
deployment "claimdesk" successfully rolled out

NAME                        READY   STATUS    RESTARTS   AGE
claimdesk-6fc86b9c7-6724f   1/1     Running   0          2m32s
claimdesk-6fc86b9c7-g22h9   1/1     Running   0          2s
claimdesk-6fc86b9c7-qs4ms   1/1     Running   0          2s
postgres-786c7897d5-dqr5r   1/1     Running   0          10m
```

**Result:** Manual scaling was completed in the sequence
`2 → 5 → 1 → 3`. Kubernetes created and terminated Pods to match the
desired replica count. The application continued to return the existing
claim.

------------------------------------------------------------------------

## 9. Task 7 -- Kubernetes self-healing

The Deployment was running three ClaimDesk replicas before the
self-healing tests.

### Container failure test

A port-forward was created directly to one application Pod, and the
`/admin/crash` endpoint was called.

``` bash
kubectl port-forward pod/claimdesk-6fc86b9c7-qs4ms 8082:8000 >/dev/null &

sleep 3
curl -X POST localhost:8082/admin/crash
```

Actual output:

``` text
[5] 6606
curl: (52) Empty reply from server
```

The empty reply was expected in this test because the endpoint caused
the application process inside the container to exit.

The Pod status and previous container state were then inspected:

``` bash
sleep 15
kubectl get pods

kubectl describe pod claimdesk-6fc86b9c7-qs4ms | grep -A6 "Last State"
```

Actual output:

``` text
NAME                        READY   STATUS    RESTARTS      AGE
claimdesk-6fc86b9c7-6724f   1/1     Running   0             8m4s
claimdesk-6fc86b9c7-qs4ms   1/1     Running   1 (25s ago)   5m34s
claimdesk-6fc86b9c7-shbfr   1/1     Running   0             82s
postgres-786c7897d5-dqr5r   1/1     Running   0             16m

Last State:     Terminated
  Reason:       Error
  Exit Code:    1
  Started:      Thu, 17 Dec 2026 10:53:48 +0000
  Finished:     Thu, 17 Dec 2026 10:58:56 +0000
Ready:          True
Restart Count:  1
```

The Pod `claimdesk-6fc86b9c7-qs4ms` retained its name and showed
`Restart Count: 1`. This demonstrated that Kubernetes restarted the
failed container inside the same Pod.

### Verify application recovery

The port-forward was restarted and the GET endpoint was called again:

``` bash
pkill -f "port-forward"
kubectl port-forward svc/claimdesk 8080:80 >/dev/null &

sleep 5
curl localhost:8080/claims
```

Actual response:

``` json
[{"policy_number":"MM-POL-10234","customer_name":"Priya Nair","claim_type":"motor","amount":"45000.00","description":"Front WINDSHIELD Damaged","id":1,"status":"submitted"}]
```

The application recovered and continued serving the existing claim.

### Difference between Pod deletion and container restart

  -----------------------------------------------------------------------
  Pod deletion                        Container crash
  ----------------------------------- -----------------------------------
  The ReplicaSet controller creates a The kubelet restarts the failed
  replacement Pod.                    container in the existing Pod.

  The replacement Pod has a new name. The Pod name remains the same.

  The new container starts with a     The restart count increases.
  fresh restart count.                

  The replacement Pod may be          The container restarts within its
  scheduled on another node.          existing Pod.
  -----------------------------------------------------------------------

**Evidence note:** The captured terminal output confirms the
container-crash test and its restart. The conversation records that the
deleted Pod was replaced by `claimdesk-6fc86b9c7-shbfr`, but it does not
include the exact `kubectl delete pod` command response or a complete
before-and-after Pod listing. Those exact outputs are therefore not
reproduced here.

------------------------------------------------------------------------

## 10. Troubleshooting and issues encountered

The following issues were encountered and resolved during the exercise:

1.  **Old Kubernetes API endpoint could not be resolved:** The
    kubeconfig referred to a cluster that no longer existed. The AWS
    account and all regions were checked, and a new EKS cluster was
    created.
2.  **Day 1 manifests were not initially present on the EC2 machine:**
    The GitHub repository was cloned and the ClaimDesk Kubernetes
    manifests and application code were located.
3.  **Docker Hub authentication failed initially:** The initial
    credentials were rejected. Authentication succeeded using a Docker
    Hub Personal Access Token, after which v1 was pushed successfully.
4.  **Application Pods could not resolve the PostgreSQL hostname:** The
    application logs showed `Name or service not known`. The database
    password and connection URL were recreated consistently, and both
    PostgreSQL and ClaimDesk were restarted.
5.  **Port-forward failed during the initial deployment:** The
    application container was not listening on port 8000 while it was
    failing to start. After the database connectivity issue was fixed,
    the application became healthy and the API tests succeeded.
6.  **Port-forward needed restarting after rollouts and scaling:** A
    port-forward session can remain attached to a particular Pod. It was
    restarted when the target Pod was replaced or removed.

------------------------------------------------------------------------

## 11. Key learning outcomes

Through this assignment, I learned:

-   How to tag and publish multiple Docker image versions.
-   How to use Kubernetes Deployments to manage application replicas.
-   How to expose Pods through a Kubernetes Service.
-   How to use ConfigMaps and Secrets for application configuration.
-   How Kubernetes performs rolling updates using ReplicaSets.
-   How to roll back a Deployment to a previous revision.
-   How to scale a Deployment manually.
-   How Kubernetes replaces deleted Pods and restarts failed containers.
-   Why application data should be stored separately from application
    containers.
-   How to troubleshoot application startup, database connectivity,
    image publishing and port-forwarding issues.

## 12. Conclusion

The Day 4 ClaimDesk lifecycle management exercise was completed. Two
Docker image versions, `v1` and `v2`, were published to Docker Hub.
Version 1 was deployed to Kubernetes with two replicas, updated to
version 2 through a rolling update, and successfully rolled back to
version 1. Manual scaling was performed from two to five replicas, then
down to one and back to three. Kubernetes self-healing was demonstrated
through a container crash and restart, and the application recovered
while retaining access to the existing claim record.

The exercise provided practical experience in managing application
versions, deployments, scaling, rollbacks and failure recovery using
Docker and Kubernetes.

------------------------------------------------------------------------

## Appendix -- Main commands used

``` bash
# Cluster checks
aws sts get-caller-identity
aws eks list-clusters --region eu-north-1
kubectl get nodes

# Docker image publishing
docker pull 781863585520.dkr.ecr.eu-north-1.amazonaws.com/dev/claimdesk:day1
docker tag 781863585520.dkr.ecr.eu-north-1.amazonaws.com/dev/claimdesk:day1 rakeshkapilavayi/claimdesk:v1
docker push rakeshkapilavayi/claimdesk:v1
docker build -t rakeshkapilavayi/claimdesk:v2 .
docker push rakeshkapilavayi/claimdesk:v2

# Kubernetes configuration and deployment
kubectl apply -f k8s/config.yaml
kubectl apply -f k8s/postgres.yaml
kubectl rollout status deploy/postgres
kubectl apply -f k8s/app.yaml
kubectl rollout status deploy/claimdesk
kubectl get deploy,pods,svc

# API tests
kubectl port-forward svc/claimdesk 8080:80
curl localhost:8080/health
curl -X POST localhost:8080/claims -H "Content-Type: application/json" -d '{"policy_number":"MM-POL-10234","customer_name":"Priya Nair","claim_type":"motor","amount":45000,"description":"Front WINDSHIELD Damaged"}'
curl localhost:8080/claims

# Rolling update and rollback
kubectl set image deploy/claimdesk claimdesk=rakeshkapilavayi/claimdesk:v2
kubectl rollout status deploy/claimdesk
kubectl rollout history deploy/claimdesk
kubectl rollout undo deploy/claimdesk

# Scaling
kubectl scale deploy/claimdesk --replicas=5
kubectl scale deploy/claimdesk --replicas=1
kubectl scale deploy/claimdesk --replicas=3

# Self-healing
kubectl delete pod <pod-name>
kubectl get pods
kubectl port-forward pod/claimdesk-6fc86b9c7-qs4ms 8082:8000
curl -X POST localhost:8082/admin/crash
kubectl describe pod claimdesk-6fc86b9c7-qs4ms
```

**Security:** Passwords, Personal Access Tokens and other credentials
have intentionally been excluded from this report.
