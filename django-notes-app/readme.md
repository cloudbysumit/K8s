    1  # Deploying Django Notes App on Kubernetes

This mini-project packages a Django Notes application in a Docker image and deploys three replicas to a Kubernetes namespace. A ClusterIP service exposes the application internally on port `8000`.

## Resources

The Kubernetes configuration contains:

| File | Resource | Purpose |
| --- | --- | --- |
| `namespace.yml` | Namespace | Isolates the application resources in `notes-app` |
| `deployment.yml` | Deployment | Runs three replicas of the Django container |
| `service.yml` | Service | Routes traffic to pods on port `8000` |

## Prerequisites

- Docker
- Docker Hub account
- Kubernetes cluster (for example, Minikube or Kind)
- `kubectl`
- Git

Verify the Kubernetes connection:

```bash
kubectl cluster-info
kubectl get nodes
```

## 1. Build and publish the Docker image

Clone the application repository and change to the directory containing the Dockerfile:

```bash
mkdir django-notes-app
cd django-notes-app
git clone https://github.com/cloudbysumit/django-notes-app.git
cd django-notes-app
```

Build and tag the image:

```bash
docker build -t django-notes-app .
docker tag django-notes-app sumitghosh111/django-notes-app:latest
```

Log in to Docker Hub and push the image:

```bash
docker login -u sumitghosh111
docker push sumitghosh111/django-notes-app:latest
```

> Replace `sumitghosh111` with your Docker Hub username in both the image tag and `deployment.yml`.

If the Kubernetes cluster is remote, its nodes must be able to pull the image from Docker Hub. For a private repository, configure an image pull secret.

## 2. Deploy to Kubernetes

Change to the directory containing `namespace.yml`, `deployment.yml`, and `service.yml`, then apply the manifests in dependency order:

```bash
kubectl apply -f namespace.yml
kubectl apply -f deployment.yml
kubectl apply -f service.yml
```

The manifests create:

- Namespace: `notes-app`
- Deployment: `notes-app-deployment`
- Three application pods
- Service: `notes-app-service`

Check the deployment, pods, and service:

```bash
kubectl get all -n notes-app
kubectl get pods -n notes-app
kubectl get deployment -n notes-app
kubectl get service -n notes-app
```

Wait until all pods show `Running` and have `READY` set to `1/1`:

```bash
kubectl rollout status deployment/notes-app-deployment -n notes-app
```

## 3. Access the application

The service is of type `ClusterIP` and is not exposed outside the cluster by default. Create a temporary port forward:

```bash
kubectl port-forward service/notes-app-service -n notes-app --address 0.0.0.0 8000:8000
```

Open <http://localhost:8000> in a browser.

Keep the port-forward process running while you use the application. Press `Ctrl+C` to stop it.

## 4. Update the deployment

After pushing a new image, restart the deployment to pull or start a fresh pod revision:

```bash
docker build -t sumitghosh111/django-notes-app:latest .
docker push sumitghosh111/django-notes-app:latest
kubectl rollout restart deployment/notes-app-deployment -n notes-app
kubectl rollout status deployment/notes-app-deployment -n notes-app
```

If Kubernetes is using a cached public image tag, a rollout restart may reuse the cached `latest` image. For predictable releases, use an immutable image tag such as `v1`, `v2`, or a Git commit hash and update `deployment.yml`.

## Troubleshooting

View pod status and recent events:

```bash
kubectl get pods -n notes-app
kubectl describe pod -n notes-app
kubectl get events -n notes-app --sort-by=.metadata.creationTimestamp
```

View logs from one pod:

```bash
kubectl logs deployment/notes-app-deployment -n notes-app
```

Check the service endpoints:

```bash
kubectl get endpoints notes-app-service -n notes-app
kubectl describe service notes-app-service -n notes-app
```

Common states:

- `ImagePullBackOff`: verify the image name, Docker Hub repository, and registry credentials.
- `CrashLoopBackOff`: inspect application logs with `kubectl logs`.
- `Pending`: inspect resource availability and pod events.
- Port-forward connection failure: confirm that pods are ready and the container listens on port `8000`.

## Cleanup

Remove all resources created for the project:

```bash
kubectl delete -f service.yml
kubectl delete -f deployment.yml
kubectl delete -f namespace.yml
```

Or remove the namespace, which deletes resources contained in it:

```bash
kubectl delete namespace notes-app
```