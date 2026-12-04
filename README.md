# Camel Dashboard OpenShift All

Camel Dashboard All-in-One Helm Chart for Openshift

This is an umbrella Helm chart that deploys the complete Camel Dashboard solution, including:
- **Camel Monitor Operator**: Manages Camel Monitor instances
- **Camel Dashboard Console**: OpenShift Console plugin for Camel Dashboard
- **Hawtio Online Console Plugin**: Management and monitoring console for Java applications (disabled in 4.22.0 — version 0.8.0 is not fully compatible yet)

**Note**: The Camel Monitor Operator's built-in console plugin deployment (used with OLM installs) is disabled in this chart. The plugin is deployed by the `camel-dashboard-console` subchart.

## Version Compatibility

This Helm chart follows a versioning scheme aligned with OpenShift versions:
- **Chart version X.Y.Z** is compatible with **OpenShift X.Y**
- The patch version (Z) indicates chart-specific updates that don't change OCP compatibility

**Note**: Always use the latest patch version of the chart for your OpenShift version.

## Prerequisites

- OpenShift 4.22

## Installation procedure

Add repository
```
helm repo add camel-dashboard https://camel-tooling.github.io/camel-dashboard/charts
```

Install chart
```
$ helm install camel-dashboard-openshift-all camel-dashboard/camel-dashboard-openshift-all -n camel-dashboard --create-namespace
```

## Upgrading

### Upgrading from 4.21.x or earlier to 4.22.0

**Important**: Helm does not automatically upgrade CRDs during chart upgrades. Version 4.22.0 updates the Camel Monitor CRDs to those shipped with `camel-monitor-operator` v1.0.0, where `healthPort` and `metricsPort` in the resource status changed from integer to string. Status written by earlier versions contains integers and prevents the new operator from watching existing `CamelMonitor` resources, so it must be reset before upgrading. You must manually apply these CRDs and reset the status before running `helm upgrade`:

```bash
# Update your Helm repository
helm repo update

# Apply the new CRDs manually (from camel-monitor-operator v1.0.0)
kubectl apply -f https://raw.githubusercontent.com/camel-tooling/camel-monitor-operator/v1.0.0/helm/camel-monitor/crds/camel-monitor-crds.yaml

# Reset the status written by earlier versions; the operator repopulates it
kubectl get camelmonitors -A --no-headers -o custom-columns=NS:.metadata.namespace,NAME:.metadata.name | while read -r ns name; do
  kubectl patch camelmonitor "$name" -n "$ns" --subresource=status --type=merge -p '{"status":{"pods":[]}}'
done

# Now upgrade the chart
helm upgrade camel-dashboard-openshift-all camel-dashboard/camel-dashboard-openshift-all -n camel-dashboard
```

**Hawtio Online Console Plugin**: version 0.8.0 is disabled in 4.22.0 because it is not fully compatible with this chart. If you installed it with a previous chart version, the upgrade removes the Hawtio plugin and gateway resources from your cluster. It can be re-enabled with `--set hawtio-online-console-plugin.enabled=true`, but this is not supported until compatibility is restored.

### General Upgrade Procedure

For regular upgrades (when no new CRDs are introduced):

```bash
helm repo update
helm upgrade camel-dashboard-openshift-all camel-dashboard/camel-dashboard-openshift-all -n camel-dashboard
```

### 3. Customizing Installation

You can customize the installation by providing your own values:

```bash
helm install camel-dashboard-openshift-all camel-dashboard/camel-dashboard-openshift-all -n camel-dashboard --create-namespace -f my-values.yaml
```

For more installation configuration on the Camel Dashboard please see the [installation documentation](https://camel-tooling.github.io/camel-dashboard/docs/installation-guide/).


## More Information

- [Camel Dashboard Documentation](https://camel-tooling.github.io/camel-dashboard/)
- [Camel Dashboard Repository](https://github.com/camel-tooling/camel-dashboard)
- [Camel Monitor Operator](https://github.com/camel-tooling/camel-monitor-operator)
- [Camel Dashboard Console](https://github.com/camel-tooling/camel-dashboard-console)
- [Hawtio Console Plugin](https://github.com/hawtio/hawtio-online)
- [Apache Camel](https://camel.apache.org/)