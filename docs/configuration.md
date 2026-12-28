# Configuration

The following table lists the configurable parameters and their default values. You can override these values by creating a custom `values.yaml` file or using the `--set` flag during installation.

## Deployment Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `replicaCount` | Number of replicas for the deployment | `1` |
| `image` | Container image name | `nginx` |
| `imageTag` | Container image tag | `latest` |
| `imagePullPolicy` | Image pull policy | `Always` |
| `imagePullSecrets` | List of image pull secrets for private registries | `[]` |
| `args` | Arguments passed to the main container command | `[]` |
| `containerPorts` | Main container port definitions | `[]` |
| `revisionHistoryLimit` | Number of old ReplicaSets retained by the Deployment | `10` |
| `nameOverride` | Override the name of the chart | `""` |
| `fullnameOverride` | Override the full name of the chart | `""` |
| `deploymentAnnotations` | Additional annotations for the deployment | `{}` |
| `deploymentStrategy` | Kubernetes Deployment update strategy | `{}` |
| `podAnnotations` | Additional annotations for pods | `{}` |
| `podLabels` | Additional labels for pods | `{}` |

### Example

```yaml
replicaCount: 3
image: myregistry/myapp
imageTag: v1.2.3
imagePullPolicy: IfNotPresent
args:
  - --config=/etc/application/config.yaml
revisionHistoryLimit: 2
containerPorts:
  - name: http
    containerPort: 8080
    protocol: TCP
imagePullSecrets:
  - name: regcred
```

## Deployment Strategy

By default, the chart omits `spec.strategy` and lets Kubernetes apply its default `RollingUpdate` behavior. Set `deploymentStrategy` when you need explicit rollout settings or the `Recreate` strategy.

### RollingUpdate Example

```yaml
deploymentStrategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 0
    maxSurge: 1
```

### Recreate Example

```yaml
deploymentStrategy:
  type: Recreate
```

Do not set `rollingUpdate` when `type: Recreate`.

## Service Account

| Parameter | Description | Default |
|-----------|-------------|---------|
| `serviceAccount.create` | Whether to create a service account | `true` |
| `serviceAccount.automount` | Automatically mount the service account token | `true` |
| `serviceAccount.annotations` | Additional annotations for the service account | `{}` |
| `serviceAccount.name` | ServiceAccount name; defaults to the chart fullname when created and is omitted when creation is disabled | `""` |
| `job.serviceAccountAnnotations` | Extra ServiceAccount annotations applied when `job.enabled=true` (merged with `serviceAccount.annotations`) | `{}` |

### Example

```yaml
serviceAccount:
  create: true
  automount: true
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/my-role
  name: my-service-account
```

To use an existing ServiceAccount without creating one:

```yaml
serviceAccount:
  create: false
  name: existing-service-account
```

If `name` is empty, the chart omits `serviceAccountName` from the Pod spec. Kubernetes then assigns the namespace `default` ServiceAccount.

## Security Context

| Parameter | Description | Default |
|-----------|-------------|---------|
| `podSecurityContext` | Security context for the pod | `{}` |
| `shareProcessNamespace` | Enable process namespace sharing between containers in the pod | `false` |
| `securityContext` | Security context for the container | `{}` |

**Note:** When `shareProcessNamespace` is set to `true`, containers in the pod can see and signal processes from other containers in the same pod. This is useful for debugging and monitoring scenarios, but should be used with caution as it reduces process isolation.

### Example

```yaml
podSecurityContext:
  fsGroup: 2000
  runAsNonRoot: true
  runAsUser: 1000

shareProcessNamespace: true

securityContext:
  capabilities:
    drop:
    - ALL
  readOnlyRootFilesystem: true
  allowPrivilegeEscalation: false
```

## Service

| Parameter | Description | Default |
|-----------|-------------|---------|
| `service.enabled` | Create the chart-managed Service | `true` |
| `service.name` | Name of the service port | `http` |
| `service.type` | Type of service (ClusterIP, NodePort, LoadBalancer) | `ClusterIP` |
| `service.port` | Service port | `80` |
| `service.protocol` | Service protocol | `TCP` |
| `service.appProtocol` | Optional application protocol hint for the Service port | `""` |
| `service.ports` | Multiple Service port definitions | `[]` |

### Example

```yaml
service:
  enabled: true
  name: http
  type: LoadBalancer
  port: 8080
  protocol: TCP
  appProtocol: grpc
```

When `service.ports` is empty, the chart uses the legacy `service.name`, `service.port`, `service.targetPort`, `service.protocol`, and `service.appProtocol` fields. A non-empty `service.ports` list replaces that single generated Service port. Built-in Ingress and simple HTTPRoute configurations target the first entry in `service.ports`.

When `containerPorts` is empty and `service.enabled: true`, the Deployment keeps the legacy container port derived from the single Service fields. A non-empty `containerPorts` list replaces it. When `service.enabled: false`, the chart omits the Service; define `containerPorts` separately if the Pod should declare ports.

Built-in Ingress resources and the simple HTTPRoute configuration require the chart-managed Service. Disable them with `service.enabled: false`, or use raw manifests and advanced `route.spec` with an independently managed Service.

### Multiple Ports Example

