# Day 5 – Managed Database Integration, Kubernetes Autoscaling & Network Security

## 1. Overview

The main objective of Day 5 was to improve the production readiness of the ClaimDesk application by introducing managed database infrastructure, automatic workload scaling, and Kubernetes network security.

The tasks involved:

1. Creating a managed PostgreSQL-compatible database in a new AWS region.
2. Connecting the existing ClaimDesk application to the new database.
3. Deploying the application using Amazon ECR and Kubernetes.
4. Configuring Horizontal Pod Autoscaling (HPA).
5. Implementing Kubernetes NetworkPolicies to control application traffic.
6. Testing database connectivity, application functionality, and network restrictions.

## 2. AWS Infrastructure and Region Setup

A new AWS deployment environment was configured in the Hyderabad region (`ap-south-2`).

The existing Kubernetes infrastructure was reused, avoiding unnecessary creation or replacement of EC2 instances.

### Infrastructure components

- AWS EC2: Existing master and worker nodes.
- Kubernetes: Existing kubeadm cluster.
- Amazon VPC: Private networking for application and database communication.
- Amazon ECR: Container image repository.
- Amazon Aurora PostgreSQL: Managed database service.

The existing Ohio deployment was kept separate from the new regional setup.

## 3. Managed PostgreSQL Database Setup

### Objective

The application initially used a database running inside the Kubernetes environment. This setup was upgraded to use Amazon Aurora PostgreSQL, allowing database storage to operate independently of application Pods.

### Database configuration

- Database cluster: `claimdesk-pg-cluster`
- Database engine: Aurora PostgreSQL
- Engine version: 17.9
- Deployment model: Serverless v2
- Minimum capacity: 0.5 ACU
- Maximum capacity: 4 ACU
- AWS region: `ap-south-2`
- Database port: `5432`
- Accessibility: Private

### Networking and security

A dedicated DB Subnet Group was configured to identify the VPC subnets available for database deployment.

A separate Security Group was also created with the following restriction:

- Allow PostgreSQL traffic on TCP port `5432`.
- Permit connections only from the authorized Kubernetes node Security Group.
- Keep the database inaccessible from the public internet.

This ensures that database communication is restricted to the intended infrastructure.

### Database verification

The following AWS CLI commands were used to inspect the database configuration and status:

```bash
aws rds describe-db-clusters \
  --db-cluster-identifier claimdesk-pg-cluster \
  --region ap-south-2
```

The database was verified to be available with private networking enabled.

## 4. Connecting ClaimDesk to Amazon Aurora

After creating the managed database, the next step was to connect the existing ClaimDesk application to its writer endpoint.

### Secure credential management

Database credentials were maintained outside the GitHub repository using AWS Secrets Manager.

The connection string was synchronized into Kubernetes through a Secret named:

`claimdesk-db-secret`

The application received its database connection information through the `DATABASE_URL` environment variable.

SSL was enabled for database communication using:

```text
sslmode=require
```

### Application deployment

The ClaimDesk Docker image was built and pushed to Amazon ECR.

The Kubernetes Deployment was configured to:

- Pull the application image from ECR.
- Run two initial replicas.
- Use the managed Aurora database.
- Configure readiness and liveness probes.
- Apply CPU and memory resource requests and limits.
- Run the container as a non-root user.

The application was deployed in the `claimdesk` namespace.

### Verification

The application was checked using its health and readiness endpoints:

```bash
curl http://localhost:8080/health

curl http://localhost:8080/ready

curl http://localhost:8080/info
```

The database connection was also tested to confirm that the application could communicate with the managed PostgreSQL service.

## 5. Horizontal Pod Autoscaler (HPA)

### Objective

HPA was implemented to automatically adjust the number of ClaimDesk Pods according to CPU utilization.

Instead of manually increasing or decreasing replicas, Kubernetes can manage the application capacity based on workload demand.

### Configuration

