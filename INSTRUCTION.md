# ToDo App ConfigMap and Secret

## Prerequisites
- Kubernetes cluster (Kind, minikube, Docker Desktop, etc.)
- `kubectl` configured
- Namespace `mateapp` exists

## Apply Manifests

```bash
kubectl apply -f .infrastructure/configMap.yml
kubectl apply -f .infrastructure/secret.yml
kubectl apply -f .infrastructure/deployment.yml
```

## Verify ConfigMap and Secret

```bash
kubectl get configmap -n mateapp todoapp-config -o yaml
kubectl get secret -n mateapp todoapp-secret -o yaml
```

## Validate Environment Variables in the Pod

```bash
kubectl get pods -n mateapp -l app=todolist
kubectl describe pod -n mateapp <pod-name> | grep -A2 -E "PYTHONUNBUFFERED|SECRET_KEY"
```

Or inside the container:

```bash
kubectl exec -n mateapp <pod-name> -- env | grep -E "PYTHONUNBUFFERED|SECRET_KEY"
```

## Verify Application Uses the Secret

```bash
kubectl port-forward -n mateapp deployment/todoapp 8080:8000
```

Open [http://localhost:8080](http://localhost:8080).
