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
```
