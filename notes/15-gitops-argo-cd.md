Argo CD works like cruise control, and Git is where you set the speed

Git holds what the cluster should look like. Argo CD keeps changing the cluster until it matches Git, and keeps checking all the time.

You no longer run kubectl apply yourself. You commit to Git, and Argo CD applies the change for you.

Each cluster gets its own Argo CD, which manages only the cluster it runs in.

# Install

```sh
kubectl create namespace argocd
kubectl apply --server-side -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.4.3/manifests/install.yaml
kubectl rollout status deployment/argocd-server -n argocd
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d

kubectl port-forward svc/argocd-server -n argocd 8081:443
```

# Sync Manifest in Git to ArgoCD

```sh
kubectl apply -n argocd -f argocd/sample-app.yaml
```
