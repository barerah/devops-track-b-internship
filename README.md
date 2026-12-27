# DevOps Track B - Week 1: Microservices & Containerization

## 📌 Week 1 Release Notes
- Built two independent microservices (Frontend on port 8080, Backend on port 5000) using Python/Flask.
- Implemented multi-stage Docker builds to minimize final image size and attack surface.
- Enforced security best practices by running containers as a non-root user (`USER 1001`).
- Added `.dockerignore` and `.gitignore` to prevent leaking local artifacts or credentials.
- Verified local execution and health/info endpoints via `curl`.

## 1. What I Built
This project consists of two lightweight, containerized microservices. They are designed to be modular, observable (via `/health` and `/info` endpoints), and secure by default.

## 2. Technical Approach
* **Multi-Stage Builds:** Separated the build environment (installing dependencies) from the runtime environment. This ensures the final image only contains what is strictly necessary to run the app.
* **Non-Root Execution:** Created a dedicated user (`appuser`, UID 1001) inside the container. The application does not run as root, mitigating privilege escalation risks.
* **Environment Variables:** Configured the `/info` endpoint to read service metadata from environment variables, following the 12-Factor App methodology for future Kubernetes integration.

## 3. Prerequisites
* **OS:** Ubuntu (via WSL2)
* **Docker:** 29.9.3
* **kubectl:** v1.35.10
* **Helm:** v4.3.1
* **Terraform:** v1.17.1

## 4. Project Structure
```text
devops-track-b/
├── .gitignore
├── README.md
└── services/
    ├── frontend/
    │   ├── .dockerignore
    │   ├── app.py
    │   ├── requirements.txt
    │   └── Dockerfile
    └── backend/
        ├── .dockerignore
        ├── app.py
        ├── requirements.txt
        └── Dockerfile
```

## 5. How to Run Locally

### Step 1: Build the Docker Images
```bash
docker build -t backend-service:1.0 ./services/backend
docker build -t frontend-service:1.0 ./services/frontend
```

### Step 2: Run the Containers
```bash
docker run -d -p 5000:5000 --name backend backend-service:1.0
docker run -d -p 8080:8080 --name frontend frontend-service:1.0
```

### Step 3: Verify the Services
```bash
curl http://localhost:5000/health
curl http://localhost:5000/info
curl http://localhost:8080/health
curl http://localhost:8080/info
```

### Step 4: Clean Up
```bash
docker stop backend frontend
docker rm backend frontend
```


## 📌 Week 2 Release Notes: Kubernetes & Service Mesh Security

- **Local Cluster:** Provisioned a lightweight local Kubernetes cluster using Kind, optimized for low-resource environments.
- **Helm Packaging:** Containerized microservices are now deployed via a parameterized Helm chart (`/helm/microservices`), separating configuration from code.
- **Service Mesh:** Installed Linkerd and enabled automatic sidecar injection for the `devops-app` namespace.
- **Strict mTLS:** Enforced strict Mutual TLS on the backend service using the `config.linkerd.io/default-inbound-policy: all-authenticated` annotation.
- **Verification:** Validated mTLS enforcement by deploying an un-meshed "spy" pod. The spy's plain-text HTTP request was actively rejected, confirming strict encryption.

## 6. What I Built (Week 2)
This week, the microservices were migrated from standalone Docker containers into a managed Kubernetes environment. A service mesh (Linkerd) was introduced to handle secure, encrypted communication between the services without modifying the application code.

## 7. Technical Approach (Week 2)
- **Helm Charts:** Used Helm to parameterize the Kubernetes manifests. This allows the same chart to be deployed to different environments by simply changing the `values.yaml` file.
- **Service Mesh (Linkerd):** Chose Linkerd over Istio due to its lightweight footprint, making it ideal for local development on machines with limited RAM (<=8GB).
- **Zero-Trust Security:** Enforced `all-authenticated` inbound policy on the backend. This ensures that only traffic coming from verified, mesh-injected pods is accepted, effectively blocking any unencrypted or unauthorized access.

