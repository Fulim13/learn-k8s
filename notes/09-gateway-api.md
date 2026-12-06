# Install Controller

```sh
kubectl kustomize "https://github.com/nginx/nginx-gateway-fabric/config/crd/gateway-api/standard?ref=v2.6.3" | kubectl apply -f -
kubectl apply --server-side -f https://raw.githubusercontent.com/nginx/nginx-gateway-fabric/v2.6.3/deploy/crds.yaml
kubectl apply -f https://raw.githubusercontent.com/nginx/nginx-gateway-fabric/v2.6.3/deploy/nodeport/deploy.yaml
```

# Wait Nginx Done

```sh
kubectl wait --namespace nginx-gateway --for=condition=Available deployment/nginx-gateway --timeout=120s
```

# Patch

```sh
# localhost:30080
#   -> kind control-plane :30080   (extraPortMappings)
#   -> NodePort service :30080     (nodePorts)
#   -> NGINX pod :80               (runs on control-plane)
#   -> your app                    (HTTPRoute)
kubectl patch nginxproxy nginx-gateway-proxy-config -n nginx-gateway --type=merge \
    -p '{"spec":{"kubernetes":{"deployment":{"pod":{"nodeSelector":{"node-role.kubernetes.io/control-plane":""},"tolerations":[{"key":"node-role.kubernetes.io/control-plane","operator":"Exists","effect":"NoSchedule"}]}},"service":{"nodePorts":[{"port":30080,"listenerPort":80}]}}}}'
```

# Apply Command

```sh
kubectl apply -f k8s/base/gateway.yaml
kubectl apply -f k8s/base/httproute.yaml
```

# Test

```sh
curl -H "Host: sample-app.local" http://localhost:30080/healthz
```
