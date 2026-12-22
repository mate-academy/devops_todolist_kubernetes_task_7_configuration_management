# Instructions

The app reads its configuration from Kubernetes:

| Variable | Source | Resource |
|---|---|---|
| `PYTHONUNBUFFERED` | ConfigMap `todoapp-config` | `.infrastructure/configMap.yml` |
| `SECRET_KEY` | Secret `todoapp-secret` | `.infrastructure/secret.yml` |

`src/todolist/settings.py` reads `SECRET_KEY` from the environment, so the app does not start without it.

## Prerequisites

- A running Kubernetes cluster and `kubectl` configured to use it
- `metrics-server` installed in the cluster (only needed for the HPA)
- The image `sangooooo/todoapp:4.0.0` available to the cluster

To build the image yourself:

```bash
docker build -t sangooooo/todoapp:4.0.0 src
```

For a local kind cluster, load it into the nodes:

```bash
kind load docker-image sangooooo/todoapp:4.0.0
```

## Apply

Run from the root of the repository:

```bash
kubectl apply -f .infrastructure/namespace.yml
kubectl apply -f .infrastructure/configMap.yml
kubectl apply -f .infrastructure/secret.yml
kubectl apply -f .infrastructure/clusterIp.yml
kubectl apply -f .infrastructure/deployment.yml
kubectl apply -f .infrastructure/hpa.yml
kubectl rollout status deployment/todoapp -n todoapp
```

## Validate

1. Check that the ConfigMap and the Secret exist:

   ```bash
   kubectl get configmap todoapp-config -n todoapp -o yaml
   kubectl describe secret todoapp-secret -n todoapp
   ```

2. Check that the Deployment references both of them:

   ```bash
   kubectl describe deployment todoapp -n todoapp
   ```

   The `Environment` section should show `PYTHONUNBUFFERED` set from config map `todoapp-config` and `SECRET_KEY` set from secret `todoapp-secret`.

3. Check the variables inside a pod. Both values should be printed:

   ```bash
   kubectl exec -n todoapp deploy/todoapp -- printenv PYTHONUNBUFFERED SECRET_KEY
   ```

4. Check that Django uses the key from the Secret. This should print `True`:

   ```bash
   kubectl exec -n todoapp deploy/todoapp -- python -c "import os; os.environ['DJANGO_SETTINGS_MODULE'] = 'todolist.settings'; from django.conf import settings; print(settings.SECRET_KEY == os.environ['SECRET_KEY'])"
   ```

5. Open the app:

   ```bash
   kubectl port-forward -n todoapp svc/todoapp-service 8081:80
   ```

   Then go to http://localhost:8081. http://localhost:8081/api/health should return a successful response.

## Update a value

Pods read these variables only when they start. After changing the ConfigMap or the Secret, apply the file and restart the Deployment:

```bash
kubectl rollout restart deployment/todoapp -n todoapp
```
