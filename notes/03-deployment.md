# 01 Deployment

```sh
# Create Deployment
kubectl create deployment sample-app --image=docker.io/altf4llc/fem-kubernetes:v1

# List Deployment
kubectl get deployment
kubectl get pods

# Delete Deployment
kubectl delete deployment sample-app

# Scaling Deployment
kubectl scale deployment sample-app --replicas=3
```
