# Delete cluster and recreate cluster

```sh
kind delete clusters kind
kind create cluster --config kind/kind-cluster.yaml
```

# namespace, configmap, secret

ConfigMap: plain key value pair
Secret: key-value pair to store sensitive information
Namespace: Group different resource (folder)

```sh
# Create Namespace
kubectl create namespace app

# List Namespace
kubectl get namespace

# Create Secrets
kubectl create secret generic db-secret -n app --from-literal=username=postgres-app --from-literal=password=demo-not-a-real-password

# Get Secret
kubectl -n app describe secret db-secret
```

# Apply command

```sh
kubectl apply -f k8s/base/configmap.yaml
kubectl apply -f k8s/base/postgres.yaml
kubectl apply -f k8s/base/deployment.yaml
kubectl apply -f k8s/base/service.yaml
```

# Test

```sh
kubectl port-forward -n app service/sample-app 8080:8080 &
curl localhost:8080/counter
```

# probes, requests, limits

Readiness: Should this Pod receive traffic right now?
Liveness: Is this Pod stuck and needing a restart?
Startup: Has the app finished starting up yet?
Requests are used to decide where to place the Pod; limits are used to stop it from using too much.

```sh
kubectl -n app exec deploy/sample-app -- sh -c 'kill -USR1 1'
kubectl -n app get pods -w
```
