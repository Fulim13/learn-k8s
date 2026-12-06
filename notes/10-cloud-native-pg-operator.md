# Install Operator

```sh
kubectl apply --server-side -f https://github.com/cloudnative-pg/cloudnative-pg/releases/download/v1.29.1/cnpg-1.29.1.yaml

kubectl get crds | grep cnpg
# clusters.postgresql.cnpg.io
# backups.postgresql.cnpg.io
# scheduledbackups.postgresql.cnpg.io

kubectl get clusters -A
# No resources found
```

# Deploy postgres cluster

```sh
# Delete postgres deployment and service and secrets
kubectl -n app delete deployment postgres
kubectl -n app delete service postgres
kubectl -n app delete secret db-secret

# Apply Postgres Cluster
kubectl apply -f k8s/base/postgres-cluster.yaml
kubectl get cluster postgres -n app
kubectl -n app get pods,pvc,secret,svc -l cnpg.io/cluster=postgres
```

# Test

```sh
curl -H "Host: sample-app.local" http://localhost:30080/healthz
curl -H "Host: sample-app.local" http://localhost:30080/counter
kubectl delete pod postgres-1 -n app
curl -H "Host: sample-app.local" http://localhost:30080/counter
```
