# WordPress with Longhorn Storage

Deploys WordPress + MySQL + phpMyAdmin on Kubernetes using Longhorn for persistent storage
and Envoy Gateway HTTPRoutes for external access.

## Architecture

- **wordpress-mysql**: MySQL 8.0 (pinned by digest), Longhorn PVC (`mysql-pv-claim` 20Gi), ClusterIP headless
- **wordpress**: WordPress (pinned by digest), Longhorn PVC (`wp-pv-claim` 10Gi), NodePort 30808
- **phpmyadmin**: phpMyAdmin latest, NodePort 30881
- **HTTPRoutes**: `wordpress.kozik.net`, `phpmyadmin.kozik.net` → Envoy Gateway port 30458
- **Secret**: `wordpress-mysql-secret` (from `mysql-secret.yaml`)

## Files

| File | Purpose |
|------|---------|
| `mysql-secret.yaml` | DB credentials secret |
| `mysql-deployment.yaml` | MySQL service, PVC, deployment |
| `wordpress-deployment.yaml` | WordPress service, PVC, deployment |
| `phpmyadmin-deployment.yaml` | phpMyAdmin service and deployment |
| `wordpress-httproute.yaml` | HTTPRoutes for wordpress.kozik.net and phpmyadmin.kozik.net |

## Prerequisites

- Longhorn installed (`longhorn` storageClass available)
- Envoy Gateway with `weather-gateway` in `envoy-gateway-system` namespace
- Cloudflare Zero Trust tunnel → `http://192.168.100.208:30458`

## Deploy

```bash
kubectl apply -f mysql-secret.yaml
kubectl apply -f mysql-deployment.yaml
kubectl rollout status deployment/wordpress-mysql
kubectl apply -f wordpress-deployment.yaml
kubectl apply -f phpmyadmin-deployment.yaml
kubectl apply -f wordpress-httproute.yaml
```

## Migrating from a previous cluster (mysqldump method)

```bash
# Dump from old cluster
kubectl --context <old-context> exec deployment/wordpress-mysql -- \
  mysqldump -u root -pchangeme wordpress > /tmp/wordpress-dump.sql

# Import into new cluster
kubectl exec -i deployment/wordpress-mysql -- \
  mysql -u root -pchangeme wordpress < /tmp/wordpress-dump.sql

# Copy uploads directory
OLD_POD=$(kubectl --context <old-context> get pod -l app=wordpress,tier=frontend -o jsonpath='{.items[0].metadata.name}')
NEW_POD=$(kubectl get pod -l app=wordpress,tier=frontend -o jsonpath='{.items[0].metadata.name}')
kubectl --context <old-context> cp default/$OLD_POD:/var/www/html/wp-content/uploads /tmp/wp-uploads
kubectl cp /tmp/wp-uploads $NEW_POD:/var/www/html/wp-content/
```

## Verify

```bash
# NodePort
curl -I http://192.168.100.208:30808/   # WordPress (expect 301)
curl -I http://192.168.100.208:30881/   # phpMyAdmin (expect 200)

# HTTPRoute via Envoy Gateway
curl -I -H "Host: wordpress.kozik.net" http://192.168.100.208:30458/
curl -I -H "Host: phpmyadmin.kozik.net" http://192.168.100.208:30458/
```

## Access

- **WordPress**: https://wordpress.kozik.net (Cloudflare tunnel, password protected)
- **phpMyAdmin**: https://phpmyadmin.kozik.net (Cloudflare tunnel, password protected)
- **Longhorn UI**: http://192.168.100.210:30880

## Cloudflare + Envoy Gateway: HTTPS proxy fix

WordPress sits behind Cloudflare (HTTPS) → Envoy Gateway (HTTP) → WordPress (HTTP).
WordPress sees only HTTP and generates `http://` URLs for assets, causing mixed content
errors that block CSS and JS in the browser.

This is handled via the `WORDPRESS_CONFIG_EXTRA` environment variable in
`wordpress-deployment.yaml`, which the WordPress Docker image automatically injects
into `wp-config.php` at container startup:

```yaml
- name: WORDPRESS_CONFIG_EXTRA
  value: |
    $_SERVER['HTTPS'] = 'on';
```

No post-apply scripts or manual steps needed — the fix is part of the deployment manifest.

**Why not use `HTTP_X_FORWARDED_PROTO`?** Envoy Gateway does not forward that header
to the backend by default, so a conditional check never fires. Forcing `$_SERVER['HTTPS']`
unconditionally is safe because this WordPress is only ever served via Cloudflare HTTPS.

## Images and resources

`wordpress` and `wordpress-mysql` are pinned by image digest. These were the images running as
`wordpress:latest` and `mysql:8.0` on 2026-12-02. Both deployments use `Recreate`, so any change
restarts them, and with an unpinned `:latest` tag a restart could silently upgrade WordPress.
To upgrade, change the digest on purpose (back up the database first).

Memory is sized from measured peaks (2026-12-02):

| Deployment | Peak | Requests | Memory limit |
|------------|------|----------|--------------|
| wordpress-mysql | ~460Mi | 100m CPU, 512Mi | 1Gi |
| wordpress | ~455Mi | 100m CPU, 256Mi | 768Mi |

There's no CPU limit, so short spikes aren't throttled. Without requests, both pods would be the
first evicted if a node ran short of memory. If a pod shows `OOMKilled`, raise its limit.

## Notes

- `wp-pv-claim` is 10Gi (reduced from 20Gi) — actual WordPress data is <100MB; 10Gi fits
  within available Longhorn storage alongside the 20Gi MySQL PVC on 50GB disks
- `mysql-secret.yaml` is committed to the repo as the credentials are also in Zabbix/config.
  If rotating passwords, update secret and restart both `wordpress-mysql` and `wordpress` deployments.
- Cloudflare Zero Trust provides authentication in front of both routes — no WordPress/phpMyAdmin
  login is exposed publicly without Cloudflare authentication first.

## Update Secrets

If you need to change passwords:
```bash
kubectl delete secret wordpress-mysql-secret
kubectl apply -f mysql-secret.yaml   # after editing the file

kubectl rollout restart deployment wordpress-mysql
kubectl rollout restart deployment wordpress
kubectl rollout restart deployment phpmyadmin
```

## Cleanup
```bash
kubectl delete -f wordpress-httproute.yaml
kubectl delete -f phpmyadmin-deployment.yaml
kubectl delete -f wordpress-deployment.yaml
kubectl delete -f mysql-deployment.yaml
kubectl delete -f mysql-secret.yaml
kubectl delete pvc mysql-pv-claim wp-pv-claim
```

## v1.33 → v1.36 Migration (June 2026)

Migrated from old cluster (knode204-207) to new cluster (knode208-211):
- Database: mysqldump from old MySQL pod, imported into new MySQL pod (411 lines, ~220MB data)
- Uploads: kubectl cp of wp-content/uploads (52KB — minimal media)
- HTTPRoutes: created fresh in `wordpress-httproute.yaml` (old cluster used Ingress)
- wp-pv-claim reduced from 20Gi to 10Gi to fit within 50GB Longhorn disks on knode210/211
- Storage nodes: knode210 (dell1) and knode211 (dell2), each with 50GB qcow2 at /data
- Applied HTTPS proxy fix to wp-config.php (see "Cloudflare + Envoy Gateway" section above)
- Old cluster wordpress/wordpress-mysql/phpmyadmin scaled to 0 after migration confirmed
