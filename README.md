# Kubernetes GitOps Pipeline

A small platform engineering project that deploys and monitors a FastAPI application on Kubernetes using Helm, Argo CD, Prometheus, and Grafana. The project uses GitHub Actions for CI and container publishing, with Git as the source of truth for application deployment and monitoring configuration.

## Why I Built This

My platform engineering work has included Kubernetes, Helm, GitHub Actions, containerized applications, and production deployment workflows. I built this project to bring those pieces together in a small environment where I could work through the full delivery lifecycle myself.

The main goal was to gain hands-on experience with **GitOps and Argo CD**: defining the application state in Git, allowing Argo CD to reconcile that state into Kubernetes, and separating CI responsibilities from deployment.

The project currently includes:

- A Python FastAPI service with health, version, and Prometheus metrics endpoints
- A multi-stage Docker build using `uv`, with support for AMD64 and ARM64 architectures
- A Helm chart with resource requests and limits and Kubernetes readiness/liveness probes
- GitHub Actions for application testing, linting, Helm and Docker validation, container builds, and publishing to GHCR
- A local Kubernetes cluster running in Minikube
- Argo CD using an app-of-apps pattern to manage application and monitoring deployments
- Prometheus and Grafana deployed using the `kube-prometheus-stack` Helm chart
- A ServiceMonitor for collecting application metrics and a version-controlled Grafana dashboard for visualizing request rates, latency, and availability

## Architecture

![Architectural diagram of GitOps pipeline](kubernetes-gitops-pipeline.png)

GitHub Actions handles CI and publishes SHA-tagged, multi-architecture container images to GHCR. The desired image version is defined in the Helm chart's values file.

Argo CD watches the repository and reconciles the declared state of both the application and monitoring stack with the Minikube cluster.

Prometheus scrapes the FastAPI metrics endpoint using a ServiceMonitor. Grafana queries Prometheus and visualizes application metrics through a dashboard provisioned from Git.

## Prerequisites

To run the project locally through Argo CD, install:

