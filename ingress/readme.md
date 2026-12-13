# Kubernetes Ingress: Deploy and Route Traffic

This guide deploys the demo workloads and configures the NGINX Ingress Controller to route HTTP traffic to them by URL path.

## What this setup does

The `notes-nginx-ingress` resource is in the `nginx` namespace and uses the `nginx` IngressClass. It defines these routes:

| Request path | Kubernetes Service | Service port | Workload |
| --- | --- | ---: | --- |
| `/` and other paths not matched by a more specific rule | `notes-app-service` | `8000` | Django Notes app |
| `/nginx` and paths below it | `nginx-service` | `80` | NGINX web server |

Traffic flows from the browser to the Ingress Controller, then to the selected Service, and finally to one of that Service's ready pods. The Ingress Controller is a separate component from the NGINX web-server pods used as one of the backends.

## Prerequisites

- A running Kubernetes cluster and a working `kubectl` context.
- An NGINX Ingress Controller installed in the cluster.
- The `nginx` IngressClass handled by that controller.
- The Django Notes container image available to the cluster.

Check the cluster and Ingress Controller:

```bash
kubectl cluster-info
kubectl get ingressclass
kubectl get pods,services -n ingress-nginx
```

The controller used in this walkthrough is expected to provide the Service `ingress-nginx-controller` in namespace `ingress-nginx`, and the IngressClass should be named `nginx`.

### Install the controller if it is not already installed

Do not install a second controller if the cluster already has one. If it does not, and Helm is available, install the community `ingress-nginx` controller:

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace
```

Wait for the controller to become ready, then inspect its resources and IngressClass:

```bash
kubectl rollout status deployment/ingress-nginx-controller -n ingress-nginx
kubectl get pods,services -n ingress-nginx
kubectl get ingressclass
```

If your cluster's controller uses a different IngressClass name, update `spec.ingressClassName` in `ingress.yml` to match it.

## Repository layout

Run the following commands from this `ingress` directory:

```text
ingress/
|-- ingress.yml
|-- nginx/
|   |-- namespace.yml
|   |-- deployment.yml
|   |-- service.yml
|   `-- service-clusterIP.yml
`-- django-notes-app/
    |-- deployment.yml
    `-- service.yml
```

The namespace manifest for the demo workloads is `nginx/namespace.yml`. Both workloads, their Services, and the Ingress are in the `nginx` namespace. Kubernetes Ingress backends must be Services in the same namespace as the Ingress.

## 1. Deploy the backend workloads

Create the `nginx` namespace, then deploy the NGINX and Django workloads and their Services:

```bash
kubectl apply -f nginx/namespace.yml
kubectl apply -f nginx/deployment.yml
kubectl apply -f nginx/service.yml
kubectl apply -f django-notes-app/deployment.yml
kubectl apply -f django-notes-app/service.yml
```

Wait for both Deployments and inspect the Services:

```bash
kubectl rollout status deployment/nginx-deployment -n nginx
kubectl rollout status deployment/notes-app-deployment -n nginx
kubectl get pods -n nginx -o wide --show-labels
kubectl get services -n nginx
kubectl get endpoints -n nginx
```

The Services need ready pod endpoints before the Ingress Controller can send traffic to them. The NGINX Service selects pods labelled `app=nginx`; the Notes Service selects pods labelled `app=notes-app`.

> `nginx-service` is configured as a `NodePort` in this demo. The Ingress Controller reaches it through its Service port `80`; a NodePort is not required for Ingress backends and can be changed to `ClusterIP` if direct NodePort access is not needed.

## 2. Deploy the Ingress rules

The checked-in `ingress.yml` declares `ingressClassName: nginx`, has no host restriction, uses prefix matching, and includes the `rewrite-target: /` annotation. Apply it:

```bash
kubectl apply -f ingress.yml
```

Check that Kubernetes accepted the resource and that the controller reports it:

```bash
kubectl get ingress -n nginx
kubectl describe ingress notes-nginx-ingress -n nginx
```

The relevant manifest configuration is:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: notes-nginx-ingress
  namespace: nginx
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - http:
      paths:
      - path: /nginx
        pathType: Prefix
        backend:
          service:
            name: nginx-service
            port:
              number: 80
      - path: /
        pathType: Prefix
        backend:
          service:
            name: notes-app-service
            port:
              number: 8000
