# Zero Downtime Rollout Platform on AWS EKS

[![CI](https://github.com/sakshi060/zero-downtime-rollout-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/sakshi060/zero-downtime-rollout-platform/actions/workflows/ci.yml)
![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?logo=terraform&logoColor=white)
![AWS EKS](https://img.shields.io/badge/AWS-EKS%201.36-FF9900?logo=amazonaws&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-ARM64%20Graviton-326CE5?logo=kubernetes&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-SLO%20gate-E6522C?logo=prometheus&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions%20%2B%20OIDC-2088FF?logo=githubactions&logoColor=white)

A small platform that answers the two questions every release has to answer:

1. **Can I ship a new version while users are online, without a single failed request?**
2. **If the new version is bad, does it roll back by itself, fast, without waiting for a human?**

Both answers are measured, not claimed.

![Bad release caught and rolled back automatically](docs/images/demo-rollback.gif)

## Results

Measured on 28 Nov 2026 with Locust against the public ALB.

| Test | Result |
|---|---|
| Rolling restart of **every** pod under ~84 req/s (30 users, 3 min) | **15,188 requests, 0 failures**, median 39 ms |
| Bad release (`FAIL_RATE=0.3`: 30% of order requests return 500) | Gate saw **15.57%** error rate at ~45 s, ran `kubectl rollout undo`, **rolled back in 17 s** |
| Blast radius of that bad release | **664** failed requests, vs ~4,080 estimated with no gate (**~84% fewer**) |
| Autoscaling under load | HPA scaled the gateway **2 → 5 pods** |
| Infrastructure | **54 AWS resources** from Terraform in ~14 min; 2 × t4g.medium (ARM) across 2 AZs |

<details>
<summary>Raw output: zero-failure rollout</summary>

```
deployment "orders-api" successfully rolled out
Waiting for deployment "gateway" rollout to finish: 1 out of 5 new replicas have been updated...
deployment "gateway" successfully rolled out
Type  Name         Request Count  Failure Count  Median  Average  Max
GET   /            3009           0              36      47.7     2052
GET   /api/orders  12179          0              40      54.1     2094
      Aggregated   15188          0              39      52.8     2094
```
</details>

<details>
<summary>Raw output: automatic rollback</summary>

```
deployment.apps/orders-api env updated
Watching orders-api for 180s, SLO error rate <= 1.00%
05:48:03 error rate = 0.00%
05:48:18 error rate = 0.00%
05:48:33 error rate = 0.00%
05:48:48 error rate = 15.57%
SLO BREACHED (15.57% > 1.00%)
ROLLBACK: kubectl rollout undo deployment/orders-api -n app
deployment.apps/orders-api rolled back
deployment "orders-api" successfully rolled out
Rolled back in 17s
```
</details>

## Architecture

```mermaid
flowchart LR
    U[User / Locust] -->|HTTP, my IP only| ALB[AWS ALB<br/>readiness gates<br/>10s drain]
    subgraph EKS["EKS 1.36 · 2 × t4g.medium · 2 AZs"]
        GW[gateway<br/>2–6 pods, HPA] -->|DNS: orders-api:8000| OR[orders-api<br/>3–8 pods, HPA]
        PROM[Prometheus] -. scrape /metrics 15s .-> GW
        PROM -. scrape /metrics 15s .-> OR
        GRAF[Grafana] --> PROM
        LBC[AWS Load Balancer<br/>Controller] -. manages .-> ALB
    end
    ALB --> GW
    GATE[Release gate<br/>scripts/release_gate.py] -->|5xx ratio of user traffic| PROM
    GATE -->|SLO broken: kubectl rollout undo| OR

    subgraph CICD["CI/CD"]
        GH[GitHub Actions<br/>test → ARM build] -->|OIDC, no AWS keys| ECR[ECR<br/>immutable SHA tags]
    end
    ECR -->|pull| EKS
    TF[Terraform] -.-> EKS
    TF -.-> ECR
```

## How zero downtime works

It is not one setting. Six things work together:

| # | Mechanism | What it prevents |
|---|---|---|
| 1 | `maxSurge: 1`, `maxUnavailable: 0` | Capacity never drops during a rollout |
| 2 | Readiness probe on `/ready` every 5 s | No traffic to a pod that is not ready |
| 3 | ALB **readiness gate** (`target-type: ip`) | A pod counts as Ready only after the ALB marks it healthy, so old pods are not removed too early |
| 4 | `preStop: sleep 15` | Pod keeps serving while the ALB and kube-proxy stop routing to it |
| 5 | ALB deregistration delay 10 s | In-flight requests finish before the target is removed |
| 6 | PodDisruptionBudget | Voluntary disruptions (drains, upgrades) cannot take too many pods |

## How the automatic rollback works

`scripts/release_gate.py` (standard library only) watches a release:

1. Every 15 s it asks Prometheus for the error rate of **user** traffic:
   ```promql
   sum(rate(http_requests_total{namespace="app",service="orders-api",path!~"/health|/ready|/metrics",status=~"5.."}[1m]))
   / sum(rate(http_requests_total{namespace="app",service="orders-api",path!~"/health|/ready|/metrics"}[1m]))
   ```
2. If it is above the SLO (1%), it runs `kubectl rollout undo`, waits for the rollout, prints how long it took, and exits 1.
3. A control test proves the other side: a healthy release stays at 0.00% and passes.

## Lessons from running it for real

| What happened | Root cause | Fix |
|---|---|---|
| Ingress never got an address | `CreateTargetGroup` 400: health-check timeout (default 5 s) must be **smaller** than the interval (5 s) | `healthcheck-timeout-seconds: "3"` |
| One orders pod received **zero** requests | kube-proxy balances **connections**, not requests; the gateway's keep-alive connections stuck to one pod each | Documented. Options: connection max lifetime, client-side balancing, or L7 balancing via a service mesh |
| Gate could have missed real errors | `/health` and `/ready` probes (always 200) were counted, diluting the 5xx ratio | Excluded probe paths from the SLI |
| First gateway pods had no readiness gate | They were created before the ALB's TargetGroupBinding existed | Install the controller before the app; restart once the ALB exists |
| First load test sent 0 requests | Background Locust read the terminal → `SIGTTIN` stopped it | Run with `< /dev/null` |
| `terraform destroy` hung 60 min on a subnet | An orphaned VPC CNI network interface (`aws-K8S-i-…`, status `available`) still used the subnet and node security group | Found with `describe-network-interfaces`, deleted it, destroy completed |

## Screenshots

| ALB in the browser | Pods, HPA, PDB before teardown |
|---|---|
| ![ALB](docs/images/alb-browser.png) | ![Pods](docs/images/pods-hpa-pdb.png) |

| Grafana CPU during the tests | Grafana memory |
|---|---|
| ![CPU](docs/images/grafana-cpu.png) | ![Memory](docs/images/grafana-memory.png) |

## Repository layout

```
infra/                 Terraform: VPC, EKS, add-ons, LB controller IAM (destroyed nightly)
infra/shared/          Terraform: ECR repos + GitHub OIDC role (applied once, kept)
apps/orders-api/       FastAPI service: /orders, /health, /ready, /metrics, FAIL_RATE fault injection
apps/gateway/          FastAPI front door: calls orders-api with a 2s timeout, 502 on failure
k8s/app/               Namespace, ConfigMap, Deployments, Services, PDB, HPA, NodePort, Ingress
k8s/monitoring/        ServiceMonitor for Prometheus
load-tests/            Locust shopper (80% /api/orders, 20% /)
scripts/release_gate.py  SLO watcher with automatic rollback
.github/workflows/ci.yml Test matrix → ARM image build → push to ECR via OIDC
```

## Design decisions and trade-offs

| Decision | Why | Trade-off |
|---|---|---|
| Public subnets, no NAT gateway | Saves ~$32/month for a learning project | Nodes have public IPs; production would use private subnets + NAT |
| t4g.medium ARM (Graviton) | ~20% cheaper per vCPU | Images must be built for arm64 (native ARM CI runner) |
| EKS endpoint public but locked to my IP `/32` | Simple access without a VPN | IP changes need a tfvars update |
| No CPU limits, CPU requests set | CPU limits cause throttling and latency spikes; requests drive HPA and scheduling | Noisy-neighbour risk |
| Immutable ECR tags = git SHA | Exactly one commit is running, rollbacks are exact | Every change needs a new image |
| GitHub OIDC instead of access keys | No long-lived secrets; trust limited to this repo + `main` | Trust policy must match GitHub's `sub` format exactly |
| Plain YAML + `envsubst` for the app | Transparent and easy to learn from | No Helm release history; rollbacks use `kubectl rollout undo` |
| Separate `infra/shared` state | Nightly cluster destroy can never delete images or CI access | Two stacks to manage |
| Rolling update + gate (not canary) | Simple, proves the mechanism | Bad version still reaches all users briefly (664 failures) |

## Run it yourself

Prerequisites: AWS account (not the Free plan, which blocks t4g.medium), AWS CLI, Terraform, kubectl, Helm, Python 3.

```bash
# 1. Shared stack (once): ECR + GitHub OIDC role
cd infra/shared && terraform init && terraform apply

# 2. Cluster
cd ../ && cp terraform.tfvars.example terraform.tfvars   # set my_ip, cluster_version
terraform init && terraform apply
aws eks update-kubeconfig --region ap-south-1 --name rollout-platform-eks

# 3. AWS Load Balancer Controller (before the app, so readiness gates are injected)
helm repo add eks https://aws.github.io/eks-charts && helm repo update
helm install aws-load-balancer-controller eks/aws-load-balancer-controller -n kube-system \
  --set clusterName=rollout-platform-eks \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set region=ap-south-1 --set vpcId=$(terraform output -raw vpc_id)

# 4. App
cd ..
export ECR_REGISTRY=$(aws sts get-caller-identity --query Account --output text).dkr.ecr.ap-south-1.amazonaws.com
export IMAGE_TAG=<git SHA pushed by CI>
export MY_IP=$(curl -s https://checkip.amazonaws.com)
for f in k8s/app/*.yaml; do envsubst < "$f" | kubectl apply -f -; done

# 5. Monitoring
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace \
  --set alertmanager.enabled=false \
  --set prometheus.prometheusSpec.scrapeInterval=15s \
  --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false
kubectl apply -f k8s/monitoring/servicemonitor.yaml

# 6. Tests
ALB=$(kubectl -n app get ingress gateway -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
kubectl -n monitoring port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090 &
locust -f load-tests/locustfile.py --headless -u 30 -r 10 -t 180s --host http://$ALB < /dev/null &
kubectl -n app rollout restart deploy/orders-api deploy/gateway          # zero-downtime test
kubectl -n app set env deployment/orders-api FAIL_RATE=0.3               # bad release
python3 scripts/release_gate.py --watch 180 --interval 15                # auto rollback
```

### Teardown (order matters)

```bash
kubectl -n app delete ingress gateway     # the controller deletes the ALB, target group, security groups
# wait until this prints nothing:
aws elbv2 describe-load-balancers --region ap-south-1 --query 'LoadBalancers[].LoadBalancerName' --output text
kubectl delete ns app monitoring
cd infra && terraform destroy
```

If `destroy` hangs on a subnet, look for orphaned network interfaces:

```bash
aws ec2 describe-network-interfaces --filters Name=subnet-id,Values=<subnet-id> \
  --query 'NetworkInterfaces[].{id:NetworkInterfaceId,status:Status,desc:Description}' --output table
```

## What I would do next

- **Canary releases** with Argo Rollouts + Prometheus analysis (5% → 25% → 100%) to shrink the blast radius ~20×
- **GitOps** with Argo CD, so manual changes (`set env`, `rollout undo`) cannot drift from git
- **Private subnets + NAT**, HTTPS with an ACM certificate and a real domain
- **Karpenter** so HPA scale-outs never wait on full nodes
- **Hashed ConfigMaps** (Kustomize `configMapGenerator`) so config changes roll back with the app
- Right-size memory requests (pods use ~38 MiB of a 128 MiB request)

## Tech stack

Terraform · AWS (EKS, EC2 Graviton, ALB, ECR, IAM, KMS, VPC) · Kubernetes · Helm · AWS Load Balancer Controller · Prometheus · Grafana · Python (FastAPI, pytest) · Docker (multi-stage, non-root) · GitHub Actions (OIDC) · Locust