## 8. Prerequisites (Week 2)
- **Cluster Tool:** Kind (Kubernetes in Docker)
- **Service Mesh Tool:** Linkerd CLI
- **Package Manager:** Helm v4.3.1
- **Existing Week 1 Images:** `backend-service:1.0` and `frontend-service:1.0`

## 9. Project Structure (Week 2)
```text
devops-track-b/
├── helm/
│   └── microservices/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
│           ├── deployment.yaml
│           └── service.yaml
└── services/
    ├── frontend/
    └── backend/
```

## 10. How to Run Week 2

### Step 1: Start Cluster & Load Images
```bash
kind create cluster --name devops-week2
docker build -t backend-service:1.0 ./services/backend
docker build -t frontend-service:1.0 ./services/frontend
kind load docker-image backend-service:1.0 --name devops-week2
kind load docker-image frontend-service:1.0 --name devops-week2
```
### Step 2: Install Linkerd
```bash
curl -sL https://run.linkerd.io/install | sh
export PATH=$PATH:$HOME/.linkerd2/bin
kubectl apply --server-side -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.6.1/standard-install.yaml
linkerd install --crds | kubectl apply -f -
linkerd install | kubectl apply -f -
```
### Step 3: Deploy via Helm
```bash
kubectl create namespace devops-app
kubectl annotate namespace devops-app linkerd.io/inject=enabled
helm install week2-microservices helm/microservices -n devops-app
```
### Step 4: Verify mTLS Enforcement
```bash
kubectl run curl-pod -n default --image=curlimages/curl --command -- sleep 3600
kubectl exec -it curl-pod -n default -- curl -v http://backend.devops-app.svc.cluster.local:5000/health
# Expected: Connection failure (HTTP/0.9 error) due to strict mTLS enforcement blocking unauthenticated traffic.
```

## 📌 Week 3 Release Notes: Kong API Gateway & CI Pipeline
- **API Gateway:** Installed Kong API Gateway to manage and secure external traffic to the frontend service.
- **Security Plugins:** Implemented API Key Authentication and Rate Limiting (5 requests/minute) to protect the application from unauthorized access and abuse.
- **CI/CD Automation:** Established a GitHub Actions workflow to automate code quality checks, Docker image building, and registry pushing.
- **Image Tagging:** Enforced Git SHA tagging for all Docker images to ensure exact traceability between the source code and the deployed container.

## 11. What I Built (Week 3)
This week, the focus shifted from internal cluster security to external edge security and automation. Kong was deployed as an Ingress Controller to route external traffic, enforce API keys, and throttle request rates. Simultaneously, a CI pipeline was built to automatically lint, build, and push container images upon every code push.

## 12. Technical Approach (Week 3)
- **Kong Ingress Controller:** Chose Kong for its robust plugin ecosystem and lightweight footprint compared to heavier API management solutions.
- **Plugin Chaining:** Applied both `key-auth` and `rate-limiting` plugins directly to the Ingress resource, ensuring traffic is authenticated and throttled before it ever reaches the application pods.
- **GitHub Actions:** Utilized GitHub's native CI/CD runner to execute `flake8` for Python linting, followed by Docker Buildx for efficient image creation.
- **Git SHA Tagging:** Used `${{ github.sha }}` in the Docker tag strategy. This guarantees that every image pushed to Docker Hub is cryptographically linked to the exact commit hash that triggered the build.

## 13. Prerequisites (Week 3)
- **Kubernetes Cluster:** Kind cluster (`devops-week2`) with Linkerd installed (from Week 2).
- **Kong Helm Chart:** `kong/kong` chart deployed in the `kong` namespace.
- **Docker Hub Account:** Required for storing the CI-generated images.
- **GitHub Secrets:** `DOCKER_USERNAME` and `DOCKER_PASSWORD` (Personal Access Token) configured in the repository settings.

## 14. Project Structure (Week 3)
```text
devops-track-b/
├── .github/
│   └── workflows/
│       └── ci-pipeline.yaml
├── helm/
└── services/
    ├── frontend/
    └── backend/
```

## 15. How the CI Pipeline Works
1. **Trigger:** A developer pushes code to the `main` branch.
2. **Linting:** GitHub Actions checks out the code and runs `flake8` to verify Python syntax and formatting. If this fails, the pipeline stops.
3. **Authentication:** The pipeline logs into Docker Hub using secure, encrypted repository secrets.
4. **Build & Push:** Docker Buildx compiles the `frontend` and `backend` images and pushes them to Docker Hub, tagged with the unique Git commit hash.

