1. NodePort: A Service type that opens a fixed port (30000–32767) on every node, so anyone who can reach a node can reach your app for as long as the Service exists. In kind, that also needs an extraPortMappings entry to reach it from your host.

2. Port-forward: A temporary tunnel from your own machine to a pod or Service through the Kubernetes API. It lasts only while the kubectl port-forward command is running, and only you can use it.

```sh
# Set Env to sample-app (deployment)
kubectl set env deployment/sample-app DB_HOST=postgres DB_PASSWORD=demo-not-a-real-password

# Create Node Port Service (Service Port: 8080, Node Port: 31962)
kubectl expose deployment sample-app --type=NodePort --port=8080 --name=sample-app

# Create port forward from (localPort 8080 to remotePort 8080)
kubectl port-forward service/sample-app 8080:8080 &

# Run the Application
curl localhost:8080/counter     # {"count": 5}
kubectl delete pod -l app=postgres
curl localhost:8080/counter     # {"count": 1}
```