```yaml
containerPorts:
  - name: metrics
    containerPort: 8080
  - name: health
    containerPort: 8081

service:
  ports:
    - name: metrics
      port: 8080
      targetPort: metrics
      protocol: TCP
    - name: health
      port: 8081
      targetPort: health
      protocol: TCP
```

## ServiceMonitor

Creates an optional `monitoring.coreos.com/v1` `ServiceMonitor` for the Service managed by this chart. It is disabled by default and does not require the Prometheus Operator CRDs unless `serviceMonitor.enabled=true`.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `serviceMonitor.enabled` | Create a ServiceMonitor resource | `false` |
| `serviceMonitor.name` | Override the ServiceMonitor name | `""` |
| `serviceMonitor.namespace` | Override the ServiceMonitor namespace; the chart release namespace is selected automatically | `""` |
| `serviceMonitor.labels` | Additional labels, including labels used by Prometheus selectors | `{}` |
| `serviceMonitor.annotations` | Additional ServiceMonitor annotations | `{}` |
| `serviceMonitor.selector` | Override the Service selector; chart Service labels are used when empty | `{}` |
| `serviceMonitor.namespaceSelector` | Select Services from other namespaces | `{}` |
| `serviceMonitor.endpoints` | Prometheus Operator endpoint definitions | See `values.yaml` |

Each endpoint references a named Service port. The default endpoint uses the chart Service port named `http` and scrapes `/metrics` every 30 seconds.

### Example

```yaml
service:
  name: http
  port: 9113

serviceMonitor:
  enabled: true
  labels:
    release: kube-prometheus-stack
  endpoints:
    - port: http
      path: /metrics
      interval: 30s
      scrapeTimeout: 10s
```

The Prometheus Operator and its `ServiceMonitor` CRD must be installed separately before enabling this feature.

## Ingress

| Parameter | Description | Default |
|-----------|-------------|---------|
| `ingress.enabled` | Enable ingress | `false` |
| `ingress.className` | Ingress controller class name | `""` |
| `ingress.annotations` | Ingress annotations | `{}` |
| `ingress.hosts` | List of ingress hosts and paths | See values.yaml |
| `ingress.tls` | TLS configuration for ingress | `[]` |

### Example

```yaml
ingress:
  enabled: true
  className: nginx
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
    nginx.ingress.kubernetes.io/rewrite-target: /
  hosts:
    - host: example.com
      paths:
        - path: /
          pathType: Prefix
    - host: api.example.com
      paths:
        - path: /api
          pathType: Prefix
  tls:
    - secretName: example-tls
      hosts:
        - example.com
        - api.example.com
```

## Extra Ingress

An additional ingress resource with the same structure as the main ingress.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `extra.ingress.enabled` | Enable extra ingress | `false` |
| `extra.ingress.className` | Ingress controller class name | `""` |
| `extra.ingress.annotations` | Ingress annotations | `{}` |
| `extra.ingress.hosts` | List of ingress hosts and paths | See values.yaml |
| `extra.ingress.tls` | TLS configuration for ingress | `[]` |

## Gateway API Route