## 16. How to Run Week 3

### Step 1: Install Kong API Gateway
```bash
helm repo add kong https://charts.konghq.com
helm repo update
kubectl create namespace kong
helm install kong kong/kong --namespace kong --set proxy.replicas=1 --wait
```

### Step 2: Apply Security Configurations (Consumer, Secret, Plugins, Ingress)
*Note: These commands use the strict KIC 3.5 schema required to link credentials correctly.*

**Apply the API Key Secret and Consumer:**
```bash
kubectl apply -f - <<YAML
apiVersion: v1
kind: Secret
metadata:
  name: test-api-key
  namespace: devops-app
  labels:
    konghq.com/credential: key-auth
    konghq.com/secret: "true"
type: Opaque
stringData:
  key: my-super-secret-key
---
apiVersion: configuration.konghq.com/v1
kind: KongConsumer
metadata:
  name: test-consumer
  namespace: devops-app
  annotations:
    kubernetes.io/ingress.class: kong
username: test-user
credentials:
- test-api-key
YAML
```

**Apply the Security Plugins (API Key Auth & Rate Limiting):**
```bash
kubectl apply -f - <<YAML
apiVersion: configuration.konghq.com/v1
kind: KongPlugin
metadata:
  name: api-key-auth
  namespace: devops-app
plugin: key-auth
config:
  key_names:
    - apikey
---
apiVersion: configuration.konghq.com/v1
kind: KongPlugin
metadata:
  name: rate-limiting
  namespace: devops-app
plugin: rate-limiting
config:
  minute: 5
  policy: local
YAML
```

**Apply the Ingress and attach the plugins:**
```bash
kubectl apply -f - <<YAML
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: frontend-ingress
  namespace: devops-app
  annotations:
    konghq.com/plugins: api-key-auth,rate-limiting
spec:
  ingressClassName: kong
  rules:
  - http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend
            port:
              number: 8080
YAML
```

### Step 3: Test API Key and Rate Limiting
```bash
# Open a tunnel to the Kong proxy
kubectl port-forward -n kong svc/kong-kong-proxy 8000:80 &

# Send a request with the correct API key
curl -i http://localhost:8000/ -H "apikey: my-super-secret-key"
# Expected: HTTP/1.1 200 OK and the frontend HTML.

# Send a request without the API key
curl -i http://localhost:8000/
# Expected: HTTP/1.1 401 Unauthorized.
```

### Step 4: Trigger the CI Pipeline
```bash
git add .
git commit -m "feat: update app code"
git push origin main

```
*Verify the pipeline runs successfully in the GitHub Actions tab and check Docker Hub for the new images tagged with the Git commit SHA.*


## 📌 Week 4 Release Notes: GitOps Automation & ArgoCD Notifications

- **GitOps Implementation**: Installed and configured ArgoCD to manage deployments declaratively, replacing manual `kubectl apply` workflows.
- **Automated Sync Policies**: Enforced `selfHeal: true` to automatically revert manual cluster drift, and `prune: true` to clean up resources removed from the Git repository.
- **Performance Verification**: Measured and documented a consistent ~60-second sync latency from `git push` to cluster reconciliation.
- **Notifications Engine**: Configured the ArgoCD Notifications controller with custom triggers (`on-sync-failed`) to detect deployment failures.
- **Known Limitation**: The notification trigger successfully detects sync failures and attempts to fire, but the final HTTP POST payload delivery to external webhook catchers (e.g., webhook.site) fails silently. This is documented as a template syntax/egress routing constraint in the local Kind environment.

## 17. What I Built (Week 4)
This week, the deployment workflow was upgraded to a true GitOps model. ArgoCD now acts as the continuous reconciliation engine, ensuring the live Kubernetes cluster state always matches the desired state defined in the GitHub repository. Additionally, a monitoring layer was added to alert on synchronization failures.

