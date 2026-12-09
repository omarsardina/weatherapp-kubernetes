# WeatherApp on Kubernetes

A hands-on Kubernetes project that deploys a Go-based authentication API and a MySQL database, then exposes the API through a TLS-enabled Traefik Ingress.

> **Project scope:** This repository contains Kubernetes manifests and configuration. The API container is published as `afakharany/weatherapp-auth:lab`; the application source code is not included here.

## Architecture

```mermaid
flowchart TB
    C[Client]
    DNS[auth.weatherapp.local]
    T[Traefik Ingress Controller<br/>websecure]
    I[Ingress<br/>weatherapp-auth]
    S[ClusterIP Service<br/>weatherapp-auth:8080]
    A[Auth API Pod<br/>Deployment]
    MS[Headless Service<br/>mysql:3306]
    DB[MySQL 8.4<br/>StatefulSet]
    PVC[PersistentVolumeClaim<br/>5 GiB]
    TLS[TLS Secret<br/>weatherapp-auth-tls]
    SEC[Application Secret<br/>mysql-secret]

    C --> DNS --> T --> I --> S --> A
    I -. terminates TLS with .-> TLS
    A --> MS --> DB --> PVC
    SEC -. supplies credentials .-> A
    SEC -. supplies credentials .-> DB
```

### Request and data flow

1. A client requests `https://auth.weatherapp.local`.
2. Traefik handles the `websecure` entrypoint. The Ingress uses `weatherapp-auth-tls` for TLS and routes `/` to `weatherapp-auth:8080`.
3. The Service forwards traffic to the Auth API Pod.
4. The API connects to MySQL through the `mysql` headless Service on port `3306`.
5. MySQL stores its data in a 5 GiB PVC created by its StatefulSet.

All application resources are configured in the `weatherapp` namespace.

## Components

| File | Resources | Purpose |
|---|---|---|
| `auth/auth.yaml` | Deployment and ClusterIP Service | Runs the Auth API and exposes port 8080 inside the cluster |
| `auth/ingress.yaml` | Ingress | Routes `auth.weatherapp.local` through Traefik and references the TLS Secret |
| `mysql/mysql.yaml` | Headless Service and StatefulSet | Runs MySQL 8.4 with persistent storage and health probes |
| `ui-patch.yaml` | Deployment patch fragment | Adds `SECRET_KEY` from `mysql-secret`; requires a matching base UI Deployment to apply |
| `.gitignore` | Git ignore rules | Excludes local TLS materials and common secret files |

## Requirements

- A Kubernetes cluster and a working `kubectl` context
- Docker/container image access for `afakharany/weatherapp-auth:lab`
- Traefik installed with the `websecure` entrypoint
- A default StorageClass named `standard` that supports `ReadWriteOnce` PVCs
- The `weatherapp` namespace
- A Kubernetes Secret named `mysql-secret` in `weatherapp`, with keys `root-password`, `auth-password`, and `secret-key`
- A Kubernetes TLS Secret named `weatherapp-auth-tls` in `weatherapp`, containing `tls.crt` and `tls.key`

Secret values and TLS private keys are not included in this repository. Create the required Secrets through your local secret-management workflow before applying the workloads. Never commit secret values or private keys.

## Deploy

First select the intended cluster and verify it is reachable:

```powershell
kubectl config current-context
kubectl get nodes
```

Create the namespace if it does not exist:

```powershell
kubectl create namespace weatherapp --dry-run=client -o yaml | kubectl apply -f -
```

Create the `mysql-secret` and `weatherapp-auth-tls` Secrets in that namespace using your local secret-management process. Then apply the manifests from the repository root:

```powershell
kubectl apply -f .\mysql\mysql.yaml
kubectl apply -f .\auth\auth.yaml
kubectl apply -f .\auth\ingress.yaml
```

Check rollout and resources:

```powershell
kubectl get pods,services,ingress,pvc -n weatherapp
kubectl rollout status statefulset/mysql -n weatherapp
kubectl rollout status deployment/weatherapp-auth -n weatherapp
```

The UI patch is not a standalone resource. Apply it only when the matching UI Deployment exists in the cluster and you have confirmed the intended patch target.

## Local access

The hostname must resolve to the address where the cluster's Ingress controller is reachable. For a local kind setup that exposes Traefik on `127.0.0.1:443`, test the root endpoint with:

```powershell
curl.exe -k --resolve auth.weatherapp.local:443:127.0.0.1 https://auth.weatherapp.local/
```

`-k` skips certificate trust verification for a self-signed development certificate. It is suitable for this local smoke test only; use a certificate issued by a trusted CA for a public or production endpoint.

A successful response observed during development was:

```json
{"success":"The auth is running"}
```

## TLS rotation

The Ingress expects a TLS Secret named `weatherapp-auth-tls` in namespace `weatherapp`. To replace it from local certificate files, run from the repository root:

```powershell
kubectl create secret tls weatherapp-auth-tls `
  --cert=.\tls\tls.crt `
  --key=.\tls\tls.key `
  --namespace=weatherapp `
  --dry-run=client -o yaml | kubectl apply -f -
```

The `tls/` directory is ignored by Git. Keep the private key local, do not paste it into chat, and do not commit it. If a key was exposed, generate a new key and certificate and update the Secret. For a publicly trusted or production certificate, arrange reissue and revocation with the certificate authority.

## Troubleshooting

| Symptom | Checks |
|---|---|
| `kubectl` cannot connect | Check `kubectl config current-context`, verify the cluster is running, and run `kubectl get nodes`. |
| Pods report missing Secret keys | Confirm `mysql-secret` exists in `weatherapp` and contains the keys referenced by the manifests. |
| MySQL PVC remains Pending | Check that the cluster has a default StorageClass named `standard` and inspect `kubectl describe pvc -n weatherapp`. |
| Ingress has no address or requests fail | Confirm Traefik is running, `websecure` is exposed, DNS/host resolution points to it, and the Ingress references `weatherapp-auth-tls`. |
| TLS warning in a browser | A self-signed certificate is not trusted by default. Use a trusted certificate for production rather than disabling verification. |

Useful inspection commands:

```powershell
kubectl describe ingress weatherapp-auth -n weatherapp
kubectl get secret weatherapp-auth-tls -n weatherapp
kubectl logs deployment/weatherapp-auth -n weatherapp
kubectl logs statefulset/mysql -n weatherapp
```

## Security

- Do not commit `tls/tls.key`, Kubernetes Secret manifests containing real values, passwords, tokens, or private keys.
- `.gitignore` helps prevent future additions; it does not remove files already tracked in Git history.
- Rotate any credential or private key that has been exposed. Removing a file from the latest commit does not erase it from Git history.
- Use least-privilege credentials and a trusted CA for production deployments.

## Possible next steps

- Add a reproducible local cluster setup and Traefik installation guide.
- Document the UI Deployment and how `ui-patch.yaml` is applied.
- Add resource requests/limits and security contexts for all workloads.
- Package the manifests as a Helm chart or Kustomize overlay.
- Add CI validation for Kubernetes YAML and image updates.

## Author

[omarsardina](https://github.com/omarsardina)
