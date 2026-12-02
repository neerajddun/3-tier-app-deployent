# Three-Tier App on Kubernetes with Argo CD

Deploys a three-tier application on a local k3d cluster and keeps it in sync with this GitHub repository using Argo CD (GitOps) tools .

## Architecture

- **Frontend:** nginx Deployment, configured through a ConfigMap and exposed through an Ingress
- **Backend:** Deployment that reads its credentials from a Kubernetes Secret
- **Database:** StatefulSet with persistent storage (PVC) and a headless Service

## Repository layout

    tier-app/
      argocd/
      - application.yaml
      namespace.yaml
      frontend-deployment.yaml
      frontend-service.yaml
      backend-deployment.yaml
      backend-service.yaml
      db-statefulset.yaml
      ingress.yaml

## Deployment

1. Install Argo CD in the `argocd` namespace.
2. Create the secret manually (it is not stored in Git):
   `kubectl create secret generic backend-secret -n tier-app --from-literal=...`
3. Apply the Argo CD Application manifest. Argo CD then syncs everything in `tier-app/` automatically, with prune and self-heal enabled.

## Access

`kubectl port-forward -n tier-app svc/frontend 8080:80`, then open http://localhost:8080