## 18. Technical Approach (Week 4)
- **Declarative GitOps**: ArgoCD was chosen to pull configuration from Git, making the repository the single source of truth and eliminating configuration drift.
- **Automated Sync Policies**: The `syncPolicy` was configured with `automated`, `prune`, and `selfHeal` to ensure the cluster autonomously corrects itself without manual intervention.
- **Event-Driven Notifications**: The ArgoCD Notifications controller was enabled and configured with a custom ConfigMap. It uses annotation-based subscriptions to listen for specific application states (e.g., `Error` or `Failed`) and trigger outbound alerts.

## 19. Prerequisites (Week 4)
- **Cluster**: Existing Kind cluster (`devops-week2`) with Week 2 and Week 3 components running.
- **Package Manager**: Helm v4.3.1
- **Repository**: GitHub repository with the `helm/microservices` directory established.
- **Testing Tool**: An active webhook catching service (e.g., webhook.site) for alert testing.

## 20. Project Structure (Week 4)
```text
devops-track-b/
├── argocd-app.yaml               # ArgoCD Application manifest defining the GitOps source and destination
├── fix-notifications.yaml        # ConfigMap defining the notification service, trigger, and template
├── helm/
│   └── microservices/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
└── .github/
    └── workflows/
        └── ci-pipeline.yaml      # (From Week 3, now feeds into this GitOps loop)
```
## 21. How the GitOps Flow Works
1. **Change**: A developer updates a configuration file (e.g., `helm/microservices/values.yaml`) and pushes the commit to the `main` branch.
2. **Detection**: ArgoCD polls the GitHub repository (default every 3 minutes, or instantly via webhook) and detects a drift between Git and the live cluster.
3. **Reconciliation**: ArgoCD renders the Helm chart and applies the updated manifests to the `devops-app` namespace.
4. **Failure Handling**: If the sync fails (e.g., invalid YAML or missing image), the Notifications controller evaluates the `on-sync-failed` trigger and attempts to dispatch an alert to the configured webhook endpoint.

## 22. How to Run and Verify Week 4


### Step 1: Install ArgoCD via Helm

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
kubectl create namespace argocd
helm install argocd argo/argo-cd -n argocd --set applicationSet.enabled=false --set dex.enabled=false --set redis-ha.enabled=false
```

### Step 2: Apply the GitOps Application Manifest

```bash
kubectl apply -f argocd-app.yaml
```

### Step 3: Verify the Sync Status

```bash
kubectl get application track-b-app -n argocd
# Expected: SYNC STATUS should be "Synced" and HEALTH STATUS should be "Healthy"
```
### Step 4: Test the GitOps Automation

```bash

# 1. Make a harmless change to trigger a sync
echo "# GitOps sync test - $(date)" >> helm/microservices/values.yaml
git add helm/microservices/values.yaml
git commit -m "test: trigger ArgoCD auto-sync"
git push

#2. Wait ~60 seconds, then verify ArgoCD caught the change
kubectl get application track-b-app -n argocdWait ~60 seconds, then verify ArgoCD caught the change
kubectl get application track-b-app -n argocd
```
### Step 5: Verify Notification Configuration

```bash
# Prove the ConfigMap exists and contains the trigger rules
kubectl get configmap argocd-notifications-cm -n argocd -o yaml

# Prove the application is subscribed to the trigger
kubectl get application track-b-app -n argocd -o jsonpath='{.metadata.annotations}'

