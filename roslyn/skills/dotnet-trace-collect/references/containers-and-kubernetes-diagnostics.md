# Containers & Kubernetes Diagnostics

## 1. Diagnosing Inside Docker Containers

When accessing an active container shell:

```bash
docker exec -it <container-id> bash
```

### Diagnostic Socket Permissions:
.NET processes create diagnostic IPC Unix domain sockets in `/tmp/dotnet-diagnostic-{PID}-socket`.
- The diagnostic tool (`dotnet-trace`, `dotnet-dump`) must run as the **same OS user** as the main .NET application process, or as `root`.
- If your container runs as non-root user `appuser`, switch user or run:
  ```bash
  docker exec -u appuser -it <container-id> dotnet-trace ps
  ```

---

## 2. The `dotnet-monitor` Sidecar Pattern

In production Kubernetes clusters, running interactive shells or installing tools inside production containers is often restricted.

Deploy `dotnet-monitor` as a sidecar container in the same Pod, sharing `/tmp`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: billing-service
spec:
  template:
    spec:
      volumes:
        - name: diag-socket
          emptyDir: {}
      containers:
        # 1. Application Container
        - name: app
          image: mycompany/billing:latest
          volumeMounts:
            - name: diag-socket
              mountPath: /tmp
          env:
            - name: DOTNET_DiagnosticPorts
              value: /tmp/dotnet-monitor.sock,connect

        # 2. Sidecar Diagnostic Container
        - name: dotnet-monitor
          image: mcr.microsoft.com/dotnet/monitor:9.0
          volumeMounts:
            - name: diag-socket
              mountPath: /tmp
          args: ["--urls", "http://localhost:52323", "--no-auth"]
          ports:
            - containerPort: 52323
```

### Triggering Dumps via HTTP:
```bash
# Port-forward to local machine:
kubectl port-forward pod/billing-service-xxx 52323:52323

# Trigger and download a live trace:
curl -o trace.nettrace "http://localhost:52323/trace?durationSeconds=30"

# Trigger and download a live dump:
curl -o dump.dmp "http://localhost:52323/dump"
```
