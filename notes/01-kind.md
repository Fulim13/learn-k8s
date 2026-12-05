# 01 Install Kind

```sh
brew install kind
kind
```

https://kind.sigs.k8s.io/docs/user/quick-start/#installing-with-a-package-manager

# 02 Kind Cluster Command

```sh
# List of clusters
kind get clusters

# Create Cluster (Imperative)
kind create cluster --name kind

# Delete Cluster
kind create cluster --name kind
```

# 03 Kind Cluster (Declarative)

```sh
kind create cluster --config kind/kind-cluster.yaml
```

# 04 Get Nodes

```sh
kubectl get nodes
```