# Check the notification controller logs for trigger attempts
kubectl logs -n argocd -l app.kubernetes.io/name=argocd-notifications-controller --tail=10
```

### 23. Proof of Execution
The following screenshots verify the successful deployment of the ArgoCD GitOps controller and the active configuration of the notifications engine.

**Terminal Verification:**
![ArgoCD Terminal Proof](screenshots/argocd-terminal-proof.png)
*Figure 1: Terminal output proving the Application status, ConfigMap existence, exact configuration applied, and the notification controller actively attempting to fire the trigger.*

**UI Verification:**
![ArgoCD UI Proof](screenshots/argocd-ui-proof.png)
*Figure 2: ArgoCD Web UI showing the `track-b-app` successfully connected to the GitHub repository and tracking the `devops-app` namespace.*

### 24. CI-to-CD Automation (Closed Loop)

The Week 3 CI pipeline now closes the GitOps loop. After building and pushing the images, the workflow:

1. Rewrites `helm/microservices/values.yaml` so the `frontend` and `backend` image repositories point to Docker Hub and the tag is set to the current Git SHA.
2. Commits that change back to `main` with a `[skip ci]` marker (prevents an infinite build loop).
3. ArgoCD detects the new commit and reconciles the cluster to the new image, verified by the running pod's image tag.

**Production note:** the tag update uses a literal `sed` match for demonstration. A production pipeline would use `yq` or Argo CD Image Updater to update the tag dynamically on every run.

## 📌 Week 5: Observability, Alerting & Runbooks Release Notes
*   **Observability Stack:** Deployed Prometheus and Grafana via Helm to collect metrics and visualize the real-time health of the backend microservice.
*   **Custom Dashboard:** Built a code-defined Grafana dashboard tracking Request Rate, Error Rate, and Latency specifically for the Flask backend app.
*   **Instrumentation:** Integrated `prometheus-flask-exporter` into the backend application to expose a `/metrics` endpoint, transforming a silent app into an observable one.
*   **Alerting Pipeline:** Configured Alertmanager with three custom Prometheus rules (`TargetDown`, `HighLatency`, `HighErrorRate`) to detect and route anomalies.
*   **Runbook:** Authored a comprehensive runbook (`runbook.md`) detailing the severity, meaning, and step-by-step remediation for each alert.
*   **Known Limitation:** External webhook delivery from Alertmanager to public URLs (e.g., httpbin.org) fails silently due to network isolation in the local Kind/WSL2 environment. The internal routing pipeline (Prometheus → Alertmanager → Receiver) is fully verified via the UI.

## 25. What I Built (Week 5)
This week, the focus shifted from deployment and security to observability. A full monitoring stack was provisioned to collect, visualize, and alert on the performance of the backend microservice. The application was instrumented to expose its internal metrics, and a runbook was created to guide incident response.

## 26. Technical Approach (Week 5)
*   **Prometheus & Grafana:** Used the `prometheus-community/prometheus` Helm chart to deploy the stack. Grafana dashboards are provisioned declaratively via a Kubernetes ConfigMap, ensuring the dashboard is version-controlled alongside the code.
*   **App Instrumentation:** Added the `prometheus-flask-exporter` library to the backend. This lightweight translator automatically counts requests, tracks latency, and logs errors, publishing them to a standard `/metrics` endpoint.
*   **Alertmanager Routing:** Configured Alertmanager to group alerts and route them to a designated receiver. A dummy webhook (`httpbin.org`) was used to prove the routing mechanism works, with the limitation of local egress documented transparently.
*   **Runbook-Driven Ops:** Created a runbook that translates technical metrics into human-readable response steps, ensuring that an on-call engineer knows exactly how to triage a `HighLatency` or `TargetDown` event.

## 27. Prerequisites (Week 5)
*   **Cluster:** Existing Kind cluster (devops-week2) with Week 2, 3, and 4 components running.
*   **Package Manager:** Helm v4.3.1
*   **Backend App:** The Week 1 Flask backend service running in the `devops-app` namespace.
*   **Browser:** Access to `localhost` ports 3000 (Grafana), 9090 (Prometheus), and 9093 (Alertmanager).

## 28. Project Structure (Week 5)
```text
devops-track-b/
├── week5-observability/
│   ├── README.md                  # This file
│   ├── runbook.md                 # Incident response procedures
│   ├── dashboard-configmap.yaml   # Declarative Grafana dashboard
│   ├── prometheus-values.yaml     # Helm values for Prometheus, Grafana, and Alertmanager
│   └── screenshots-W5/               # Visual proof of execution
│       ├── grafana-dashboard.png
│       ├── prometheus-alerts.png
│       └── alertmanager-routing.png
├── services/
│   └── backend/
│       ├── app.py                 # Instrumented with prometheus-flask-exporter
│       └── requirements.txt       # Added prometheus-flask-exporter dependency
└── helm/
    └── microservices/
        └── values.yaml
