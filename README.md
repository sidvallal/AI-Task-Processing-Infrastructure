# AI Task Platform Infrastructure GitOps

This repository contains only deployment infrastructure for the AI Task Processing Platform.

It is designed to be watched by Argo CD so Kubernetes changes are made through Git instead of manual `kubectl apply` commands.

## Repository Split

App repository:

- Frontend source code
- Backend source code
- Python worker source code
- Dockerfiles and application development files

Infra repository:

- Kubernetes manifests under `k8s/`
- Argo CD configuration under `argocd/`
- Deployment and GitOps documentation
- No application source code

## Repository Structure

```text
ai-task-platform-infra/
├── k8s/
│   ├── namespace.yaml
│   ├── frontend/
│   ├── backend/
│   ├── worker/
│   ├── mongodb/
│   ├── redis/
│   ├── ingress/
│   ├── configmaps/
│   └── secrets/
├── argocd/
│   └── application.yaml
└── README.md
```

## Final Architecture

```text
GitHub Infra Repository
        |
        v
     Argo CD
        |
        v
Kubernetes Cluster
        |
        v
Frontend / Backend / Worker / MongoDB / Redis
```

## Prerequisites

- A running Kubernetes cluster: Minikube, k3s, or standard Kubernetes
- `kubectl` configured for the target cluster
- Existing AI Task Processing Platform Kubernetes manifests
- A GitHub repository named `ai-task-platform-infra`

For Minikube:

```bash
minikube start --cpus=4 --memory=4096
minikube addons enable ingress
kubectl cluster-info
```

For k3s or standard Kubernetes:

```bash
kubectl cluster-info
kubectl get nodes
kubectl get storageclass
```

## 1. Push This Infra Repository To GitHub

Create a separate GitHub repository, then push this folder as its own repository:

```bash
cd ai-task-platform-infra
git init
git branch -M main
git add .
git commit -m "Add Kubernetes GitOps infrastructure"
git remote add origin https://github.com/YOUR_GITHUB_ORG/ai-task-platform-infra.git
git push -u origin main
```

Update `argocd/application.yaml`:

```yaml
repoURL: https://github.com/YOUR_GITHUB_ORG/ai-task-platform-infra.git
targetRevision: main
path: k8s
```

## 2. Install Argo CD

Argo CD runs in its own dedicated namespace.

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Wait for Argo CD to become ready:

```bash
kubectl wait --for=condition=available deployment/argocd-server -n argocd --timeout=300s
kubectl get pods -n argocd
```

Expected result:

```text
argocd-application-controller   Running
argocd-applicationset-controller Running
argocd-dex-server               Running
argocd-redis                    Running
argocd-repo-server              Running
argocd-server                   Running
```

## 3. Create The Application Namespace

The Argo CD application enables `CreateNamespace=true`, but creating the namespace explicitly is useful for clear verification.

```bash
kubectl apply -f k8s/namespace.yaml
kubectl get namespace ai-task-platform
```

## 4. Deploy The Argo CD Application

Apply the Argo CD `Application` manifest after updating the GitHub `repoURL`.

```bash
kubectl apply -f argocd/application.yaml
```

Verify that Argo CD created the application:

```bash
kubectl get application -n argocd
kubectl describe application ai-task-platform -n argocd
```

## 5. Auto-Sync Configuration

Auto-sync is enabled in `argocd/application.yaml`:

```yaml
syncPolicy:
  automated:
    prune: true
    selfHeal: true
```

This means:

- Git changes are deployed automatically.
- Kubernetes resources removed from Git are removed from the cluster.
- Manual cluster drift is restored back to the Git version.

## 6. Access The Argo CD Dashboard

Port-forward the Argo CD API/UI service:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open:

```text
https://localhost:8080
```

The browser may show a local TLS warning. Continue to the site for local development.

Get the initial admin password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}"
```

Decode it:

PowerShell:

```powershell
$password = kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}"
[System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($password))
```

Linux/macOS:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

Login:

```text
Username: admin
Password: decoded password from the command above
```

## 7. GitOps Workflow

1. A developer updates a Kubernetes YAML file in this infra repository.
2. The developer commits and pushes the change to the `main` branch.
3. Argo CD detects that Git has changed.
4. Argo CD compares the desired Git state with the live cluster state.
5. Argo CD automatically syncs the change to Kubernetes.
6. The deployment updates without running manual `kubectl apply`.

Example:

```bash
git checkout main
```

Edit a manifest, such as `k8s/worker/deployment.yaml`, then:

```bash
git add k8s/worker/deployment.yaml
git commit -m "Scale worker deployment"
git push origin main
```

Watch Argo CD sync:

```bash
kubectl get application ai-task-platform -n argocd -w
```

Verify Kubernetes changed:

```bash
kubectl get deployment worker -n ai-task-platform
kubectl get pods -n ai-task-platform -l component=worker
```

## 8. Verification Commands

Check Argo CD pods:

```bash
kubectl get pods -n argocd
kubectl get deployments -n argocd
```

Check the Argo CD application:

```bash
kubectl get application ai-task-platform -n argocd
kubectl describe application ai-task-platform -n argocd
```

Check application resources:

```bash
kubectl get all -n ai-task-platform
kubectl get ingress -n ai-task-platform
kubectl get configmap -n ai-task-platform
kubectl get secret -n ai-task-platform
kubectl get pvc -n ai-task-platform
```

Check rollout status:

```bash
kubectl rollout status deployment/frontend -n ai-task-platform
kubectl rollout status deployment/backend -n ai-task-platform
kubectl rollout status deployment/worker -n ai-task-platform
kubectl rollout status deployment/mongodb -n ai-task-platform
kubectl rollout status deployment/redis -n ai-task-platform
```

Check health:

```bash
kubectl get pods -n ai-task-platform
kubectl describe pod -n ai-task-platform <pod-name>
kubectl get events -n ai-task-platform --sort-by='.lastTimestamp'
```

## 9. Test Auto-Sync

Use a small, reversible manifest change.

Example: change the worker replica count in `k8s/worker/deployment.yaml`.

```yaml
spec:
  replicas: 4
