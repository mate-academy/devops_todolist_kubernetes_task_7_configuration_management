# Instructions

## Apply changes

```bash
kubectl apply -f configMap.yml
kubectl apply -f secret.yml
kubectl apply -f deployment.yml
```

## Validate changes

Check resources:

```bash
kubectl get configmap -n todoapp
kubectl get secrets -n todoapp
kubectl get deployment -n todoapp
kubectl get pods -n todoapp
```

Check environment variables inside the container:

```bash
kubectl exec -n todoapp <pod-name> -- printenv PYTHONUNBUFFERED
kubectl exec -n todoapp <pod-name> -- printenv SECRET_KEY
```

Expected result:
- `PYTHONUNBUFFERED` is set to `1`.
- `SECRET_KEY` is loaded from Kubernetes Secret.
- The ToDo application is running successfully.