- [Git](https://git-scm.com/)
- [Docker](https://docs.docker.com/get-docker/)
- [Minikube](https://minikube.sigs.k8s.io/docs/start/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

Argo CD itself will be installed into the Kubernetes cluster during deployment. The Argo CD CLI is optional and is not required to run the project.

### Additional tools for local development

- [Helm](https://helm.sh/docs/intro/install/)
- [uv](https://docs.astral.sh/uv/getting-started/installation/)

## Deploy Locally

### 1. Clone the repository

```bash
git clone https://github.com/meghanleia/kubernetes-gitops-pipeline.git
cd kubernetes-gitops-pipeline
```

### 2. Start Minikube

```bash
minikube start
```

Confirm that the cluster is available:

```bash
kubectl get nodes
```

### 3. Install Argo CD

Create the Argo CD namespace:

```bash
kubectl create namespace argocd
```

Install Argo CD:

```bash
kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Wait for the Argo CD workloads to become ready:

```bash
kubectl wait \
  --for=condition=Available \
  deployment/argocd-server \
  -n argocd \
  --timeout=180s
```

### 4. Bootstrap the GitOps deployment

Apply the root Argo CD application:

```bash
kubectl apply -f argocd/root-app.yaml
```

The root application watches the `argocd/` directory and creates two Argo CD applications:
- `fastapi-app` — deploys the FastAPI application to the `default` namespace.
- `kube-prometheus-stack` — deploys the monitoring stack to the `monitoring` namespace, including the application ServiceMonitor and Grafana dashboard configuration.

Open a second terminal window and create a route for the FastAPI app:

```bash
minikube tunnel
```

Leave the terminal window open and return to the previous terminal.

Check the status of the Argo CD applications (this may take a minute):

```bash
kubectl get applications -n argocd
```

Check the application workload:

```bash
kubectl get pods,svc -n default
```

Check the monitoring workloads:

```bash
kubectl get pods,svc -n monitoring
```

Wait for reconciliation to complete and for the application and monitoring workloads to become ready before proceeding.

### 5. Access the FastAPI application

Expose the application through Minikube:

```bash
minikube service fastapi-app --url
```

Minikube will print a local URL similar to:

```text
http://127.0.0.1:57123
```

> **Note:** Depending on your operating system and Minikube driver, `minikube service fastapi-app --url` may keep this terminal process running while it maintains a network tunnel. This is expected on macOS with the Docker driver. If the command remains active, leave the terminal open and use another terminal for the commands below.

Set the returned URL as an environment variable:

```bash
export APP_URL="http://127.0.0.1:57123"
```

Replace the example URL with the URL returned by Minikube.

Test the application:

```bash
curl "$APP_URL/"
```

Health check:

```bash
curl "$APP_URL/health"
```

Application version:

```bash
curl "$APP_URL/api/version"
```

Prometheus-format application metrics:

```bash
curl "$APP_URL/api/metrics"
```

The same endpoints can also be opened directly in a browser.

### 6. Access the monitoring dashboard

Prometheus and Grafana are deployed automatically through Argo CD using the `kube-prometheus-stack` Helm chart. The Prometheus data source and FastAPI dashboard are provisioned as part of the deployment.

#### Access Grafana

Forward the Grafana Service to a local port:

```bash
kubectl port-forward -n monitoring svc/kube-prometheus-stack-grafana 3000:80
```

Leave this terminal open and navigate to http://localhost:3000.

In a separate terminal, retrieve the initial Grafana admin password:

```bash
kubectl get secret -n monitoring kube-prometheus-stack-grafana \
  -o jsonpath='{.data.admin-password}' | base64 --decode
echo
```

Log in with the username `admin` and the retrieved password. Click "Skip" if prompted to change your password.

This configuration is intended for local development and testing only. Change the initial password before using Grafana in a shared environment.

Navigate to **Dashboards → FastAPI Application Metrics.**

The dashboard includes:
- HTTP requests per second by route
- Average HTTP request duration by route
- Application scrape availability

Generate traffic by visiting the FastAPI endpoints described in Step 5. Allow time for Prometheus to collect metrics, then refresh the dashboard.

![Screenshot of Grafana Dashboard](grafana-dashboard-screenshot.png)

#### Access Prometheus (optional)

In a separate terminal, forward the Prometheus Service:

```bash
kubectl port-forward -n monitoring svc/kube-prometheus-stack-prometheus 9090:9090
```

Navigate to http://localhost:9090 to query application metrics or verify that the FastAPI scrape target is available.

#### Dashboard provisioning

The Grafana dashboard definition is stored in Git and provisioned through a Kubernetes ConfigMap. The dashboard and its PromQL queries are recreated automatically when the cluster is rebuilt. Historical metrics are not retained when the Minikube cluster is deleted.

When finished with the dashboard, press `Ctrl-C` in the terminals running the port-forward commands.

When finished with the FastAPI app, return to the terminal running the Minikube service tunnel and press `Ctrl-C` to close it.

## GitOps Workflow

The Argo CD applications use automated sync with pruning and self-healing enabled.

Changes to the Helm charts, monitoring configuration, and dashboard definition are committed to Git rather than applied directly to the cluster. Argo CD reconciles the declared state with the live Kubernetes environment.

The repository includes two GitHub Actions workflows:

- **PR Stage Validate** — runs pytest and flake8, validates the Docker build, and renders the FastAPI Helm chart.
- **PR Merge Build and Push** — builds AMD64 and ARM64 container images following application changes to main and publishes SHA-tagged images to GitHub Container Registry.

To deploy a new application build, update the image tag in helm-charts/fastapi-app/values.yaml and commit the change. Argo CD detects the updated configuration and reconciles the deployment.

## Local Development

Install dependencies:

```bash
uv sync --project app
```

Run the FastAPI application:

```bash
uv run --project app fastapi dev app/src/main.py
```

Run tests:

```bash
uv run --project app pytest app/tests
```

Render the Helm manifests locally:

```bash
helm template fastapi-app ./helm-charts/fastapi-app \
  --values ./helm-charts/fastapi-app/values.yaml
```

## Destroy the Environment

Stop any active port-forwarding sessions and the minikube tunnel, then delete the local Minikube cluster:

```bash
minikube delete
```

This removes the application, Argo CD installation, monitoring stack, Kubernetes resources, and cluster-local storage.

The deployment and dashboard configuration remain in Git and can be recreated by following the deployment instructions.
