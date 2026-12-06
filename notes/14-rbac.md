```sh
kubectl create serviceaccount sample-app -n app
kubectl patch serviceaccount sample-app \
  -p '{"automountServiceAccountToken": false}' -n app

kubectl create role sample-app \
  --verb=get,list --resource=configmaps -n app
kubectl create rolebinding sample-app \
  --role=sample-app --serviceaccount=app:sample-app -n app
kubectl set serviceaccount deployment/sample-app sample-app -n app
```

# Test

```sh
kubectl auth can-i get configmaps -n app --as=system:serviceaccount:app:sample-app

kubectl auth can-i get secrets -n app --as=system:serviceaccount:app:sample-app
```
