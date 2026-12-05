```sh
# Create Postgres Deployment (Failed due to not set password)
kubectl create deployment postgres --image=postgres:16

# Pod Logs
kubectl get pods
kubectl logs postgres

# Set Env
kubectl set env deployment/postgres POSTGRES_PASSWORD=demo-not-a-real-password POSTGRES_DB=appdb
```