```

The `/nginx` rule is more specific than `/`, so requests beginning with `/nginx` go to `nginx-service`; other paths go to the Notes app. The Ingress-level rewrite annotation sends the matched request URI to `/` at the selected backend, which lets the default NGINX welcome page load at `/nginx`.

## 3. Forward traffic to the Ingress Controller

For a local cluster, forward a local port to the controller Service. Run this in a terminal and leave it running:

```bash
kubectl port-forward -n ingress-nginx service/ingress-nginx-controller 8080:80
```

Then open:

- <http://localhost:8080/> for the Django Notes app.
- <http://localhost:8080/nginx> for the NGINX backend route.

In a hosted lab environment, use the lab's URL or port-forwarding page for port `8080`. The `--address 0.0.0.0` option binds the forward on all interfaces; use it only if the lab requires access from outside the machine running `kubectl`:

```bash
kubectl port-forward service/ingress-nginx-controller 8080:80 \
  --address 0.0.0.0 \
  -n ingress-nginx
```

Stop port forwarding with `Ctrl+C`.

## How the rewrite works

The annotation is set on `notes-nginx-ingress`:

```yaml
metadata:
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
```

For the `/nginx` route, the Ingress Controller forwards the request to `nginx-service` with the URI rewritten to `/`, where the default NGINX image serves its welcome page. The same annotation applies to every path in this Ingress resource, including the Notes app route. The root request `/` still goes to `/`; however, requests to other application paths are also rewritten to `/`. If the Notes app needs paths such as `/static/...` or other routes, verify those work with this rewrite behavior or configure path-preserving rewrite rules.

Confirm the live Ingress includes the annotation:

```bash
kubectl describe ingress notes-nginx-ingress -n nginx
```

## Troubleshooting

### Ingress returns `503 Service Temporarily Unavailable`

The controller received the request, but cannot find a usable backend endpoint. Check pods, Service selectors, and endpoints:

```bash
kubectl get pods -n nginx -o wide --show-labels
kubectl get service nginx-service notes-app-service -n nginx -o yaml
kubectl get endpoints nginx-service notes-app-service -n nginx
kubectl describe ingress notes-nginx-ingress -n nginx
```

For each backend, confirm that:

- The Service exists in namespace `nginx`.
- Its selector matches the workload pod labels.
- Its endpoints list one or more pod IPs.
- The target port matches the port the application container listens on.
- The pods are ready and not restarting.

Inspect pod events and logs if a pod is not ready:

```bash
kubectl describe pods -n nginx
kubectl logs deployment/nginx-deployment -n nginx
kubectl logs deployment/notes-app-deployment -n nginx
```

### `/` works, but `/nginx` returns an error

Check that the `nginx-service` has endpoints and that the Ingress rule points to port `80`. A `503` usually indicates a missing or unready backend endpoint. If the route returns `404`, confirm the rewrite annotation is present on the live Ingress and that the Service has ready endpoints.

### Ingress is not listed or not reconciled

Check the IngressClass name and controller resources:

```bash
kubectl get ingressclass
kubectl get ingress -n nginx
kubectl describe ingress notes-nginx-ingress -n nginx
kubectl get pods,services -n ingress-nginx
```

Ensure `spec.ingressClassName` matches the class handled by the installed controller.

## Command history

These are the relevant commands from the original setup, cleaned up and ordered by purpose. Commands that edit files (`vi`) are represented by the manifest files in this directory.

```bash
ls
cd k8s
ls
vi ingress.yml
kubectl apply -f ingress.yml
kubectl get all -n ingress-nginx
kubectl port-forward service/ingress-nginx-controller 8080:80 --address 0.0.0.0 -n ingress-nginx
kubectl get ingress -n ingress-nginx
kubectl get namespaces
kubectl get ingressclass
kubectl get services --all-namespaces | grep -i ingress
vi ingress.yml
kubectl apply -f ingress.yml
kubectl port-forward service/ingress-nginx-controller 8080:80 --address 0.0.0.0 -n ingress-nginx
```

`findstr` is a Windows command. On Linux, use `grep`, for example:

```bash
kubectl get services --all-namespaces | grep -i ingress
```

The historical `kubectl get ingress -n ingress-nginx` command checks the controller namespace. This demo's Ingress resource is in namespace `nginx`, so use `kubectl get ingress -n nginx` to see it.

## Cleanup

Delete the Ingress and demo workloads:

```bash
kubectl delete -f ingress.yml
kubectl delete -f django-notes-app/service.yml
kubectl delete -f django-notes-app/deployment.yml
kubectl delete -f nginx/service.yml
kubectl delete -f nginx/deployment.yml
kubectl delete -f nginx/namespace.yml
```

Deleting namespace `nginx` removes all resources in that namespace. The Ingress Controller in namespace `ingress-nginx` is separate and is not removed by this cleanup.