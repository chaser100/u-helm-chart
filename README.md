# Universal Helm Chart

[![Helm Chart Version](https://img.shields.io/github/v/release/chaser100/u-helm-chart?label=Helm%20chart)](https://github.com/chaser100/u-helm-chart/releases)
[![Helm Tests](https://github.com/chaser100/u-helm-chart/actions/workflows/helm-tests.yml/badge.svg)](https://github.com/chaser100/u-helm-chart/actions/workflows/helm-tests.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-compatible-blue)](https://kubernetes.io/)

[Configuration](docs/configuration.md) · [Tested examples](helm-charts/application/tests/) · [Artifact Hub](https://artifacthub.io/packages/helm/universal-helm-chart/application)

A reusable, production-ready universal Helm chart for deploying applications to Kubernetes.

Universal Helm Chart is a generic Helm chart and reusable application Helm chart for Kubernetes. Deploy different containerized applications with one configurable chart instead of maintaining a separate chart for every service.

Configure Gateway API HTTPRoutes, kgateway TrafficPolicy, APISIX HTTPRoutePolicy and Kubernetes NetworkPolicy alongside your application in `values.yaml`.

## Quick Start

```bash
helm repo add universal https://chaser100.github.io/u-helm-chart
helm repo update

helm upgrade --install my-app universal/application \
  --namespace my-app \
  --create-namespace \
  --set image=nginx \
  --set imageTag=1.27
```

## Why Use This Chart?

Instead of maintaining one Helm chart per application, maintain one reusable chart and configure deployments entirely through `values.yaml`.

- Use one Helm chart across multiple applications
- Reduce duplicated Kubernetes templates between services
- Keep application-specific configuration in `values.yaml`
- Support both simple workloads and advanced Kubernetes configurations
- Integrate with Helm, Argo CD, Flux, and other GitOps workflows
- Deploy applications without creating a new application chart each time

See [Why This Chart?](docs/why-this-chart.md) for design goals, trade-offs, and cases where a dedicated chart is a better fit.

## Tested Examples

The [`tests/` directory](helm-charts/application/tests/) contains tested, ready-to-use `values.yaml` examples and is the source of truth for supported configurations. Every example is linted and rendered in CI.

- [Basic application](helm-charts/application/tests/values-test-basic.yaml)
- [Service application protocol](helm-charts/application/tests/values-test-service-app-protocol.yaml)
- [Container arguments and multiple ports](helm-charts/application/tests/values-test-multi-port.yaml)
- [Deployment without Service](helm-charts/application/tests/values-test-service-disabled.yaml)
- [Deployment with an existing ServiceAccount](helm-charts/application/tests/values-test-service-account-disabled.yaml)
- [Deployment with the implicit namespace default ServiceAccount](helm-charts/application/tests/values-test-service-account-implicit-default.yaml)
- [Deployment strategy](helm-charts/application/tests/values-test-deployment-strategy.yaml)
- [Ingress](helm-charts/application/tests/values-test-ingress.yaml), [plain Ingress](helm-charts/application/tests/values-test-ingress-plain.yaml), and [extra Ingress](helm-charts/application/tests/values-test-ingress-extra.yaml)
- [Gateway API HTTPRoute](helm-charts/application/tests/values-test-route.yaml) and [advanced HTTPRoute](helm-charts/application/tests/values-test-route-advanced.yaml)
- [Multiple HTTPRoutes](helm-charts/application/tests/values-test-http-routes.yaml), [route policies](helm-charts/application/tests/values-test-http-route-policies.yaml) and [NetworkPolicies](helm-charts/application/tests/values-test-network-policies.yaml)
- [Prometheus Operator ServiceMonitor](helm-charts/application/tests/values-test-servicemonitor.yaml)
- [ExternalSecret lifecycle](helm-charts/application/tests/values-test-extra-manifests.yaml) and [opt-in Helm hooks](helm-charts/application/tests/values-test-external-secret-hooks.yaml)
- [ExternalSecrets from a provider key or a complete ESO spec](helm-charts/application/tests/values-test-external-secrets.yaml)
- [Jobs](helm-charts/application/tests/values-test-job.yaml) and [CronJobs](helm-charts/application/tests/values-test-cronjob.yaml)
- [Storage and full configuration](helm-charts/application/tests/values-test-full.yaml)
- [Sidecars](helm-charts/application/tests/values-test-sidecar.yaml)

See all tested configurations in [`helm-charts/application/tests/`](helm-charts/application/tests/).

## Documentation

- [Why this chart?](docs/why-this-chart.md)
- [Configuration reference](docs/configuration.md)
- [Upgrade guide](docs/upgrading.md)
- [Deployment strategy](docs/configuration.md#deployment-strategy)
- [Ingress](docs/configuration.md#ingress)
- [Plain Ingress](docs/configuration.md#plain-ingress)
- [Gateway API](docs/configuration.md#gateway-api-route), [multiple routes](docs/configuration.md#multiple-httproutes) and [route policies](docs/configuration.md#httproute-policies)
- [Network policies](docs/configuration.md#network-policies)
- [Jobs](docs/configuration.md#job)
- [CronJobs](docs/configuration.md#cronjob)
- [Persistent storage](docs/configuration.md#persistentvolumeclaims)
- [Sidecars](docs/configuration.md#sidecar-containers)
- [Init containers](docs/configuration.md#init-containers)
- [ExternalSecret and extra manifests](docs/configuration.md#extra-manifests)
- [Configure External Secrets Operator resources](docs/configuration.md#external-secrets)
- [Extra deployments](docs/configuration.md#extra-deployments)

## Features

- **Flexible deployments** - Configure replicas, revision history, rollout strategies, commands, arguments, multiple ports, probes, resources, lifecycle hooks, and scheduling
- **Services, Ingress, and Gateway API** - Use optional single-port or multi-port Services, standard and plain Ingress, and simple or fully configurable Gateway API HTTPRoutes
- **Prometheus monitoring** - Optionally create a Prometheus Operator ServiceMonitor for the chart-managed Service
- **Jobs and CronJobs** - Run one-time and scheduled workloads with dedicated configuration
- **Autoscaling** - Scale Deployments with `autoscaling/v2` HorizontalPodAutoscaler resources
- **Security configuration** - Configure security contexts, service accounts, and Pod Security Standards-compatible settings
- **Storage** - Mount ConfigMaps, Secrets, arbitrary volumes, and PersistentVolumeClaims
- **Init and sidecar containers** - Run supporting containers alongside the main application
- **Custom resources** - Add raw Kubernetes manifests, control ExternalSecret lifecycle annotations, and define extra Deployments when needed
- **GitOps workflows** - Use the same chart with Helm, Argo CD, Flux, and other deployment tools

## Requirements

- Helm 3
- Kubernetes 1.23+ for the complete built-in API set used by the chart, including `autoscaling/v2`
- Gateway API CRDs and a compatible controller for `route` or `httpRoutes`
- The selected controller's policy CRD for `httpRoutePolicies`
- A network plugin that enforces Kubernetes NetworkPolicy for `networkPolicies`
- Prometheus Operator ServiceMonitor CRD when `serviceMonitor.enabled=true`
- External Secrets Operator and its ExternalSecret CRD when `externalSecrets` contains entries

Install the CRDs for the features you enable before installing the chart.

## Installation

This chart is published through GitHub Pages as a Helm repository.

### Add the Helm Repository

```bash
helm repo add universal https://chaser100.github.io/u-helm-chart
helm repo update
```

### Create Application Values

```yaml
# values.yaml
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

### Install or Upgrade

For an existing release, check the [upgrade guide](docs/upgrading.md) before changing versions. The following command assumes `values.yaml` contains all intended overrides:

```bash
helm upgrade --install my-app universal/application \
  --namespace my-app \
  --create-namespace \
  -f values.yaml
```

To pin a chart version in CI/CD, list available versions and pass the selected version explicitly:

```bash
helm search repo universal/application --versions

helm upgrade --install my-app universal/application \
  --version <VERSION> \
  --namespace my-app \
  --create-namespace \
  -f values.yaml
```

### Uninstall

```bash
helm uninstall my-app --namespace my-app
```

## Configuration

Use `httpRoutes`, `httpRoutePolicies` and `networkPolicies` to define resources by name. Each map defaults to `{}`. Start with a Gateway name to route traffic to the application Service, or supply a full `spec` for each resource. See the [networking reference](docs/configuration.md#multiple-httproutes).

The complete parameter reference and examples live in [Configuration](docs/configuration.md). Prefer the tested files in [`helm-charts/application/tests/`](helm-charts/application/tests/) when starting a new deployment.

## Troubleshooting

The commands below assume the release name and namespace are both `my-app`.

### Check Workload Status

```bash
kubectl get pods \
  --namespace my-app \
  --selector app.kubernetes.io/instance=my-app
```

### Describe Pods and Events

```bash
kubectl describe pods \
  --namespace my-app \
  --selector app.kubernetes.io/instance=my-app
```

### View Logs

```bash
kubectl logs \
  --namespace my-app \
  --selector app.kubernetes.io/instance=my-app \
  --all-containers=true
```

### Check Services and Routes

```bash
kubectl get services,endpoints,ingresses,httproutes \
  --namespace my-app \
  --selector app.kubernetes.io/instance=my-app
```

### Test Ingress

```bash
kubectl get ingress --namespace my-app
curl -H "Host: app.example.com" http://<INGRESS_IP>/
```

## Contributing

Contributions are welcome. Please open an issue or submit a pull request with a tested `values.yaml` example for user-visible chart behavior.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release history.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
