# MongoDB Helm Chart for Eclipse Foundation

This Helm chart deploys MongoDB on a Kubernetes cluster for Eclipse Foundation Common Build Infrastructure (CBI) projects.

## Installation

### Add the repository

```bash
helm repo add eclipse-cbi https://eclipse-cbi.github.io/helm-charts
helm repo update
```

### Install the chart

```bash
helm install my-mongodb ./charts/mongodb
```

### Install with custom values

```bash
helm install my-mongodb ./charts/mongodb \
  --set auth.rootUsername=admin \
  --set auth.rootPassword=secretpassword \
  --set auth.database=mydb \
  --set persistence.size=20Gi
```

## Configuration

The following table lists the configurable parameters and their default values.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `eclipseProject` | Eclipse Foundation project name | `eclipse-cbi` |
| `replicaCount` | Number of MongoDB replicas | `1` |
| `image.repository` | MongoDB image repository | `mongo` |
| `image.tag` | MongoDB image tag | `7.0.5` |
| `image.pullPolicy` | Image pull policy | `IfNotPresent` |
| `auth.enabled` | Enable authentication | `true` |
| `auth.rootUsername` | MongoDB root username | `admin` |
| `auth.rootPassword` | MongoDB root password (auto-generated if not set) | `""` |
| `auth.username` | Application username | `eclipse` |
| `auth.password` | Application password (auto-generated if not set) | `""` |
| `auth.database` | Default database | `eclipsedb` |
| `persistence.enabled` | Enable persistence using PVC | `true` |
| `persistence.storageClass` | PVC Storage Class | `""` |
| `persistence.size` | PVC Storage Size | `10Gi` |
| `service.type` | Kubernetes Service type | `ClusterIP` |
| `service.port` | MongoDB port | `27017` |
| `resources.limits.cpu` | CPU limit | `1000m` |
| `resources.limits.memory` | Memory limit | `2Gi` |
| `resources.requests.cpu` | CPU request | `500m` |
| `resources.requests.memory` | Memory request | `1Gi` |

## Persistence

The MongoDB data is persisted using a PersistentVolumeClaim. You can disable persistence by setting `persistence.enabled` to `false`.

## Authentication

By default, authentication is enabled. The chart will generate random passwords if not provided. You can retrieve the passwords using:

```bash
# Get root password
kubectl get secret my-mongodb -o jsonpath="{.data.mongodb-root-password}" | base64 -d

# Get application password
kubectl get secret my-mongodb -o jsonpath="{.data.mongodb-password}" | base64 -d
```

## Uninstallation

```bash
helm uninstall my-mongodb
```

This will remove all the Kubernetes components associated with the chart and delete the release.

## License

This chart is licensed under the Eclipse Public License 2.0.

## Support

For issues and contributions, please visit the [Eclipse CBI Helm Charts repository](https://github.com/eclipse-cbi/helm-charts).