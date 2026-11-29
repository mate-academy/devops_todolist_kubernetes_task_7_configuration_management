
## Deployment
```
kubectl apply -f configMap.yml
kubectl apply -f secret.yml
kubectl apply -f deployment.yml
```

## Validation
```
kubectl get configmap,secret,pods -n todoapp
kubectl exec -n todoapp deploy/todoapp -- printenv PYTHONUNBUFFERED
kubectl exec -n todoapp deploy/todoapp -- sh -c 'test -n "$SECRET_KEY" && echo OK'
```