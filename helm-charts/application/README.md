# Universal Helm Chart

A reusable universal Helm chart for deploying containerized applications to Kubernetes without maintaining a separate chart for every service.

## Features

- Deployments, Services, Ingress, and Gateway API HTTPRoutes
- Kubernetes NetworkPolicy, kgateway TrafficPolicy and controller-specific HTTPRoutePolicy resources
- Jobs, CronJobs, and Horizontal Pod Autoscaling
- ConfigMaps, Secrets, arbitrary volumes, and PersistentVolumeClaims
- Init containers, sidecars, lifecycle hooks, and custom manifests
- Optional Prometheus Operator ServiceMonitor
- Argo CD, Flux, and other GitOps workflows

## Requirements

- Helm 3
- Kubernetes 1.23+ for the complete built-in API set
- Gateway API CRDs and a compatible controller for `route` or `httpRoutes`
- The selected controller's policy CRD for `httpRoutePolicies`
- A network plugin that enforces Kubernetes NetworkPolicy for `networkPolicies`
- Prometheus Operator CRDs when `serviceMonitor.enabled=true`
- External Secrets Operator and its ExternalSecret CRD when using `externalSecrets`

Optional CRDs are not installed by this chart.

## Install

Add the repository:

```bash
helm repo add universal https://chaser100.github.io/u-helm-chart
helm repo update
```

Create a minimal `values.yaml`:

```yaml
image: ghcr.io/example/my-app
imageTag: "1.0.0"

service:
  port: 8080

ingress:
  enabled: true
  className: nginx
  hosts:
    - host: app.example.com
      paths:
        - path: /
          pathType: Prefix
```

