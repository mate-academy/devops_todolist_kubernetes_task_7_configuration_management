# Instructions

## Apply changes

Apply the Kubernetes configuration files:

```bash
kubectl apply -f .infrastructure/configMap.yml
kubectl apply -f .infrastructure/secret.yml
kubectl apply -f .infrastructure/deployment.yml
```

## Validate changes

Check created resources:

```bash
kubectl get configmap -n todoapp
kubectl get secrets -n todoapp
kubectl get deployment -n todoapp
kubectl get pods -n todoapp
```

Get the Pod name:

```bash
kubectl get pods -n todoapp
```

Check environment variables inside the container (replace `POD_NAME` with the actual Pod name):

```bash
kubectl exec -n todoapp POD_NAME -- printenv PYTHONUNBUFFERED
kubectl exec -n todoapp POD_NAME -- printenv SECRET_KEY
```

## Expected result

- `PYTHONUNBUFFERED` is set to `1`.
- `SECRET_KEY` is loaded from Kubernetes Secret.
- The ToDo application is running successfully.