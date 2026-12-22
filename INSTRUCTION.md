# ConfigMap and Secret for the ToDo app

## Apply the changes
Run the commands from the root of the repository:
```bash
kubectl apply -f .infrastructure/namespace.yml
kubectl apply -f .infrastructure/configMap.yml
kubectl apply -f .infrastructure/secret.yml
kubectl apply -f .infrastructure/deployment.yml
```

Note: the image `arturchiknt/todoapp:4.0.0` is built from the updated `settings.py`, which reads `SECRET_KEY` from the environment instead of a hardcoded value. The Deployment sets `SECRET_KEY` from the Secret `todoapp-secret` and `PYTHONUNBUFFERED` from the ConfigMap `todoapp-config`.

## How to validate the changes
1. Check that the pod is running (it needs about a minute to become ready):
   ```bash
   kubectl get pods -n mateapp
   ```
2. Check that the ConfigMap and Secret exist:
   ```bash
   kubectl get configmap todoapp-config -n mateapp -o yaml
   kubectl get secret todoapp-secret -n mateapp
   ```
3. Check that the environment variables are set inside the pod:
   ```bash
   kubectl exec -n mateapp deployment/todoapp -- printenv PYTHONUNBUFFERED SECRET_KEY
   ```
   Expected output:
   ```text
   1
   django-secret-key-for-k8s-task-7
   ```
4. Decode the secret value (optional):
   ```bash
   kubectl get secret todoapp-secret -n mateapp -o jsonpath='{.data.SECRET_KEY}' | base64 -d
   ```
