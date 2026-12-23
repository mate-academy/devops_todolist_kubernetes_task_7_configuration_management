# Todoapp Configuration Management Instructions

The test `SECRET_KEY` in `secret.yml` is fictional and must not be used in production.

Run these commands from the repository root in PowerShell.

## Build and publish

```powershell
$Image = "dmytrotverdun/todoapp:configmap-secret-20261223-0308"
docker build -t $Image .\src
docker login
docker push $Image
```

Use a new unique tag for every build. Do not overwrite an existing tag.

## Apply manifests

```powershell
kubectl apply -f .\.infrastructure\namespace.yml
kubectl apply -f .\configMap.yml
kubectl apply -f .\secret.yml
kubectl apply -f .\.infrastructure\deployment.yml
kubectl apply -f .\.infrastructure\clusterIp.yml
```

## Validate manifests

Client-side dry-run:

```powershell
Get-ChildItem .\configMap.yml, .\secret.yml, .\.infrastructure\namespace.yml, .\.infrastructure\deployment.yml, .\.infrastructure\clusterIp.yml |
  ForEach-Object { kubectl apply --dry-run=client -f $_.FullName }
```

Server-side dry-run (requires a reachable Kubernetes cluster):

```powershell
Get-ChildItem .\configMap.yml, .\secret.yml, .\.infrastructure\namespace.yml, .\.infrastructure\deployment.yml, .\.infrastructure\clusterIp.yml |
  ForEach-Object { kubectl apply --dry-run=server -f $_.FullName }
```

## Deployment and application checks

```powershell
kubectl rollout status deployment/todoapp -n todoapp
kubectl get pods,service,configmap,secret -n todoapp

$Pod = kubectl get pods -n todoapp -l app=todoapp -o jsonpath='{.items[0].metadata.name}'
kubectl exec -n todoapp $Pod -- printenv PYTHONUNBUFFERED
kubectl exec -n todoapp $Pod -- python -c "import os; import todolist.settings as s; print('SECRET_KEY from environment:', s.SECRET_KEY == os.environ['SECRET_KEY'])"

kubectl port-forward -n todoapp service/todoapp-service 8081:80
```

With port-forward running, check the application and health endpoints in a second PowerShell window:

```powershell
Invoke-WebRequest -UseBasicParsing http://localhost:8081/
Invoke-WebRequest -UseBasicParsing http://localhost:8081/api/health
Invoke-WebRequest -UseBasicParsing http://localhost:8081/api/ready
```

The Django check in the Deployment pod confirms that `SECRET_KEY` comes from the environment without printing the key itself.

## Diagnostics

```powershell
kubectl describe deployment todoapp -n todoapp
kubectl get pods -n todoapp -o wide
kubectl logs -n todoapp -l app=todoapp --tail=100
kubectl get events -n todoapp --sort-by=.metadata.creationTimestamp
kubectl rollout history deployment/todoapp -n todoapp
```

## Django tests

Run the test suite in the built container (the image entrypoint is for the server):

```powershell
docker run --rm --entrypoint python `
  -e SECRET_KEY="fictional-docker-test-secret-not-for-production" `
  dmytrotverdun/todoapp:configmap-secret-20261223-0308 manage.py test
```
