# Solomon App — Kubernetes Deployment

A simple HTML web app deployed on AWS EKS using nginx, Kubernetes ConfigMaps, and a LoadBalancer service.

## Prerequisites

- `kubectl` installed and configured
- Access to an AWS EKS cluster
- Your kubeconfig pointing to the correct cluster

---

## Project Structure

```
├── app/
│   └── index.html                  # HTML application
└── k8s/
    └── app-server-deployment.yaml  # ConfigMap + Deployment + Service
```

---

## Deployment Steps

### 1. Verify your cluster context

Make sure kubectl is pointing to the right cluster before deploying.

```bash
kubectl config current-context
```

### 2. Create the namespace

```bash
kubectl create namespace solomon-ns
```

### 3. Apply the manifests

```bash
kubectl apply -f k8s/app-server-deployment.yaml
```

This creates three resources inside `solomon-ns`:
- **ConfigMap** — holds the HTML file content
- **Deployment** — runs 2 nginx:alpine pods serving the HTML
- **Service** — exposes the app via an AWS Elastic Load Balancer on port 80

### 4. Verify the pods are running

```bash
kubectl get pods -n solomon-ns
```

All pods should show `Running` and `READY 1/1`.

### 5. Get the external LoadBalancer URL

```bash
kubectl get svc -n solomon-ns
```

Wait until the `EXTERNAL-IP` column shows a DNS name, then open it in your browser.

---

## Testing Locally with Port Forwarding

If the external URL is not yet reachable (e.g. security groups not configured), you can test the app locally:

```bash
kubectl port-forward svc/solomon-app-service 8080:80 -n solomon-ns
```

Then open `http://localhost:8080` in your browser.

---

## AWS Security Group Configuration

If the LoadBalancer URL times out, check the following in the AWS Console:

**Load Balancer security group — Inbound rules:**
| Type | Protocol | Port | Source |
|------|----------|------|--------|
| HTTP | TCP | 80 | 0.0.0.0/0 |

**Node group security group — Inbound rules:**
| Type | Protocol | Port range | Source |
|------|----------|------------|--------|
| Custom TCP | TCP | 30000 - 32767 | Load Balancer security group ID |

---

## Updating the App

To change the HTML content:
1. Edit `app/index.html`
2. Copy the updated content into the `ConfigMap` section of `k8s/app-server-deployment.yaml`
3. Re-apply the manifest:

```bash
kubectl apply -f k8s/app-server-deployment.yaml
```

---

## Tear Down

To delete the app and all associated resources:

```bash
kubectl delete namespace solomon-ns
```

This removes everything — pods, deployment, service, and configmap.
Also verify in the AWS Console (**EC2 → Load Balancers**) that the ELB was automatically deleted to avoid unnecessary costs.
