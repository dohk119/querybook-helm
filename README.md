```bash
helm upgrade --install querybook . \
  -n trino \
  -f values.yaml \
  --set ingress.hosts[0]="querybook.$(minikube ip).nip.io"
```

##Troubelshoting

## Elasticsearch pod not running
Incompatibility between java (inside elasticsearch container) and Linux Kernel Resource Control Sistem (cgroups v2).

```bash
Cannot invoke "jdk.internal.platform.CgroupInfo.getMountPoint()" because "anyController" is null
```

Solution: Change elasticsearch image version to: 8.19.8 (check most recent versions and check integration in chart for this upgrade)

## Celery worker not running 

## 1. Parameter Conflict (`--uid`)
**Status:** Resolved
**Impact:** Prevented the Celery Worker from starting.

* **Origin:** The Querybook Docker image uses an internal wrapper script called `runservice`. This script was designed to automatically append the `--uid` parameter to the Celery command to ensure the process didn't run with root privileges.
* **The Flaw:** Due to the interaction between the Helm Chart's default arguments and the image's internal logic, the `--uid` flag was being injected twice into the execution string.
* **The Effect:** Modern versions of Celery (built on the `click` Python library) are strict regarding CLI arguments. Encountering a duplicated parameter causes an immediate exception, crashing the process right after the initialization banner.
* **The Solution:** Bypassed the `runservice` script by explicitly defining the `command` and `args` in the Kubernetes Deployment. This allowed direct execution of `celery`, ensuring no parameters were duplicated.

## 2. Elasticsearch 8 Security Defaults
**Status:** Resolved
**Impact:** Caused the Worker to "hang" or stay silent during initialization.

* **Origin:** The deployment was upgraded to Elasticsearch 8.x, which enables SSL/TLS (HTTPS) and Role-Based Access Control (RBAC) by default.
* **The Flaw:** Querybook was configured to connect via plain HTTP (e.g., `http://elasticsearch:9200`). Elasticsearch 8, expecting an encrypted handshake, rejected these requests by closing the connection immediately.
* **The Effect:** The `curl` command returned an `Empty reply from server`. Internally, the Celery Worker remained stuck in a connection-retry loop, preventing it from reaching the "Ready" state and listing it as healthy in the cluster.
* **The Solution:** Disabled `xpack.security` within

Solution: edit worker-deplyment.yaml

```yaml
command: ["/bin/sh", "-c"]
    args:
        - |
        celery -A tasks.all_tasks worker \
        --loglevel=INFO \
        -E \
        --without-heartbeat \
        --without-gossip \
        --without-mingle \
        --concurrency=4
```

## 3. Querybook web ingress not workgin

Acces throw ingress not working. Pod is running ok and can be accessed by port forwarding.

Final solution: update *values.yaml*

```yaml
ingress:
  enabled: true
  ingressClassName: ~
  annotations: {}
  path: /
  pathType: Prefix
  ...
```