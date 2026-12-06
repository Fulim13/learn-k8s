```sh
# Install Metric Server
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Patch Metric server to add insecure tls
kubectl patch deployment metrics-server -n kube-system \
  --type=json -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'

# Create HPA (Auto Scale)
kubectl -n app autoscale deployment sample-app --cpu=50% --min=1 --max=5

# List HPA
kubectl -n app get hpa

# Load Test
kubectl run -n app load --rm -it --image=busybox --restart=Never -- \
  sh -c "while true; do wget -q -O- http://sample-app:8080/counter; done"
```
