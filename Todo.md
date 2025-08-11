# Project TODO — Heroku-like Kubernetes PaaS

This document lists all actionable tasks for building a Heroku-like Platform-as-a-Service on Kubernetes.

---

## ✅ Phase 0: Prerequisites & Repo Setup
- [ ] Create GitHub repository
- [ ] Add README.md and TODO.md
- [ ] Create `.github/ISSUE_TEMPLATE` and PR template
- [ ] Set up GitHub Projects board (Feature Release template)
- [ ] Define project labels, milestones, and automation
- [ ] Prepare domain and DNS credentials
- [ ] Set up secrets in GitHub (Docker creds, registry creds)



## ✅ Phase 1: Cluster Setup & Base Platform
- [ ] Provision Kubernetes cluster:
  - Local: Minikube, kind, or K3s
  - Production-like: EKS, GKE, DigitalOcean Kubernetes
- [ ] Install NGINX Ingress Controller:
   ```bash
  kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.9.1/deploy/static/provider/cloud/deploy.yaml
   ```

- [ ] Install cert-manager for TLS:
```bash
  kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.13.2/cert-manager.yaml
  ```
* [ ] Configure wildcard DNS (`*.yourpaas.com`) pointing to cluster IP



## ✅ Phase 2: GitOps Deployment with ArgoCD

* [ ] Install ArgoCD in `argocd` namespace
* [ ] Expose ArgoCD UI via port-forward or ingress
* [ ] Login and configure Git repository containing manifests
* [ ] Create Application CRDs for each app
* [ ] Enable automatic sync on Git changes

---

## ✅ Phase 3: Developer CI/CD (GitHub Actions)

* [ ] Create GitHub Actions workflow for:

  * Build Docker image
  * Push to container registry (Docker Hub or GHCR)
  * Update Helm/Kustomize deployment repo
* [ ] Store secrets in GitHub Actions
* [ ] Verify ArgoCD automatically syncs updates

---

## ✅ Phase 4: App Helm Charts

* [ ] Create generic Helm chart for app deployments
* [ ] Parameterize:

  * Image repo & tag
  * Ingress hostname
* [ ] Install test app via:

  ```bash
  helm install my-app ./charts/app --values ./my-values.yaml
  ```

---

## ✅ Phase 5: Observability with OpenTelemetry + Jaeger

* [ ] Deploy OpenTelemetry Operator:

  ```bash
  kubectl apply -f https://github.com/open-telemetry/opentelemetry-operator/releases/latest/download/opentelemetry-operator.yaml
  ```
* [ ] Configure OpenTelemetry Collector for tracing
* [ ] Deploy Jaeger Operator:

  ```bash
  kubectl create namespace observability
  kubectl apply -n observability -f https://github.com/jaegertracing/jaeger-operator/releases/latest/download/jaeger-operator.yaml
  ```
* [ ] Configure sample app to export traces to Jaeger
* [ ] Verify traces appear in Jaeger UI

---

## ✅ Phase 6: Monitoring & Auto-Rollback (Prometheus + Grafana)

* [ ] Install kube-prometheus-stack via Helm
* [ ] Create alert rules for:

  * CPU usage
  * Memory usage
  * Pod CrashLoopBackOff
* [ ] Configure Argo Rollouts or GitHub Actions to auto-revert on failure

---

## ✅ Phase 7: UX — Developer CLI or Web UI (Optional)

* [ ] Build CLI (`paas deploy <app>`)
* [ ] Build Web UI with:

  * App list
  * Logs viewer
  * Deploy/Rollback buttons
* [ ] Secure UI with authentication

---

## 📦 Deliverables

* [ ] Fully functional Kubernetes PaaS
* [ ] GitOps via ArgoCD
* [ ] CI/CD via GitHub Actions
* [ ] TLS-secured Ingress
* [ ] Observability (OpenTelemetry + Jaeger)
* [ ] Monitoring (Prometheus + Grafana)
* [ ] Optional CLI/Web UI



