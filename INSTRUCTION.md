# ConfigMap and Secret for the ToDo app

- `PYTHONUNBUFFERED` comes from the ConfigMap `app-config`.
- `SECRET_KEY` comes from the Secret `app-secret`. `settings.py` reads it from the environment instead of a hardcoded value.

## Apply the changes

Apply the ConfigMap and the Secret before the Deployment:

```bash
kubectl apply -f .infrastructure/namespace.yml
kubectl apply -f .infrastructure/configMap.yml
kubectl apply -f .infrastructure/secret.yml
kubectl apply -f .infrastructure/deployment.yml
kubectl rollout status deployment/todoapp -n todoapp
```

## Validate the changes

Check that the resources exist and the pod is `Running` and `1/1`:

```bash
kubectl get configmap,secret,pods -n todoapp
```

Check the variable from the ConfigMap, expected output is `1`:

```bash
kubectl exec deployment/todoapp -n todoapp -- printenv PYTHONUNBUFFERED
```

Check that the application uses the key from the Secret, expected output is `True`:

```bash
kubectl exec deployment/todoapp -n todoapp -- python manage.py shell -c "import os; from django.conf import settings; print(settings.SECRET_KEY == os.environ['SECRET_KEY'])"
```