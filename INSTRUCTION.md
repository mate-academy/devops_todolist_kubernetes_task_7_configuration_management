# Deploy and validate configuration management

Run these commands from the repository root. You need Docker, `kubectl`, and a
running Kubernetes cluster selected in your kubeconfig.

## Build the updated application

The existing published image predates the environment-based Django setting.
Build this source so the application actually uses the injected secret:

```sh
docker build -t todoapp:config-management ./src
```

Make the image available to your cluster. Docker Desktop Kubernetes can use the
local Docker image. For kind or minikube, use the corresponding command:

```sh
kind load docker-image todoapp:config-management
# Or, for minikube:
minikube image load todoapp:config-management
```

For a remote cluster, tag and push the image to a registry accessible to its
nodes, then change `image` in `.infrastructure/deployment.yml` to that image tag
before applying the Deployment. Configure image pull credentials if necessary.

## Apply the resources

The checked-in Secret contains a public example value for this exercise. Replace
it with a generated key before deploying outside a local cluster. Do not commit
real secret values. Keep the same key across replicas and application restarts.

```sh
kubectl apply -f .infrastructure/namespace.yml
kubectl apply -f .infrastructure/configMap.yml
kubectl apply -f .infrastructure/secret.yml
```

To replace the example with a generated key without editing the tracked file,
run this before applying the Deployment (requires Python 3):

```sh
python3 - <<'PY' | kubectl apply -f -
import json
import secrets

print(json.dumps({
    "apiVersion": "v1",
    "kind": "Secret",
    "metadata": {"name": "todoapp-secret", "namespace": "todoapp"},
    "type": "Opaque",
    "stringData": {"SECRET_KEY": secrets.token_urlsafe(50)},
}))
PY
```

Do not reapply `secret.yml` after generating a key, as that restores the example.
Apply the Deployment and its ClusterIP service:

```sh
kubectl apply -f .infrastructure/deployment.yml
kubectl apply -f .infrastructure/clusterIp.yml
kubectl -n todoapp rollout status deployment/todoapp --timeout=180s
```

The readiness endpoint intentionally returns HTTP 500 during the first 30 seconds
after application startup, so readiness is delayed. Apply the files above
individually; the other manifests are unrelated examples from earlier exercises.

## Validate the changes

Inspect the ConfigMap and the Deployment's environment references:

```sh
kubectl -n todoapp get configmap todoapp-config -o yaml
kubectl -n todoapp get secret todoapp-secret
kubectl -n todoapp get deployment todoapp -o jsonpath='{.spec.template.spec.containers[0].env}'
kubectl -n todoapp get pods -l app=todoapp
```

Check that Python is unbuffered and Django uses the injected key, without printing
the secret. The command must print `Configuration validated` and exit successfully:

```sh
kubectl -n todoapp exec deployment/todoapp -- python -c 'import os; os.environ.setdefault("DJANGO_SETTINGS_MODULE", "todolist.settings"); from django.conf import settings; assert os.environ["PYTHONUNBUFFERED"] == "1"; assert os.environ["SECRET_KEY"]; assert settings.SECRET_KEY == os.environ["SECRET_KEY"]; print("Configuration validated")'
```

Forward the service in one terminal:

```sh
kubectl -n todoapp port-forward service/todoapp-service 8080:80
```

In another terminal, check both endpoints (each should return HTTP 200):

```sh
curl --fail http://localhost:8080/api/health
curl --fail http://localhost:8080/api/ready
```

After changing the ConfigMap or Secret, apply the changed resource and restart
the Deployment: environment variables are read when containers start.
Rotating the Django secret invalidates existing signed sessions.

```sh
kubectl -n todoapp rollout restart deployment/todoapp
kubectl -n todoapp rollout status deployment/todoapp --timeout=180s
```

## Run application checks locally

Use Python 3.8–3.11 with the pinned Django 4.1 dependencies:

```sh
python3.11 -m venv .venv
. .venv/bin/activate
pip install -r src/requirements.txt
export SECRET_KEY="$(python -c 'import secrets; print(secrets.token_urlsafe(50))')"
cd src
python manage.py check
python manage.py test
```

`SECRET_KEY` is required for all Django commands, including local migrations and
tests. Starting Django without it fails rather than using a hardcoded fallback.