| Parameter | Configuration |
|---|---|
| HPA name | claimdesk-hpa |
| Target | ClaimDesk Deployment |
| Metric | CPU utilization |
| Target utilization | 70% |
| Minimum replicas | 2 |
| Maximum replicas | 4 |
| Scale-down stabilization | 300 seconds |

### Metrics Server

Metrics Server was installed to provide Kubernetes with CPU and memory usage information.

```bash
kubectl top nodes

kubectl top pods -n claimdesk
```

### HPA verification

The following commands were used to inspect autoscaling:

```bash
kubectl get hpa -n claimdesk

kubectl describe hpa claimdesk-hpa -n claimdesk

kubectl get hpa -n claimdesk -w
```

The expected behaviour is that Kubernetes increases the number of replicas when CPU utilization exceeds the configured target and reduces the replica count when workload demand decreases.

## 6. Kubernetes NetworkPolicies

### Objective

NetworkPolicies were introduced to control communication between Kubernetes Pods and external services.

The main purpose was to prevent unnecessary network access while allowing the application to communicate with its required dependencies.

### Implemented policies

**1. Default Deny Policy**

Blocks incoming and outgoing traffic for selected Pods unless explicitly permitted by another policy.

**2. Ingress Allow Policy**

Permits approved client Pods and required Kubernetes node health probes to access ClaimDesk on TCP port `8000`.

**3. Egress Allow Policy**

Allows ClaimDesk to communicate with:

- Kubernetes DNS service.
- Managed PostgreSQL database on port `5432`.

**4. Client Egress Policy**

Allows approved client Pods to reach the ClaimDesk application and Kubernetes DNS.

### Network verification

```bash
kubectl get networkpolicy -n claimdesk

kubectl describe networkpolicy -n claimdesk
```

Application connectivity was tested after applying the policies.

The expected network behaviour was:

| Communication | Result |
|---|---|
| Approved client → ClaimDesk | Allowed |
| Kubernetes DNS → ClaimDesk Pods | Required DNS communication allowed |
| ClaimDesk → PostgreSQL | Allowed |
| Unauthorized Pod → PostgreSQL | Denied |
| ClaimDesk → Unapproved internet destination | Denied |

These policies provide an additional layer of protection for application and database communication.

## 7. Application and Database Validation

After completing the infrastructure and security configuration, the application was tested to ensure that all components were functioning correctly.

The following operations were performed:

1. Checked application health and readiness.
2. Verified communication with the Aurora PostgreSQL endpoint.
3. Submitted sample claim records through the API.
4. Retrieved stored claim records.
5. Checked Kubernetes Pod status.
6. Verified that application Pods could restart without losing previously stored claim data.

Since claim information was stored in the managed database, restarting application Pods did not remove the existing records.

## 8. Key Learnings

Through this assignment, I gained practical experience with:

- Deploying managed databases using Amazon Aurora PostgreSQL.
- Understanding AWS regions, VPCs, subnets and Security Groups.
- Connecting Kubernetes applications to managed database services.
- Managing sensitive database credentials using AWS Secrets Manager and Kubernetes Secrets.
- Publishing and deploying Docker images through Amazon ECR.
- Configuring Kubernetes Horizontal Pod Autoscaling.
- Understanding the role of Metrics Server.
- Implementing Kubernetes NetworkPolicies.
- Testing application health, database persistence and network connectivity.
- Improving application availability, scalability and security.

## 9. Final Outcome

The Day 5 assignment focused on moving ClaimDesk towards a more production-ready architecture.

The application was connected to a private managed Aurora PostgreSQL database in the Hyderabad AWS region. Kubernetes HPA was configured to manage application replicas based on CPU utilization, while NetworkPolicies restricted communication to approved network paths.

This exercise provided practical exposure to managed database infrastructure, Kubernetes autoscaling, container deployment, cloud networking and application security.

**Overall, the goal was to make ClaimDesk more scalable, secure and reliable by separating database infrastructure from application workloads and introducing automated resource management and network controls.**