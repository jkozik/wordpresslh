# WordPress with Longhorn Storage

## Prerequisites
- Longhorn installed in cluster
- knode206.kozik.net and knode207 have /data mounted for Longhorn storage

## Setup

1. **Create your .env file** (copy from template):
```bash
cp .env.example .env
# Edit .env with your actual passwords
nano .env
```

2. **Create the Kubernetes secret**:
```bash
kubectl create secret generic wordpress-mysql-secret --from-env-file=.env
```

3. **Deploy**:
```bash
kubectl apply -f mysql-deployment.yaml
kubectl apply -f wordpress-deployment.yaml
kubectl apply -f phpmyadmin-deployment.yaml
```

## Access Points

- **WordPress**: http://knode204:30808
- **phpMyAdmin**: http://knode204:30881
  - Username: root
  - Password: (from your .env file - MYSQL_ROOT_PASSWORD)
- **Longhorn UI**: http://knode204:30880

## Verify Longhorn Volumes
```bash
kubectl get pvc
kubectl -n longhorn-system get volumes
```

Check Longhorn UI at http://knode204:30880 to see:
- Two PVCs with 2 replicas each
- Replicas distributed across knode206.kozik.net and knode207
- Volume health and usage stats

## Update Secrets

If you need to change passwords:
```bash
# Edit .env file
nano .env

# Delete and recreate secret
kubectl delete secret wordpress-mysql-secret
kubectl create secret generic wordpress-mysql-secret --from-env-file=.env

# Restart pods to pick up new secrets
kubectl rollout restart deployment wordpress-mysql
kubectl rollout restart deployment wordpress
kubectl rollout restart deployment phpmyadmin
```

## Cleanup
```bash
kubectl delete -f phpmyadmin-deployment.yaml
kubectl delete -f wordpress-deployment.yaml
kubectl delete -f mysql-deployment.yaml
kubectl delete secret wordpress-mysql-secret
kubectl delete pvc mysql-pv-claim wp-pv-claim
```
