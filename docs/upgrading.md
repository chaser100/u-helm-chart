# Upgrading to application 0.4.7

From **0.4.6**, keep your existing `route` configuration. You don't need to migrate to `httpRoutes` or install new CRDs. The new `httpRoutes`, `httpRoutePolicies` and `networkPolicies` maps default to `{}` and create no resources until you add entries.

If Argo CD or Flux manages the release, change the chart version in Git, review the rendered diff and sync through your controller. To roll back, revert the Git change. Use the Helm commands below for releases you manage directly.

## Check your starting version

Run these commands in the intended cluster context. Replace `my-app` with the release name and namespace you use. Note the currently deployed revision for rollback.

```bash
release=my-app
namespace=my-app
helm history "$release" -n "$namespace"
helm get values "$release" -n "$namespace" -o yaml
```

Review the values privately. They can contain credentials. Omit `--all` so you see user overrides without old chart defaults.

| Starting version | What to check |
|---|---|
| 0.4.3–0.4.6 | Keep your overrides. For 0.4.3 and 0.4.4, check ServiceAccount ownership and the Pod identity when `serviceAccount.create: false`. With no explicit name, 0.4.7 omits `serviceAccountName`. |
| 0.2.9–0.4.2 | Avoid `--reuse-values`. The old defaults lack `service.enabled`, so Helm can omit an existing Service. Confirm the rendered Service name, ports and protocol. |
| 0.2.8 and earlier | Old defaults can fail schema validation. If you copied an entire old values file, start with your application overrides and compare them with the [current defaults](../helm-charts/application/values.yaml). For example, `nodeSelector` takes a map and `volumes` takes a list. |

If you upgrade from **0.4.1 or earlier**, check any ExternalSecrets in `extraManifests`. Since 0.4.2 the chart creates them as ordinary resources by default. Set `externalSecretHooks.enabled: true` only if you still need the old Helm hooks. Review the [changelog](../CHANGELOG.md) for other changes between releases.

## Review the rendered resources

- **Deployment** — The chart version changes the `helm.sh/chart` Pod label. Expect a [rollout](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#updating-a-deployment) even if the image stays the same.
- **Job** — An existing, non-hook Job with the same name can block an upgrade because its Pod template is normally immutable. Check whether it still exists and whether it is safe to run again. Plan its lifecycle before upgrading, especially for database migrations.
- **HTTPRoute** — In the simple `route` form, `backendWeight: 0` now sends no traffic to the backend. Omit it or set it to `1` to retain the old behavior. An explicit `hostname: ""` now omits `hostnames`, so the route can match any hostname allowed by the listener. Specify a hostname to limit it.
- **New networking keys** — If you previously used these names for custom values, review them before upgrading. Each now expects a map keyed by resource name. Avoid defining the same resource in a [networking map](configuration.md#multiple-httproutes) and in `extraManifests`.

## Preview and apply

The examples use Helm 3.18.4. [`--reset-then-reuse-values`](https://helm.sh/docs/v3/helm/helm_upgrade/) starts with the new chart defaults and reapplies saved user overrides. If you maintain a file with **all** intended overrides, you can replace this flag with `--reset-values -f values.yaml` in both commands. This drops any previous overrides missing from the file.

```bash
helm repo add universal https://chaser100.github.io/u-helm-chart
helm repo update universal
helm upgrade "$release" universal/application -n "$namespace" \
  --version 0.4.7 --reset-then-reuse-values --dry-run --hide-secret
```

Confirm the Service and route backends still match. Check the image, Pod identity and any Jobs. A dry run hides Kubernetes Secrets with `--hide-secret`, but other manifests can contain sensitive data. It cannot guarantee that Kubernetes will accept the update or that traffic will reach the application.

After reviewing the preview, apply the same settings and verify the release. Test a real application endpoint as well.

```bash
helm upgrade "$release" universal/application -n "$namespace" \
  --version 0.4.7 --reset-then-reuse-values --wait --timeout 5m
helm status "$release" -n "$namespace"
kubectl get deployments,pods,services,jobs -n "$namespace" \
  -l "app.kubernetes.io/instance=$release"
```

## Roll back

If you need to restore the previous release, use the known-good revision from `helm history`. A [Helm rollback](https://helm.sh/docs/v3/helm/helm_rollback/) cannot undo database migrations or other external changes made by Jobs.

```bash
helm history "$release" -n "$namespace"
read -r -p "Known-good revision: " revision
helm rollback "$release" "${revision:?Revision required}" -n "$namespace" --wait --timeout 5m
helm status "$release" -n "$namespace"
```