Use `route` for one `gateway.networking.k8s.io/v1` HTTPRoute or [httpRoutes](#multiple-httproutes) for named routes. The generated backend uses the chart fullname and the first `service.ports` entry, falling back to `service.port`.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `route.enabled` | Enable HTTPRoute creation | `false` |
| `route.spec` | Complete advanced `HTTPRoute.spec`; replaces the generated simple spec when non-empty | `{}` |
| `route.name` | HTTPRoute name (uses chart fullname if empty) | `""` |
| `route.labels` | Additional HTTPRoute labels | `{}` |
| `route.annotations` | HTTPRoute annotations | `{}` |
| `route.gateway` | Gateway name for `parentRefs` | `""` |
| `route.gatewayNamespace` | Gateway namespace for `parentRefs` (optional) | `""` |
| `route.sectionName` | Gateway listener/section name (optional) | `""` |
| `route.hostname` | Route hostname | `chart-example.local` |
| `route.path` | Path match value | `/` |
| `route.pathMatchType` | Path match type | `PathPrefix` |
| `route.backendWeight` | Backend reference weight | `1` |
| `route.timeouts.request` | Maximum end-to-end request duration (Gateway API Duration) | not set |
| `route.timeouts.backendRequest` | Maximum gateway-to-backend request duration (Gateway API Duration) | not set |

`route.gateway` is required when `route.enabled: true` and `route.spec` is empty.
The chart renders `route` when `route.enabled: true` and `deploymentDisable: false`. With `service.enabled: false`, provide a backend that already exists.

### Simple Example

```yaml
route:
  enabled: true
  gateway: internal
  gatewayNamespace: kgateway-system
  sectionName: https-internal-wildcard
  hostname: app.internal.example.com
  path: /
  pathMatchType: PathPrefix
  backendWeight: 1
  timeouts:
    request: 75s
    backendRequest: 75s
```

### Advanced Example

Set `route.spec` to use the complete Gateway API structure. This example exposes two paths through one rule, matching the production-style case that previously required `extraManifests`:

```yaml
fullnameOverride: clustersentinel

service:
  port: 8080

route:
  enabled: true
  name: clustersentinel
  spec:
    parentRefs:
      - group: gateway.networking.k8s.io
        kind: Gateway
        name: external
        namespace: kgateway-system
        sectionName: https-wildcard
    hostnames:
      - clustersentinel.example.com
    rules:
      - matches:
          - path:
              type: Exact
              value: /health
          - path:
              type: PathPrefix
              value: /api
        backendRefs:
          - group: ""
            kind: Service
            name: clustersentinel
            port: 8080
            weight: 1
```

When `route.spec` is non-empty, the chart renders it unchanged instead of generating a spec from the simple route fields. HTTPRoute metadata remains configurable through `route.name`, `route.labels`, and `route.annotations`. See the [advanced tested example](../helm-charts/application/tests/values-test-route-advanced.yaml).

## Multiple HTTPRoutes

`httpRoutes`, `httpRoutePolicies` and `networkPolicies` are independent maps. Each defaults to `{}`. Add one entry per resource, using its Kubernetes name as the map key. Each entry accepts `metadata`, including `namespace`, `annotations` and `labels`. Custom labels override matching chart labels. The release namespace applies by default.

Install the Gateway API CRDs and a Gateway controller before deploying HTTPRoutes. You can combine `route` and `httpRoutes` as long as each HTTPRoute has a unique name within its namespace.

```yaml
httpRoutes:
  app-public:
    gateway: edge
    gatewayNamespace: gateways
    hostname: app.example.com
  app-private:
    gateway: internal
    rules:
      - matches:
          - path: {type: Exact, value: /health}
        backendRefs:
          - name: health
            port: 8081
```

| Route configuration | Behavior |
|---|---|
| `gateway` | Attach to this Gateway and forward `PathPrefix /` to the application Service. Without `hostname`, the route can match any hostname allowed by the listener. |
| `gatewayNamespace`, `sectionName`, `hostname` | Optionally select the Gateway namespace, listener and hostname. |
| `path`, `pathMatchType`, `backendWeight`, `timeouts` | Customize the generated rule. Weight defaults to 1. Set `timeouts.request` or `timeouts.backendRequest` where supported. |
| `gateway` and `rules` | Supply complete HTTPRoute rules including backends or redirects. The chart generates the parent and optional hostname. |
| `spec` | Supply the entire [HTTPRoute spec](https://gateway-api.sigs.k8s.io/reference/api-types/httproute/), including any parentRefs, hostnames, rules and extensions. |
| `apiVersion` | Defaults to `gateway.networking.k8s.io/v1`. Select a version served by your cluster. |

Use one rule source per route. The generated backend points to the chart Service in the release namespace. It uses the first entry in `service.ports` or falls back to `service.port`. If you place the HTTPRoute in another namespace with `metadata.namespace`, create a [ReferenceGrant](https://gateway-api.sigs.k8s.io/reference/api-types/referencegrant/) in the Service namespace to allow the reference.

Named resources work with `deploymentDisable: true`. When the chart Service is disabled by that setting or by `service.enabled: false`, supply `rules` or `spec` with your own backends or redirects. See the [tested routes](../helm-charts/application/tests/values-test-http-routes.yaml).

## HTTPRoute policies

Install the selected controller and its policy CRD. Each `httpRoutePolicies` entry defaults to kgateway's `gateway.kgateway.dev/v1alpha1` `TrafficPolicy`. Set `routeName` to generate one `spec.targetRefs` entry for an HTTPRoute in the same namespace. The route can belong to another release.

```yaml
httpRoutePolicies:
  app-header:
    routeName: app-public
    spec:
      transformation:
        response:
          set:
            - name: x-app
              value: example
```

For a complete controller-specific policy, omit `routeName` and supply the native `spec`. Set `apiVersion` and `kind` together for other controllers. The chart preserves controller template expressions verbatim. See the [kgateway and APISIX HTTPRoutePolicy examples](../helm-charts/application/tests/values-test-http-route-policies.yaml).

For a single [kgateway HTTPRoute rule](https://kgateway.dev/docs/envoy/latest/about/policies/trafficpolicy/), use `spec.targetRefs[].sectionName` to select the named rule. For an existing [`ExtensionRef` filter](../helm-charts/application/tests/values-test-kgateway-extension-ref.yaml), omit both `routeName` and `spec.targetRefs`. The filter references the policy by name.

## Network policies

Each `networkPolicies` entry creates a `networking.k8s.io/v1` NetworkPolicy. Use a network plugin that enforces NetworkPolicy. The short form uses the same selector as the Service. It also selects Job and CronJob Pods that carry the same labels. Each supplied direction adds its corresponding `policyTypes` entry, including when its rule list is empty.

```yaml
networkPolicies:
  from-gateways:
    ingress:
      - from:
          - namespaceSelector:
              matchLabels:
                kubernetes.io/metadata.name: gateways
        ports:
          - protocol: TCP
            port: 80
```

This policy grants ingress to Pod port 80 from the `gateways` namespace. An empty list such as `egress: []` isolates the selected Pods for that direction and grants no traffic, including DNS. Grants from other matching policies still apply.

Supply a complete `spec` for custom selectors and policy types. The chart requires an explicit `spec.podSelector` in this form. Use `podSelector: {}` only if you intend to select every Pod in the policy namespace. See [tested policies](../helm-charts/application/tests/values-test-network-policies.yaml) and [Kubernetes NetworkPolicy semantics](https://kubernetes.io/docs/concepts/services-networking/network-policies/).

## Plain Ingress

A flexible feature for creating arbitrary Ingress resources with advanced configuration, including automatic service creation.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `ingressPlain.enabled` | Enable plain ingress | `false` |
| `ingressPlain.items` | List of ingress objects | `[]` |

Each item in `ingressPlain.items` supports:

- `name` - Ingress name (auto-generated if not specified)
- `className` - Ingress controller class
- `annotations` - Ingress annotations
- `labels` - Additional labels
- `tls` - TLS configuration:
  - `secretName` - TLS secret name
  - `hosts` - List of hosts
- `rules` - List of ingress rules:
  - `host` - Domain name
  - `paths` - List of paths:
    - `path` - Route path (e.g., `/api`)
    - `pathType` - Path type (`Prefix`, `Exact`, `ImplementationSpecific`)
    - `backend.service.name` - Backend service name
    - `backend.service.port` - Backend service port
    - `createService` - Whether to automatically create a Service for this path
    - `service` - Service configuration (optional):
      - `type` - Service type (`ClusterIP`, `NodePort`, `LoadBalancer`)
      - `port`, `targetPort`, `portName`, `protocol` - Service port configuration
      - `appProtocol` - Optional application protocol hint for the Service port, such as `grpc` or `kubernetes.io/h2c`
      - `selector` - Pod selector labels
      - `annotations`, `labels` - Service metadata

### Example

```yaml
ingressPlain:
  enabled: true
  items:
    - name: public-api
      className: nginx
      annotations:
        nginx.ingress.kubernetes.io/rewrite-target: /
        cert-manager.io/cluster-issuer: letsencrypt-prod
      rules:
        - host: api.example.com
          paths:
            - path: /
              backend:
                service:
                  name: users-service
                  port: 8080
              createService: true
              service:
                type: ClusterIP
                selector:
                  app: users
                port: 8080
                targetPort: 8080
                appProtocol: grpc
            - path: /orders
              backend:
                service:
                  name: orders-service
                  port: 9090
              createService: false
      tls:
        - secretName: api-tls
          hosts:
            - api.example.com
```

## Health Probes

| Parameter | Description | Default |
|-----------|-------------|---------|
| `livenessProbe` | Liveness probe configuration | `{}` |
| `readinessProbe` | Readiness probe configuration | `{}` |
| `startupProbe` | Startup probe configuration | `{}` |
| `lifecycle` | Container lifecycle hooks (`postStart`, `preStop`) | `{}` |

### Example

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: http
  initialDelaySeconds: 30
  periodSeconds: 10
  timeoutSeconds: 5
  failureThreshold: 3

readinessProbe:
  httpGet:
    path: /ready
    port: http
  initialDelaySeconds: 5
  periodSeconds: 5
  timeoutSeconds: 3
  failureThreshold: 3

startupProbe:
  httpGet:
    path: /startup
    port: http
  initialDelaySeconds: 10
  periodSeconds: 10
  timeoutSeconds: 5
  failureThreshold: 30

lifecycle:
  postStart:
    exec:
      command:
        - /bin/sh
        - -c
        - echo postStart
  preStop:
    exec:
      command:
        - /bin/sh
        - -c
        - echo preStop
```

## Autoscaling

| Parameter | Description | Default |
|-----------|-------------|---------|
| `autoscaling.enabled` | Enable Horizontal Pod Autoscaler | `false` |
| `autoscaling.minReplicas` | Minimum number of replicas | `1` |
| `autoscaling.maxReplicas` | Maximum number of replicas | `100` |
| `autoscaling.targetCPUUtilizationPercentage` | Target CPU utilization percentage | `80` |
| `autoscaling.targetMemoryUtilizationPercentage` | Target memory utilization percentage (optional) | `null` |

### Example

```yaml
autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70
  targetMemoryUtilizationPercentage: 80
```

## Resources

| Parameter | Description | Default |
|-----------|-------------|---------|
| `resources.requests` | Resource requests (CPU, memory) | `{}` |
| `resources.limits` | Resource limits (CPU, memory) | `{}` |

### Example

```yaml
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 512Mi
```

## ConfigMaps

Mount ConfigMaps as volumes in the pod.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `configmapAnnotations` | Additional annotations for generated ConfigMaps | `{}` |
| `configMaps` | List of ConfigMap configurations | `[]` |

Each ConfigMap entry supports:

- `name` - ConfigMap name
- `mountPath` - Mount path in the container
- `readOnly` - Whether the volume is read-only
- `defaultMode` - Default file mode (e.g., `0440`)
- `subPath` - Subpath within the volume (optional)
- `items` - List of items to include (optional)
- `data` - ConfigMap data

### Example

```yaml
configmapAnnotations:
  argocd.argoproj.io/sync-wave: "-10"

configMaps:
  - name: app-config
    mountPath: /etc/app-config
    readOnly: true
    defaultMode: 0440
    data:
      app.conf: |
        debug = true
        log_level = info
  - name: partial-config
    mountPath: /etc/partial
    subPath: app.conf
    readOnly: false
    items:
      - key: app.conf
        path: config-file
    data:
      app.conf: |
        key=value
```

## PersistentVolumeClaims

Create and manage PersistentVolumeClaims (PVCs) for persistent storage. PVCs are automatically mounted in the main application container when `mountPath` is specified. Init containers and sidecars require their own PVC or volume-mount configuration.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `persistentVolumeClaims` | List of PVC definitions | `[]` |

Each PVC entry supports:
- `name` - PVC name (required)
- `size` - Storage size (e.g., "10Gi", defaults to "1Gi" if not specified)
- `storageClassName` - Storage class name (optional)
- `accessModes` - List of access modes (defaults to `["ReadWriteOnce"]` if not specified)
- `mountPath` - Mount path in containers (optional, if specified, PVC will be automatically mounted)
- `readOnly` - Whether the volume is read-only (defaults to `false`)
- `subPath` - Subpath within the volume (optional)
- `annotations` - Additional annotations for the PVC
- `resources` - Custom resources specification (overrides `size` if specified)
- `volumeMode` - Volume mode (Filesystem or Block)
- `dataSource` - Data source for cloning volumes
- `selector` - Label selector for volume binding

**Note:** When `mountPath` is specified, the PVC is automatically:
- Added to the pod's volumes
- Mounted in the main container only

PVCs from `persistentVolumeClaims` are **not** automatically mounted in init containers or sidecar containers. To use persistent storage in init containers or sidecar containers, configure individual `pvc` settings for each container.

### Example

```yaml
persistentVolumeClaims:
  - name: data-storage
    size: 10Gi
    storageClassName: fast-ssd
    accessModes:
      - ReadWriteOnce
    mountPath: /data
    readOnly: false
  - name: logs-storage
    size: 5Gi
    storageClassName: standard
    accessModes:
      - ReadWriteOnce
    mountPath: /var/log
    readOnly: false
  - name: shared-storage
    size: 20Gi
    storageClassName: nfs
    accessModes:
      - ReadWriteMany
    mountPath: /shared
    annotations:
      volume.beta.kubernetes.io/storage-class: nfs
```

### Using PVCs in Init Containers

Each init container can have its own PVC configured individually:

```yaml
initContainers:
  enabled: true
  containers:
    - name: init-migration
      image: myapp
      command: ["/bin/sh", "-c"]
      args: ["python manage.py migrate"]
      pvc:
        enabled: true
        name: init-migration-pvc
        size: 5Gi
        storageClassName: standard
        accessModes:
          - ReadWriteOnce
        mountPath: /data
        readOnly: false
```

### Using PVCs in Sidecar Containers

Each sidecar container can have its own PVC configured individually:

```yaml
extraContainers:
  enabled: true
  containers:
    - name: log-collector
      image: fluent/fluent-bit:latest
      pvc:
        enabled: true
        name: log-collector-pvc
        size: 10Gi
        storageClassName: standard
        accessModes:
          - ReadWriteOnce
        mountPath: /var/log
        readOnly: false
```

## Volumes

Additional volumes for mounting ConfigMaps, Secrets, and other volume types.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `volumes` | List of volume definitions | `{}` |
| `volumeMounts` | List of volume mount definitions | `{}` |

### Example

```yaml
volumes:
  - name: custom-secret
    secret:
      secretName: mysecret
      optional: false
  - name: temp-storage
    emptyDir: {}

volumeMounts:
  - name: custom-secret
    mountPath: "/etc/secrets"
    readOnly: true
  - name: temp-storage
    mountPath: "/tmp"
```

## Pod Scheduling

| Parameter | Description | Default |
|-----------|-------------|---------|
| `nodeSelector` | Node selector labels | `[]` |
| `tolerations` | Pod tolerations | `[]` |
| `affinity` | Pod affinity/anti-affinity rules | `{}` |

### Example

```yaml
nodeSelector:
  node-role.kubernetes.io/app: ""

tolerations:
  - key: "node-role.kubernetes.io/app"
    operator: "Exists"
    effect: "NoSchedule"

affinity:
  podAntiAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchExpressions:
              - key: app.kubernetes.io/name
                operator: In
                values:
                  - application
          topologyKey: kubernetes.io/hostname
```

## Init Containers

Run initialization containers that complete before the main application containers start. Useful for database migrations, file downloads, or other setup tasks.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `initContainers.enabled` | Enable init containers | `false` |
| `initContainers.containers` | List of init container definitions | `[]` |

Each init container supports:
- `name` - Container name (required)
- `image` - Container image (required)
- `imageTag` - Container image tag (defaults to main `imageTag` if not set)
- `imagePullPolicy` - Image pull policy (defaults to main `imagePullPolicy` if not set)
- `command` - Container command
- `args` - Container arguments
- `env` - Plain environment variables
- `envFromSecrets` - Environment variables from secrets
- `envFrom` - Environment variables from ConfigMaps or Secrets
- `volumeMounts` - Volume mounts
- `pvc` - Individual PVC configuration for this init container (optional)
  - `enabled` - Enable PVC creation (default: `false`)
  - `name` - PVC name (defaults to `{container-name}-pvc` if not set)
  - `size` - Storage size (e.g., "5Gi", defaults to "1Gi")
  - `storageClassName` - Storage class name
  - `accessModes` - List of access modes (defaults to `["ReadWriteOnce"]`)
  - `mountPath` - Mount path in the container
  - `readOnly` - Whether the volume is read-only (default: `false`)
  - `subPath` - Subpath within the volume (optional)
  - `annotations` - Additional annotations for the PVC
  - `resources` - Custom resources specification
  - `volumeMode` - Volume mode (Filesystem or Block)
  - `dataSource` - Data source for cloning volumes
  - `selector` - Label selector for volume binding
- `resources` - Resource requests and limits
- `securityContext` - Security context for the init container

**Note:** Init containers inherit global `env` variables from the root level. They run sequentially and must complete successfully before the main containers start. PVCs defined in `persistentVolumeClaims` are **not** automatically mounted in init containers - use individual `pvc` configuration if you need persistent storage for init containers.

### Example

```yaml
initContainers:
  enabled: true
  containers:
    - name: init-migration
      image: myapp
      imageTag: v1.0.0
      imagePullPolicy: IfNotPresent
      command: ["/bin/sh", "-c"]
      args: ["python manage.py migrate"]
      env:
        - name: INIT_ENV
          value: production
      envFromSecrets:
        - name: DB_PASSWORD
          secretName: db-secret
          secretKey: password
      envFrom:
        - secretRef:
            name: app-secrets
        - configMapRef:
            name: app-config
      volumeMounts:
        - name: init-data
          mountPath: /mnt/init
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
      resources:
        requests:
          cpu: 50m
          memory: 64Mi
        limits:
          cpu: 100m
          memory: 128Mi
    - name: init-download
      image: busybox:latest
      command: ["/bin/sh", "-c"]
      args: ["wget -O /data/config.json https://example.com/config.json"]
      volumeMounts:
        - name: shared-data
          mountPath: /data
```

## Sidecar Containers

Deploy additional containers alongside the main application container.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `extraContainers.enabled` | Enable sidecar containers | `false` |
| `extraContainers.containers` | List of sidecar container definitions | `[]` |
| `extraContainers.containers[].securityContext` | Security context for a sidecar container | `{}` |

Each sidecar container supports the same parameters as init containers, including individual `pvc` configuration.

### Example

```yaml
extraContainers:
  enabled: true
  containers:
    - name: sidecar
      image: busybox:latest
      command: ["sleep", "3600"]
      env:
        - name: SIDECAR_ENV
          value: production
      envFromSecrets:
        - name: BAR
          secretName: example-external-secret
          secretKey: BAR
      volumeMounts:
        - name: my-config
          mountPath: /mnt/config
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
      pvc:
        enabled: true
        name: sidecar-pvc
        size: 10Gi
        storageClassName: standard
        accessModes:
          - ReadWriteOnce
        mountPath: /var/log
        readOnly: false
      resources:
        requests:
          cpu: 50m
          memory: 64Mi
        limits:
          cpu: 100m
          memory: 128Mi
```

**Note:** Each sidecar container can have its own `env` variables. Global `env` variables from the root level are also inherited by all sidecar containers. PVCs defined in `persistentVolumeClaims` are **not** automatically mounted in sidecar containers - use individual `pvc` configuration if you need persistent storage for sidecar containers.

## Environment Variables

The chart supports three ways to configure environment variables:
1. **Plain environment variables** - Simple key-value pairs
2. **Environment variables from secrets** - Load specific keys from Kubernetes secrets
3. **Environment variables from secrets (envFrom)** - Load all keys from a secret

### Plain Environment Variables

| Parameter | Description | Default |
|-----------|-------------|---------|
| `env` | List of plain environment variables | `[]` |

This is useful for non-sensitive configuration values or when using tools like Bank Vaults webhooks that will mutate the deployment and add secret values later.

### Example

```yaml
env:
  - name: ENVIRONMENT
    value: production
  - name: LOG_LEVEL
    value: info
  - name: APP_NAME
    value: my-app
  - name: API_HOST
    value: api.example.com
```

### Environment Variables from Secrets

| Parameter | Description | Default |
|-----------|-------------|---------|
| `envFrom` | Additional `envFrom` entries for the main container | `[]` |
| `envFromSecrets.enableEnvFrom` | Enable loading all keys from a secret as env vars | `false` |
| `envFromSecrets.secretName` | Secret name for envFrom | `""` |
| `envSecrets.enableEnv` | Enable loading specific keys from secrets | `false` |
| `envSecrets.envs` | List of environment variable definitions from secrets | `[]` |

### Example with Bank Vaults Webhooks

When using Bank Vaults webhooks, you can define plain environment variables in values.yaml and add annotations. Bank Vaults will mutate the deployment after creation and inject secret values:

```yaml
podAnnotations:
  vault.security.banzaicloud.io/vault-addr: "https://vault.example.com:8200"
  vault.security.banzaicloud.io/vault-role: "my-app-role"
  vault.security.banzaicloud.io/vault-path: "kubernetes"
  vault.security.banzaicloud.io/vault-skip-verify: "false"

env:
  - name: DATABASE_URL
    value: ""  # Will be injected by Bank Vaults
  - name: API_KEY
    value: ""  # Will be injected by Bank Vaults
  - name: ENVIRONMENT
    value: production  # Plain value, not from vault
```

### Example with Secrets

```yaml
env:
  - name: ENVIRONMENT
    value: production

envFrom:
  - configMapRef:
      name: shared-config
  - secretRef:
      name: shared-secrets

envFromSecrets:
  enableEnvFrom: true
  secretName: example-external-secret

envSecrets:
  enableEnv: true
  envs:
    - name: API_KEY
      secretName: my-secret
      secretKey: API_KEY
    - name: DATABASE_URL
      secretName: db-secret
      secretKey: connection-string
```

## Job

Run a one-time Kubernetes Job.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `job.enabled` | Enable the job | `false` |
| `job.name` | Job name | `my-job` |
| `job.nameOverride` | Override Job name | `""` |
| `job.fullnameOverride` | Full override for Job name (highest priority) | `""` |
| `job.annotations` | Additional annotations for Job metadata | `{}` |
| `job.podAnnotations` | Additional annotations for Job Pod template metadata | `{}` |
| `job.extraLabels` | Additional labels for Job and Job Pod template metadata | `{}` |
| `job.serviceAccountName` | Override service account name for Job Pod | `""` |
| `job.serviceAccountAnnotations` | Additional annotations for chart-created ServiceAccount when Job is enabled | `{}` |
| `job.image` | Container image | `busybox` |
| `job.imageTag` | Container image tag | `latest` |
| `job.imagePullPolicy` | Image pull policy | `IfNotPresent` |
| `job.restartPolicy` | Restart policy | `OnFailure` |
| `job.backoffLimit` | Number of retries before marking as failed | `2` |
| `job.ttlSecondsAfterFinished` | Time-to-live for finished Jobs (seconds) | `null` |
| `job.command` | Container command | `["/bin/sh", "-c"]` |
| `job.args` | Container arguments | `[]` |
| `job.env` | Plain environment variables | `[]` |
| `job.envFrom` | List of `envFrom` sources (`secretRef`/`configMapRef`) | `[]` |
| `job.envFromSecrets` | Environment variables from secrets | `[]` |
| `job.resources` | Resource requests and limits | `{}` |

### Example

```yaml
job:
  enabled: true
  nameOverride: run-migrations
  annotations:
    argocd.argoproj.io/hook: Sync
    argocd.argoproj.io/sync-wave: "-50"
    argocd.argoproj.io/hook-delete-policy: BeforeHookCreation
  podAnnotations:
    example.com/pod-annotation: "true"
  extraLabels:
    app.kubernetes.io/component: migration
  image: postgres:14
  imageTag: latest
  imagePullPolicy: IfNotPresent
  restartPolicy: Never
  backoffLimit: 10
  ttlSecondsAfterFinished: 3600
  serviceAccountName: migration-sa
  serviceAccountAnnotations:
    argocd.argoproj.io/hook: Sync
    argocd.argoproj.io/sync-wave: "-50"
  command: ["php", "artisan", "migrate", "--force"]
  envFrom:
    - secretRef:
        name: app-env-secret
    - configMapRef:
        name: app-env-config
  env:
    - name: MIGRATION_ENV
      value: production
  envFromSecrets:
    - name: DB_HOST
      secretName: db-secret
      secretKey: host
    - name: DB_USER
      secretName: db-secret
      secretKey: user
    - name: DB_NAME
      secretName: db-secret
      secretKey: database
  resources:
    requests:
      cpu: 100m
      memory: 128Mi
    limits:
      cpu: 500m
      memory: 256Mi
```

## CronJob

Run scheduled Kubernetes CronJobs.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `cronjob.enabled` | Enable the cronjob | `false` |
| `cronjob.name` | CronJob name | `my-cronjob` |
| `cronjob.image` | Container image | `busybox` |
| `cronjob.imageTag` | Container image tag | `latest` |
| `cronjob.imagePullPolicy` | Image pull policy | `IfNotPresent` |
| `cronjob.schedule` | Cron schedule expression | `"*/5 * * * *"` |
| `cronjob.restartPolicy` | Restart policy | `OnFailure` |
| `cronjob.backoffLimit` | Number of retries | `1` |
| `cronjob.successfulJobsHistoryLimit` | Number of successful jobs to keep | `2` |
| `cronjob.failedJobsHistoryLimit` | Number of failed jobs to keep | `1` |
| `cronjob.command` | Container command | `["/bin/sh", "-c"]` |
| `cronjob.args` | Container arguments | `[]` |
| `cronjob.env` | Plain environment variables | `[]` |
| `cronjob.envFromSecrets` | Environment variables from secrets | `[]` |
| `cronjob.resources` | Resource requests and limits | `{}` |

### Example

```yaml
cronjob:
  enabled: true
  name: backup-cronjob
  image: postgres:14
  imageTag: latest
  imagePullPolicy: IfNotPresent
  schedule: "0 2 * * *"  # Daily at 2 AM
  restartPolicy: OnFailure
  backoffLimit: 2
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 2
  command: ["/bin/bash", "-c"]
  args: ["pg_dump -h $DB_HOST -U $DB_USER -d $DB_NAME > /backups/backup-$(date +%Y%m%d).sql"]
  env:
    - name: BACKUP_ENV
      value: production
  envFromSecrets:
    - name: DB_HOST
      secretName: db-secret
      secretKey: host
    - name: DB_USER
      secretName: db-secret
      secretKey: user
    - name: DB_NAME
      secretName: db-secret
      secretKey: database
  resources:
    requests:
      cpu: 200m
      memory: 256Mi
    limits:
      cpu: 500m
      memory: 512Mi
```

## External Secrets

`externalSecrets` is a map keyed by ExternalSecret resource name. Its default is `{}`. Before adding entries, install External Secrets Operator (ESO) and the ExternalSecret CRD. Configure a store with access to the provider key or supply the generator referenced by your spec.

```yaml
externalSecrets:
  app-config:
    storeName: vault
    remoteKey: apps/example/config
envFrom:
  - secretRef:
      name: app-config
```

This creates an ExternalSecret named `app-config`. ESO extracts all properties from the provider key into the same-named Kubernetes Secret, which the example Deployment reads through `envFrom`.

| Entry field | Usage |
|-------------|-------|
| `storeName`, `remoteKey` | Required for the shorthand. Supply a store name and a provider key suitable for `dataFrom.extract`. |
| `storeKind` | Defaults to `SecretStore` in the ExternalSecret namespace. Use `ClusterSecretStore` for a cluster-scoped store. |
| `spec` | Complete ExternalSecret spec for the selected API version. Use this in place of all three shorthand fields. |
| `apiVersion` | Defaults to `external-secrets.io/v1`. Select a different served version if needed. |
| `metadata` | Optional Kubernetes metadata, including annotations and labels. The map key supplies the name. Custom labels override matching chart labels. |

Use `spec` for key mappings, generators, rewrite rules, refresh settings, target templates and other fields supported by your installed CRD. Helm preserves ESO template expressions verbatim. See the [tested values](../helm-charts/application/tests/values-test-external-secrets.yaml) and the [ESO ExternalSecret API](https://external-secrets.io/latest/api/externalsecret/).

Set Argo CD sync waves or Helm hooks explicitly in the entry's `metadata.annotations`. The legacy `externalSecretHooks.enabled` switch applies only to `extraManifests`. When migrating a resource, move its spec and metadata in the same values change so that Helm renders its name once. Use plain ESO expressions in the new entry if the old manifest escaped them for Helm's `tpl`.

## Extra Manifests

Inject raw Kubernetes manifests for advanced use cases (e.g., ExternalSecrets, custom CRDs).

| Parameter | Description | Default |
|-----------|-------------|---------|
| `extraManifests` | List of Kubernetes manifest objects | `[]` |
| `externalSecretHooks.enabled` | Add legacy Helm hook annotations to every ExternalSecret in `extraManifests` | `false` |

`ExternalSecret` objects are rendered as ordinary resources by default. The chart does not add Helm hooks or deployment-order annotations automatically.

For Argo CD deployments that require ordering, add a sync wave directly to the manifest metadata:

### Example

```yaml
extraManifests:
  - apiVersion: external-secrets.io/v1beta1
    kind: ExternalSecret
    metadata:
      name: example-external-secret
      namespace: default
      annotations:
        argocd.argoproj.io/sync-wave: "-5"
    spec:
      refreshInterval: 10s
      secretStoreRef:
        name: vault-cluster-backend
        kind: ClusterSecretStore
      target:
        name: example-external-secret
        template:
          type: Opaque
      data:
        - secretKey: FOO
          remoteRef:
            key: path/keys
            property: FOO
        - secretKey: BAR
          remoteRef:
            key: path/keys
            property: BAR
```

To retain the legacy behavior, explicitly enable automatic hooks:

```yaml
externalSecretHooks:
  enabled: true
```

This adds `helm.sh/hook: pre-install,pre-upgrade`, `helm.sh/hook-weight: "-5"`, and `helm.sh/hook-delete-policy: before-hook-creation` to every `ExternalSecret` in `extraManifests`. Alternatively, define any required Helm hook annotations directly under each manifest's `metadata.annotations`.

## Extra Deployments

Define additional Deployment resources directly from values, with optional inheritance of `image`, `imageTag`, and `imagePullPolicy` from the main deployment.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `extraDeployments` | List of additional deployment definitions | `[]` |
| `extraDeployments[].name` | Deployment name | required |
| `extraDeployments[].selector.matchLabels` | Deployment selector labels | required |
| `extraDeployments[].template.labels` | Pod template labels | required |
| `extraDeployments[].image` | Container image (falls back to `.Values.image`) | `""` |
| `extraDeployments[].imageTag` | Container tag (falls back to `.Values.imageTag`) | `""` |
| `extraDeployments[].imagePullPolicy` | Pull policy (falls back to `.Values.imagePullPolicy`) | `""` |
| `extraDeployments[].inheritEnv` | When `true`, inherit app-level env/envFrom settings (`env`, `envFrom`, `envSecrets`, `envFromSecrets`) | `false` |
| `extraDeployments[].command` | Container command | `[]` |
| `extraDeployments[].args` | Container args | `[]` |
| `extraDeployments[].env` | Container env list | `[]` |
| `extraDeployments[].envFrom` | Container envFrom list | `[]` |
| `extraDeployments[].resources` | Container resources | `{}` |

### Example

```yaml
image: registry.example.com/php-app
imageTag: prod-793

extraDeployments:
  - name: app-scheduler
    replicas: 1
    inheritEnv: true
    selector:
      matchLabels:
        app: app-scheduler
    template:
      labels:
        app: app-scheduler
    command: ["php", "artisan", "schedule:work", "--whisper"]
    envFrom:
      - secretRef:
          name: app-config

  - name: app-worker-default
    replicas: 1
    selector:
      matchLabels:
        app: app-worker-default
    template:
      labels:
        app: app-worker-default
    imageTag: prod-794 # override only for this deployment
    command: ["php", "artisan", "queue:work", "--queue=default"]
```
