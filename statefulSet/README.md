# MySQL StatefulSet on Kubernetes

This example runs MySQL in Kubernetes using a StatefulSet, a Service, and a dedicated namespace. It demonstrates stable pod names and per-pod persistent storage.

> **Learning example only:** The three MySQL pods created here are independent database servers. A StatefulSet does not configure MySQL replication, clustering, failover, or shared data. Do not treat these replicas as one highly available MySQL database.

## What is a StatefulSet?

A **StatefulSet** is a Kubernetes workload controller for applications that need stable identities or persistent storage. Unlike a Deployment, which creates interchangeable pods, a StatefulSet gives each pod a predictable ordinal name and can create a separate PersistentVolumeClaim (PVC) for each pod.

For this example, the pod names are:

```text
statefulset-app-0
statefulset-app-1
statefulset-app-2
```

If a pod is replaced, Kubernetes recreates it with the same ordinal name and reattaches its PVC when storage is available. The PVC stores the pod's data independently; the PVCs are not shared between replicas.

## Resources in this directory

| File | Kubernetes resource | Purpose |
| --- | --- | --- |
| `namespace.yml` | Namespace `mysql` | Isolates the database resources |
| `service.yml` | Service `mysql-service` | Selects MySQL pods and exposes TCP port `3306` inside the cluster |
| `statefulSet.yml` | StatefulSet `statefulset-app` | Creates three MySQL 5.7 pods and one 1 GiB PVC per pod |

The StatefulSet's `serviceName` is `mysql-service`. The Service must exist before the StatefulSet is created. The Service in this directory is a regular ClusterIP Service; if stable per-pod DNS names are required, use a headless governing Service (`clusterIP: None`). A headless Service provides pod-specific DNS records but does not configure database replication.

## StatefulSet configuration explained

The manifest configures:

- **Three replicas:** Kubernetes creates pods with ordinals `0`, `1`, and `2`.
- **Ordered identity:** Pod names and ordinal identities are predictable.
- **Pod selector:** `matchLabels: app: mysql` matches the labels on the pod template and is also used by the Service.
- **Container image:** `mysql:5.7`.
- **Container port:** `3306`, the default MySQL port.
- **Environment variables:**
  - `MYSQL_ROOT_PASSWORD` initializes the MySQL root password to `root`.
  - `MYSQL_DATABASE` creates a database named `devops` when the data directory is initialized.
- **Persistent storage:** `volumeClaimTemplates` asks Kubernetes for a separate 1 GiB volume for each pod, mounted into the container under `/var/lib/`.
- **Access mode:** `ReadWriteOnce` requests a volume attachable for read-write use by one node at a time. Actual behavior depends on the cluster's storage provider.

The `labels` field on the StatefulSet metadata is separate from the pod-template labels. The pod-template labels are what the selector and Service use.

## Important security and database limitations

- The root password is hard-coded as `root` for demonstration. Do not use this password in a real environment. Store credentials in a Kubernetes Secret and reference the Secret from the pod environment.
- All three pods initialize as separate MySQL servers with their own PVCs. A request sent to `mysql-service` may reach any selected pod, and each pod can have different data.
- Increasing `replicas` does not make MySQL data replicate. Use a MySQL replication design or a database operator for a real multi-instance deployment.
- The PVC template requests storage but does not define a StorageClass. The cluster needs a default StorageClass, or you must specify a suitable `storageClassName`.
- The image is pinned to the older `mysql:5.7` series for this example. Select a currently supported MySQL version and follow its upgrade guidance for new deployments.

## Prerequisites

- A Kubernetes cluster and a working `kubectl` context.
- A default StorageClass or a suitable StorageClass configured in the PVC template.

Check the cluster and storage classes:

```bash
kubectl cluster-info
kubectl get nodes
kubectl get storageclass
```

## Deploy

Run these commands from this `statefulSet` directory. Create the namespace first, then the Service, then the StatefulSet:

```bash
kubectl apply -f namespace.yml
kubectl apply -f service.yml
kubectl apply -f statefulSet.yml
```

Wait for the StatefulSet rollout:

```bash
kubectl rollout status statefulset/statefulset-app -n mysql
```

## Verify the deployment

Check the StatefulSet and the ordered pod names:

```bash
kubectl get statefulset statefulset-app -n mysql
kubectl get pods -n mysql -o wide
kubectl get service mysql-service -n mysql
```

The StatefulSet should report `3/3` ready replicas once all pods are healthy. Inspect the persistent volume claims separately; `kubectl get all` does not list PVCs:

```bash
kubectl get pvc -n mysql
```

Each pod should have its own claim, normally named using the volume-claim template and pod name, for example:

```text
mysql-persistent-storage-statefulset-app-0
mysql-persistent-storage-statefulset-app-1
mysql-persistent-storage-statefulset-app-2
```

Check the database initialized on a pod:

```bash
kubectl exec -it -n mysql statefulset-app-0 -- mysql -uroot -p -e "SHOW DATABASES;"
```

When prompted, enter the demo root password `root`. This checks only that pod; the three databases are independent.

## Storage behavior

`volumeClaimTemplates` creates one PVC for each StatefulSet pod. If a pod is deleted and recreated, the replacement keeps the same ordinal and is associated with its existing claim. Deleting a pod does not normally delete its PVC or its database data.

Review claim and pod events if a pod remains pending:

```bash
kubectl describe pod statefulset-app-0 -n mysql
kubectl describe pvc -n mysql
kubectl get events -n mysql --sort-by=.metadata.creationTimestamp
```

Common causes include no default StorageClass, insufficient available storage, or a volume that cannot be attached to the node.

## Troubleshooting

### Pods are `Pending`

Check the PVCs and events. A PVC that remains `Pending` usually indicates a StorageClass or storage-provisioning issue.

### Pods are `ImagePullBackOff`

Check the image name and node access to the container registry:

```bash
kubectl describe pod statefulset-app-0 -n mysql
```

### MySQL container is restarting or not ready

Inspect its logs and pod events:

```bash
kubectl logs statefulset-app-0 -n mysql
kubectl describe pod statefulset-app-0 -n mysql
```

### Data seems different between connections

That is expected with this example: each replica has a separate PVC and independent MySQL server. The Service can direct different connections to different pods. StatefulSet replicas alone do not synchronize database contents.

## Scale the StatefulSet

You can change the number of pods for a demonstration:

```bash
kubectl scale statefulset statefulset-app --replicas=4 -n mysql
kubectl get pods -n mysql
kubectl get pvc -n mysql
```

This creates another independent MySQL instance and PVC; it does not add that instance to a replication group.

## Cleanup

To remove the workload while keeping its data, delete the StatefulSet and Service but leave the namespace and PVCs:

```bash
kubectl delete -f statefulSet.yml
kubectl delete -f service.yml
kubectl get pvc -n mysql
```

PVCs created from a StatefulSet's volume claim template are normally retained when the StatefulSet is deleted, subject to its PVC retention policy. To remove the database data as well, delete the claims only after verifying that you no longer need them:

```bash
kubectl delete pvc --all -n mysql
```

> **Data deletion warning:** Deleting PVCs, or deleting the `mysql` namespace which contains them, removes the claims. Whether the underlying storage data is deleted or retained depends on the PersistentVolume reclaim policy. Check that policy before cleanup.
