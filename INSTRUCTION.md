# INSTRUCTION.md — TodoApp Kubernetes Deployment

## 1. Overview

This document describes how to deploy and validate TodoApp in Kubernetes.

Resources:

| Resource | Name | Namespace |
|---|---|---|
| Namespace | todoapp | — |
| Deployment | todoapp | todoapp |
| ConfigMap | app-config | todoapp |
| Secret | app-secret | todoapp |

Application configuration:
- Image: `ikulyk404/todoapp:3.0.0`
- Container port: `8080`
- CPU request/limit: `150m`
- Memory request/limit: `256Mi`
- Deployment strategy: RollingUpdate

## 2. Apply the configuration

Run all commands from the directory containing the YAML manifests.

### Step 1 — Create the namespace

```bash
kubectl create namespace todoapp
```

If it already exists, continue.

### Step 2 — Apply ConfigMap

```bash
kubectl apply -f configMap.yml
```

### Step 3 — Apply Secret

```bash
kubectl apply -f secret.yml
```

### Step 4 — Apply Deployment

```bash
kubectl apply -f deployment.yml
```

Alternatively, apply all three manifests together:

```bash
kubectl apply -f configMap.yml -f secret.yml -f deployment.yml
```

### Step 5 — Wait for rollout

```bash
kubectl rollout status deployment/todoapp -n todoapp
```

Expected output:

```text
deployment "todoapp" successfully rolled out
```

---

## 3. Validate Kubernetes resources

### 3.1 Check all resources

```bash
kubectl get all -n todoapp
```

Check ConfigMap and Secret separately:

```bash
kubectl get configmaps -n todoapp
kubectl get secrets -n todoapp
```

### 3.2 Check Deployment

```bash
kubectl describe deployment todoapp -n todoapp
```

Verify:
- Deployment strategy is RollingUpdate.
- Image is `ikulyk404/todoapp:3.0.0`.
- Container port is 8080.
- CPU and memory requests/limits are configured.
- Environment variables reference the correct ConfigMap and Secret.
- Liveness and readiness probes are configured.

### 3.3 Check Pods

```bash
kubectl get pods -n todoapp -o wide
```

Expected:
- STATUS: Running
- READY: 1/1

Watch Pod status:

```bash
kubectl get pods -n todoapp -w
```

### 3.4 Check environment variables

**Verify ConfigMap variable:**

```bash
kubectl exec deployment/todoapp -n todoapp -- printenv PYTHONUNBUFFERED
```

Expected output:

```text
1
```

**Verify Secret variable is injected without displaying its value:**

```bash
kubectl exec deployment/todoapp -n todoapp -- sh -c 'test -n "$SECRET_KEY" && echo "SECRET_KEY is configured"'
```

**Verify Django uses the environment-provided Secret:**

```bash
kubectl exec deployment/todoapp -n todoapp -- python manage.py shell -c '
import os
from django.conf import settings

assert settings.SECRET_KEY == os.environ.get("SECRET_KEY"), \
    "Django SECRET_KEY does not match the environment variable"

print("SUCCESS: Django uses the environment-provided SECRET_KEY")
'
```

Expected output:

```text
SUCCESS: Django uses the environment-provided SECRET_KEY
```

This check verifies that:

1. Kubernetes injects `SECRET_KEY` into the container.
2. Django successfully loads its settings.
3. The effective `settings.SECRET_KEY` matches the environment-provided value.

The actual secret is never printed.

### 3.5 Check resource configuration

```bash
kubectl get deployment todoapp -n todoapp -o yaml
```

Verify the container has:

| Resource | Requests | Limits |
|---|---|---|
| CPU | 150m | 150m |
| Memory | 256Mi | 256Mi |

---

## 4. Validate application health

### 4.1 Check application logs

```bash
kubectl logs deployment/todoapp -n todoapp
```

### 4.2 Check health probes

```bash
kubectl describe pods -n todoapp
```

Verify:
- Liveness endpoint: `/api/`
- Readiness endpoint: `/api/`
- Port: `8080`

Check that there are no repeated probe failures.

### 4.3 Forward application port

Start port forwarding:

```bash
kubectl port-forward deployment/todoapp 8080:8080 -n todoapp
```

Keep this terminal open.

## 5. Troubleshooting

### ImagePullBackOff

```bash
kubectl describe pod <POD_NAME> -n todoapp
```

Check image name, tag, registry availability and image pull permissions.

### CrashLoopBackOff

```bash
kubectl logs deployment/todoapp -n todoapp
```

For previous container logs:

```bash
kubectl logs <POD_NAME> -n todoapp --previous
```

### CreateContainerConfigError

Check whether the ConfigMap and Secret exist:

```bash
kubectl get configmap app-config -n todoapp
kubectl get secret app-secret -n todoapp
```

Inspect their keys:

```bash
kubectl describe configmap app-config -n todoapp
kubectl describe secret app-secret -n todoapp
```

### Readiness or liveness probe failures

```bash
kubectl describe pods -n todoapp
kubectl logs deployment/todoapp -n todoapp
```

Verify that:
- The application listens on `0.0.0.0:8080`.
- Both endpoints exist.
- Both endpoints return successful HTTP responses.
- The application has sufficient startup time.

---

## 6. Final validation checklist

- [ ] Namespace `todoapp` exists.
- [ ] ConfigMap `app-config` exists.
- [ ] Secret `app-secret` exists.
- [ ] Deployment `todoapp` is successfully rolled out.
- [ ] Pod is Running and Ready.
- [ ] ConfigMap environment variable is available.
- [ ] Secret environment variable is available.
- [ ] CPU and memory requests/limits are correct.
- [ ] RollingUpdate strategy is configured.
- [ ] Liveness probe works.
- [ ] Readiness probe works.
- [ ] Application responds through port forwarding.

---

## 7. Useful management commands

```bash
# List resources
kubectl get all -n todoapp

# Watch Pods
kubectl get pods -n todoapp -w

# View logs
kubectl logs deployment/todoapp -n todoapp

# Check rollout status
kubectl rollout status deployment/todoapp -n todoapp

# View rollout history
kubectl rollout history deployment/todoapp -n todoapp

# Restart Deployment
kubectl rollout restart deployment/todoapp -n todoapp

# Undo latest rollout
kubectl rollout undo deployment/todoapp -n todoapp

# Delete Deployment
kubectl delete deployment todoapp -n todoapp

# Delete entire application environment
kubectl delete namespace todoapp
```

**Important:** Deleting the namespace also deletes all resources inside it, including the ConfigMap and Secret.