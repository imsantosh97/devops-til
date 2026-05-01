# 503 Debugging

## Problem
503 Service Unavailable

## Steps
kubectl get pods
kubectl logs <pod>
kubectl get svc
kubectl get endpoints

## Causes
- No healthy pods
- Wrong service config
