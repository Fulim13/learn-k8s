# Exposing Pod with Service

- Service is a stable address (Pod IP rotate, unstable)

```sh
# Create Service
kubectl expose deployment postgres --port=5432 --name=postgres

# List Service
kubectl get svc
```

Same as

````yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres          # from --name
  labels:
    app: postgres         # copied from the Deployment's labels
spec:
  type: ClusterIP         # default when --type isn't given
  selector:
    app: postgres         # copied from the Deployment's spec.selector.matchLabels
  ports:
    - port: 5432          # from --port
      targetPort: 5432    # defaults to the same value as --port
      protocol: TCP       # default
      ```
````