```

Commit and push:

```bash
git add k8s/worker/deployment.yaml
git commit -m "Test Argo CD auto sync"
git push origin main
```

Watch the sync:

```bash
kubectl get application ai-task-platform -n argocd -w
kubectl get pods -n ai-task-platform -l component=worker -w
```

Confirm the deployment changed:

```bash
kubectl get deployment worker -n ai-task-platform
```

## 10. Screenshot Instructions

For assignment submission, capture the Argo CD dashboard after the application syncs successfully.

The screenshot should show:

- The `ai-task-platform` Argo CD application.
- Sync status: `Synced`.
- Health status: `Healthy`.
- Resource tree showing deployed services and workloads.
- Kubernetes resources such as frontend, backend, worker, MongoDB, Redis, and ingress.

Suggested steps:

1. Run `kubectl port-forward svc/argocd-server -n argocd 8080:443`.
2. Open `https://localhost:8080`.
3. Login as `admin`.
4. Open the `ai-task-platform` application.
5. Wait until the status is `Synced` and `Healthy`.
6. Capture a screenshot of the application resource tree.

## 11. Debugging Commands

Argo CD application diagnostics:

```bash
kubectl describe application ai-task-platform -n argocd
kubectl get events -n argocd --sort-by='.lastTimestamp'
```

Argo CD controller logs:

```bash
kubectl logs -n argocd deployment/argocd-application-controller
kubectl logs -n argocd deployment/argocd-repo-server
kubectl logs -n argocd deployment/argocd-server
```

Repository or sync issues:

```bash
kubectl describe application ai-task-platform -n argocd
kubectl get pods -n argocd
kubectl logs -n argocd deployment/argocd-repo-server
```

Application workload issues:

```bash
kubectl get pods -n ai-task-platform
kubectl logs -n ai-task-platform -l component=backend
kubectl logs -n ai-task-platform -l component=frontend
kubectl logs -n ai-task-platform -l component=worker
kubectl describe pod -n ai-task-platform <pod-name>
```

## 12. Troubleshooting

Application stays `OutOfSync`:

- Confirm the repo URL is correct in `argocd/application.yaml`.
- Confirm the branch is `main`.
- Confirm `path: k8s` exists in the GitHub repository.
- Check `kubectl describe application ai-task-platform -n argocd`.

Application is `Degraded`:

- Check pod readiness with `kubectl get pods -n ai-task-platform`.
- Check deployment rollout status.
- Inspect failing pods with `kubectl describe pod`.
- Review logs for the affected component.

Private repository access fails:

- Add repository credentials in Argo CD.
- Prefer deploy keys or a GitHub fine-grained token with read-only repository access.
- Avoid committing tokens or passwords to Git.

Resources do not appear:

- Confirm Argo CD can read the repository.
- Confirm the manifests contain the correct namespace.
- Confirm Argo CD has synced the latest commit.
- Confirm the app destination namespace is `ai-task-platform`.

## 13. Security Recommendations

- Do not commit plaintext production secrets.
- Use Sealed Secrets, External Secrets Operator, SOPS, or a cloud secret manager for production.
- Restrict Argo CD admin access.
- Change the initial admin password after first login.
- Use read-only deploy credentials for GitHub when possible.
- Review `prune: true` carefully before deleting manifests from Git.
- Keep Argo CD updated using official manifests.
- Use RBAC and separate Argo CD projects for larger environments.

Change the Argo CD admin password after login:

```bash
argocd account update-password
```

Delete the initial password secret after the password has been changed:

```bash
kubectl delete secret argocd-initial-admin-secret -n argocd
```

## 14. Common kubectl Commands

```bash
kubectl get namespaces
kubectl get all -n argocd
kubectl get all -n ai-task-platform
kubectl get application -n argocd
kubectl describe application ai-task-platform -n argocd
kubectl get events -n ai-task-platform --sort-by='.lastTimestamp'
kubectl get ingress -n ai-task-platform
kubectl get svc -n ai-task-platform
kubectl get pods -n ai-task-platform -o wide
```

## 15. Cleanup

Delete only the Argo CD application:

```bash
kubectl delete application ai-task-platform -n argocd
```

Delete the platform resources:

```bash
kubectl delete namespace ai-task-platform
```

Delete Argo CD:

```bash
kubectl delete namespace argocd
```

For Minikube cleanup:

```bash
minikube stop
minikube delete
```

## Completion Checklist

- Argo CD installed in the `argocd` namespace.
- Separate `ai-task-platform-infra` repository pushed to GitHub.
- Argo CD `Application` points to the infra repository.
- Auto-sync, prune, and self-heal are enabled.
- Application resources are `Synced` and `Healthy`.
- Dashboard screenshot captured for submission.
