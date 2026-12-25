# ToDo App ConfigMap and Secret

## Prerequisites
- Kubernetes cluster (Kind, minikube, Docker Desktop, etc.)
- `kubectl` configured
- Namespace `mateapp` exists

## Apply Manifests

Apply the ConfigMap, Secret, and updated Deployment:

```bash
kubectl apply -f .infrastructure/configmap.yml
kubectl apply -f .infrastructure/secret.yml
kubectl apply -f .infrastructure/deployment.yml
```

## Verify ConfigMap and Secret

Check that ConfigMap and Secret are created:

```bash
kubectl get configmap -n mateapp todoapp-config -o yaml
kubectl get secret -n mateapp todoapp-secret -o yaml
```

## Validate Environment Variables in the Pod

Check that the Deployment pods have `PYTHONUNBUFFERED` and `SECRET_KEY` set from ConfigMap/Secret:

```bash
kubectl get pods -n mateapp -l app=todolist
kubectl describe pod -n mateapp <pod-name> | grep -A2 -E "PYTHONUNBUFFERED|SECRET_KEY"
```

Alternatively, inspect the environment inside the container:

```bash
kubectl exec -n mateapp <pod-name> -- env | grep -E "PYTHONUNBUFFERED|SECRET_KEY"
```

## Verify Application Uses the Secret

Port-forward the Deployment and check that the app starts without a hardcoded secret error:

```bash
kubectl port-forward -n mateapp deployment/todoapp 8080:8000
```

Open [http://localhost:8080](http://localhost:8080).
