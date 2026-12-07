# Deployment Instructions

## Prerequisites

- [kind](https://kind.sigs.k8s.io/) installed
- [kubectl](https://kubernetes.io/docs/tasks/tools/) installed
- Docker running

## Deploy to Kubernetes

1. Create the cluster:
```bash
kind create cluster --config cluster.yml
```

2. Apply manifests in order:
```bash
kubectl apply -f .infrastructure/namespace.yml
kubectl apply -f .infrastructure/configMap.yml
kubectl apply -f .infrastructure/secret.yml
kubectl apply -f .infrastructure/deployment.yml
kubectl apply -f .infrastructure/clusterIp.yml
kubectl apply -f .infrastructure/nodeport.yml
```

3. Verify pods are running:
```bash
kubectl get pods -n todoapp
kubectl get configmap -n todoapp
kubectl get secret -n todoapp
```

## Validate ConfigMap

Check that `PYTHONUNBUFFERED` is set in the running pod:
```bash
kubectl exec -it -n todoapp deployment/todoapp -- env | grep PYTHONUNBUFFERED
```

Expected output:
```
PYTHONUNBUFFERED=1
```

## Validate Secret

Check that `SECRET_KEY` is injected into the pod:
```bash
kubectl exec -it -n todoapp deployment/todoapp -- env | grep SECRET_KEY
```

Expected output:
```
SECRET_KEY=@e2(yx)v&tgh3_s=0yja-i!dpebxsz^dg47x)-k&kq_3zf*9e*
```