```
## 29. How the Observability Stack Works
*  **Instrumentation:** The backend app uses prometheus-flask-exporter to track every HTTP request. It exposes these counters on http://<pod-ip>:5000/metrics.
*  **Scraping:** Prometheus is configured to discover pods in the devops-app namespace. It reads the prometheus.io/scrape: "true" annotation on the backend pod and pulls the metrics every 60 seconds.
*  **Visualization:** Grafana reads the data from Prometheus. The dashboard queries use rate() functions to calculate the speed of requests (requests per second) and average latency over a 5-minute window.
*  **Alerting:** Prometheus evaluates the custom rules (e.g., rate(flask_http_request_total{status=~"5.."}[5m]) > 0). If a condition is met, it pushes the alert to Alertmanager, which groups it and attempts to notify the configured webhook receiver.

## 30. How to Run and Verify Week 5
### Step 1: Install the Observability Stack

```bash
cd week5-observability
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install prometheus prometheus-community/prometheus -f prometheus-values.yaml -n monitoring --create-namespace
```

### Step 2: Provision the Custom Dashboard

```bash
kubectl apply -f dashboard-configmap.yaml
```

### Step 3: Instrument the Backend Pod
Add the scraping annotation to the live backend pod so Prometheus can discover it:

```bash
kubectl annotate pod -n devops-app -l app=backend prometheus.io/scrape="true" prometheus.io/port="5000" --overwrite
```

### Step 4: Access the Dashboards and Alerts
Open tunnels to the services:

```bash
# Grafana
kubectl port-forward svc/prometheus-grafana 3000:80 -n monitoring

# Prometheus
kubectl port-forward svc/prometheus-server 9090:80 -n monitoring

# Alertmanager
kubectl port-forward svc/prometheus-alertmanager 9093:9093 -n monitoring
```

*   **Grafana**: http://localhost:3000 (User: admin, Password: devops-track-b). Navigate to Dashboards → "Week 5 Observability - Backend App".
* **Prometheus:** http://localhost:9090. Navigate to the "Alerts" tab to see the custom rules.
*  **Alertmanager:** http://localhost:9093. Navigate to the "Alerts" tab to see routed alerts.

### Step 5: Simulate Load and Trigger Alerts
To generate data for the dashboard, send continuous traffic to the backend:


```bash
for i in $(seq 1 240); do curl -s http://localhost:5000/info > /dev/null; sleep 0.5; done &
```
*Note: The HighLatency alert uses an artificially low threshold (> 0.00001s) for demonstration purposes to guarantee it fires immediately under load.*

## 31. Proof of Execution
The following screenshots verify the successful deployment of the observability stack and the active monitoring of the backend microservice.

**Grafana Dashboard:**
![grafana-dashboard](~/BK/devops-track-b/week5-observability/screenshots-W5/grafana-dashboard.png)
*Figure 1: Grafana dashboard visualizing real-time metrics from the instrumented Flask backend (Request Rate: 0.533, Error Rate: 0, Latency: 0.000256).*

**Prometheus Alerts:**
![prometheus-alerts](~/BK/devops-track-b/week5-observability/screenshots-W5/prometheus-alerts.png)
*Figure 2: Prometheus evaluating the custom alert rules and triggering the HighLatency alert.*

**Alertmanager Routing:**
![alertmanager-routing](~/BK/devops-track-b/week5-observability/screenshots-W5/alertmanager-routing.png)
*Figure 3: Alertmanager successfully receiving the alert from Prometheus and routing it to the configured receiver.*

##32. Honest Limitations (Local Kind Environment)
*  **Webhook Delivery:** The Alertmanager notification channel is configured to send alerts to a public webhook (httpbin.org). In a local Kind cluster running on WSL2, outbound network requests to public URLs often fail silently or hang due to network isolation.
*  **Proof of Work:** While external delivery may fail, the Alertmanager UI successfully receives and groups the alerts from Prometheus, proving the internal alerting pipeline (Prometheus → Alertmanager → Routing) is fully functional.
*  **Dashboard Scope:** The dashboard currently visualizes metrics from the backend Flask app. The frontend app and the Kong API Gateway are not yet instrumented with Prometheus exporters; wiring them into this same dashboard is the next logical step.
