# 01 Pod (Imperative)

```sh
# Create Pod
kubectl run sample-app --image=docker.io/altf4llc/fem-kubernetes:v1 --port=8080

# List pod
kubectl get pods

# List pod (Watch)
kubectl get pods -w

# Delete pod (Grace period 30 seconds)
kubectl delete pod sample-app
```