For an existing release, read the [upgrade guide](https://github.com/chaser100/u-helm-chart/blob/main/docs/upgrading.md) before changing versions. Use this command when `values.yaml` contains all intended overrides:

```bash
helm upgrade --install my-app universal/application \
  --namespace my-app \
  --create-namespace \
  -f values.yaml
```

Pin a chart version in CI/CD:

```bash
helm search repo universal/application --versions

helm upgrade --install my-app universal/application \
  --version <VERSION> \
  --namespace my-app \
  --create-namespace \
  -f values.yaml
```

## Common Use Cases

### Deployment Strategy

The chart uses the Kubernetes default rollout behavior unless `deploymentStrategy` is set.

```yaml
deploymentStrategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 0
    maxSurge: 1
```

Use `type: Recreate` for workloads that cannot run old and new Pods at the same time.

### Main Container Arguments and Multiple Ports

```yaml
args:
  - --config=/etc/application/config.yaml

revisionHistoryLimit: 2

containerPorts:
  - name: metrics
    containerPort: 8080
  - name: health
    containerPort: 8081

service:
  enabled: true
  ports:
    - name: metrics
      port: 8080
      targetPort: metrics
    - name: health
      port: 8081
      targetPort: health
```

Set `service.enabled: false` for workloads that do not need a chart-managed Service. Legacy single-port `service.name`, `service.port`, `service.targetPort`, `service.protocol`, and `service.appProtocol` values remain supported.

### Existing Service Account

Disable ServiceAccount creation and reference an account managed outside this chart:

```yaml
serviceAccount:
  create: false
  name: existing-service-account
```

When `name` is empty, the chart omits `serviceAccountName` from the Pod spec. Kubernetes then assigns the namespace `default` ServiceAccount.

### Gateway API HTTPRoute

Use the simple fields for a single path routed to the chart-managed Service:

```yaml
service:
  port: 8080

route:
  enabled: true
  gateway: public-gateway
  gatewayNamespace: gateway-system
  hostname: app.example.com
  path: /
```

For multiple matches, filters, traffic splitting, or other Gateway API options, set a complete `HTTPRoute.spec` under `route.spec`:

```yaml
fullnameOverride: my-app

service:
  port: 8080

route:
  enabled: true
  name: my-app
  spec:
    parentRefs:
      - name: public-gateway
        namespace: gateway-system
        sectionName: https
    hostnames:
      - app.example.com
    rules:
      - matches:
          - path:
              type: Exact
              value: /health
          - path:
              type: PathPrefix
              value: /api
        backendRefs:
          - name: my-app
            port: 8080
```

When `route.spec` is non-empty, it replaces the spec generated from `route.gateway`, `route.hostname`, `route.path`, and the other simple route fields. HTTPRoute metadata still comes from `route.name`, `route.labels`, and `route.annotations`.

### Multiple HTTPRoutes and policies

Each map key names a resource. All three maps default to `{}`. This example sends two hostnames to the application Service and sets a response header on the public route through kgateway.

```yaml
httpRoutes:
  public:
    gateway: edge
    hostname: app.example.com
  internal:
    gateway: private
    hostname: internal.example.com
    path: /api

httpRoutePolicies:
  public-header:
    routeName: public
    spec:
      transformation:
        response:
          set:
            - name: x-app
              value: example
```

The generated backend uses the chart Service in the release namespace. An HTTPRoute in another namespace needs a [ReferenceGrant](https://gateway-api.sigs.k8s.io/reference/api-types/referencegrant/) in the Service namespace. Set `rules` to supply your own backends or redirects, or `spec` for a complete HTTPRoute spec. Choose one of these forms if the chart Service is disabled.

Policy entries default to kgateway `TrafficPolicy`. For APISIX `HTTPRoutePolicy` or other CRDs, set both `apiVersion` and `kind`. Omit `routeName` when the spec includes its own attachment or a kgateway `ExtensionRef` filter references the policy.

### Kubernetes NetworkPolicy

This example allows ingress from Pods in the `gateways` namespace to Pods matching the chart selector. Other policies can also grant access.

```yaml
networkPolicies:
  from-gateways:
    ingress:
      - from:
          - namespaceSelector:
              matchLabels:
                kubernetes.io/metadata.name: gateways
```

Specify `ingress`, `egress` or both. A complete `spec` requires an explicit `podSelector`. Use `podSelector: {}` only to select every Pod in the namespace. See the [networking reference](https://github.com/chaser100/u-helm-chart/blob/main/docs/configuration.md#multiple-httproutes).

### Service Application Protocol

The chart-managed Service accepts an optional application protocol hint:

```yaml
service:
  name: http
  port: 9005
  targetPort: http
  appProtocol: grpc
```

Services created for `ingressPlain` paths support the same field:

```yaml
ingressPlain:
  enabled: true
  items:
    - rules:
        - host: grpc.example.com
          paths:
            - path: /
              backend:
                service:
                  name: grpc-api
                  port: 9005
              createService: true
              service:
                port: 9005
                targetPort: http
                appProtocol: grpc
```

The chart omits `appProtocol` when it is not configured for either Service type.

### Sync a Kubernetes Secret with ESO

With a configured SecretStore named `vault` in the release namespace, this imports all properties of the provider key into a Secret named `app-config`:

```yaml
externalSecrets:
  app-config:
    storeName: vault
    remoteKey: apps/example/config
```

For individual keys, generators, refresh policies or target templates, supply a complete `spec` under the entry. ESO evaluates expressions such as `{{ .password }}`. Each entry defaults to `external-secrets.io/v1`. Set its `apiVersion` to a version served by your installed CRD. See the [tested values](https://github.com/chaser100/u-helm-chart/blob/main/helm-charts/application/tests/values-test-external-secrets.yaml).

### ExternalSecret Lifecycle in Extra Manifests

`ExternalSecret` objects in `extraManifests` are ordinary resources by default. The chart does not add Helm hooks automatically.

For Argo CD ordering, add a sync wave directly to the manifest:

```yaml
extraManifests:
  - apiVersion: external-secrets.io/v1beta1
    kind: ExternalSecret
    metadata:
      name: app-secrets
      annotations:
        argocd.argoproj.io/sync-wave: "-5"
    spec:
      # ExternalSecret spec
```

Set `externalSecretHooks.enabled: true` only when the legacy automatic Helm pre-install/pre-upgrade hook behavior is required.

### Horizontal Autoscaling

```yaml
replicaCount: 2

resources:
  requests:
    cpu: 200m
    memory: 256Mi

autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70
```

### Database Migration Job

```yaml
job:
  enabled: true
  name: database-migration
  image: ghcr.io/example/my-app
  imageTag: "1.0.0"
  command: ["/bin/sh", "-c"]
  args: ["./app migrate"]
```

### Persistent Storage

```yaml
persistentVolumeClaims:
  - name: application-data
    size: 10Gi
    storageClassName: standard
    accessModes:
      - ReadWriteOnce
    mountPath: /var/lib/application
```

### Sidecar Container

```yaml
extraContainers:
  enabled: true
  containers:
    - name: log-collector
      image: fluent/fluent-bit:latest
      volumeMounts:
        - name: application-logs
          mountPath: /var/log/application

volumes:
  - name: application-logs
    emptyDir: {}
```

## Prometheus ServiceMonitor

The ServiceMonitor is disabled by default and does not affect clusters without the Prometheus Operator.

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
```

## Tested Configurations

- [Basic application](https://github.com/chaser100/u-helm-chart/blob/main/helm-charts/application/tests/values-test-basic.yaml)
- [Container arguments and multiple ports](https://github.com/chaser100/u-helm-chart/blob/main/helm-charts/application/tests/values-test-multi-port.yaml)
- [Deployment without Service](https://github.com/chaser100/u-helm-chart/blob/main/helm-charts/application/tests/values-test-service-disabled.yaml)
- [Deployment with an existing ServiceAccount](https://github.com/chaser100/u-helm-chart/blob/main/helm-charts/application/tests/values-test-service-account-disabled.yaml)
- [Deployment with the implicit namespace default ServiceAccount](https://github.com/chaser100/u-helm-chart/blob/main/helm-charts/application/tests/values-test-service-account-implicit-default.yaml)
- [Deployment strategy](https://github.com/chaser100/u-helm-chart/blob/main/helm-charts/application/tests/values-test-deployment-strategy.yaml)
- [Ingress](https://github.com/chaser100/u-helm-chart/blob/main/helm-charts/application/tests/values-test-ingress.yaml)
- [Plain Ingress](https://github.com/chaser100/u-helm-chart/blob/main/helm-charts/application/tests/values-test-ingress-plain.yaml)
- [Extra Ingress](https://github.com/chaser100/u-helm-chart/blob/main/helm-charts/application/tests/values-test-ingress-extra.yaml)
- [Gateway API HTTPRoute](https://github.com/chaser100/u-helm-chart/blob/main/helm-charts/application/tests/values-test-route.yaml) and [advanced HTTPRoute](https://github.com/chaser100/u-helm-chart/blob/main/helm-charts/application/tests/values-test-route-advanced.yaml)
- [Multiple HTTPRoutes](https://github.com/chaser100/u-helm-chart/blob/main/helm-charts/application/tests/values-test-http-routes.yaml), [route policies](https://github.com/chaser100/u-helm-chart/blob/main/helm-charts/application/tests/values-test-http-route-policies.yaml) and [NetworkPolicies](https://github.com/chaser100/u-helm-chart/blob/main/helm-charts/application/tests/values-test-network-policies.yaml)
- [Autoscaling](https://github.com/chaser100/u-helm-chart/blob/main/helm-charts/application/tests/values-test-autoscaling.yaml)
- [Jobs](https://github.com/chaser100/u-helm-chart/blob/main/helm-charts/application/tests/values-test-job.yaml) and [CronJobs](https://github.com/chaser100/u-helm-chart/blob/main/helm-charts/application/tests/values-test-cronjob.yaml)
- [Persistent storage and full configuration](https://github.com/chaser100/u-helm-chart/blob/main/helm-charts/application/tests/values-test-full.yaml)
- [Sidecars](https://github.com/chaser100/u-helm-chart/blob/main/helm-charts/application/tests/values-test-sidecar.yaml)
- [ServiceMonitor](https://github.com/chaser100/u-helm-chart/blob/main/helm-charts/application/tests/values-test-servicemonitor.yaml)
- [ExternalSecret lifecycle](https://github.com/chaser100/u-helm-chart/blob/main/helm-charts/application/tests/values-test-extra-manifests.yaml) and [opt-in Helm hooks](https://github.com/chaser100/u-helm-chart/blob/main/helm-charts/application/tests/values-test-external-secret-hooks.yaml)
- [Extra Deployments](https://github.com/chaser100/u-helm-chart/blob/main/helm-charts/application/tests/values-test-extra-deployments.yaml)
- [Custom manifests](https://github.com/chaser100/u-helm-chart/blob/main/helm-charts/application/tests/values-test-extra-manifests.yaml)

## Documentation

- [Configuration reference](https://github.com/chaser100/u-helm-chart/blob/main/docs/configuration.md)
- [Tested examples](https://github.com/chaser100/u-helm-chart/tree/main/helm-charts/application/tests)
- [Source repository](https://github.com/chaser100/u-helm-chart)

## Uninstall

```bash
helm uninstall my-app --namespace my-app
```

## License

MIT
