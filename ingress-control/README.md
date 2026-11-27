This directory holds an Argo CD app meant to run an ingress controller and an associated cert manager instance.

## Do not sync teragress-ingress-control as it stands

The cluster's cert-manager CRDs are owned by a standalone, newer cert-manager install, not by this chart. The app's `OutOfSync` set is those six CRDs, and syncing would downgrade them cluster-wide to this chart's pinned `v1.12.0`. Drop cert-manager from `Chart.yaml`, or retire the app, before syncing it. Its Application template declares `automated: {}`, so check the live app's sync policy before merging anything under this directory.

## Troubleshooting tips

* You can preview Kubernetes YAML in a variety of ways, for instance via monokle.io's IDE or with `helm template` which can also immediately target upstream public charts like the following:
  * `helm template cert-manager -f values.yaml jetstack/cert-manager --namespace cert-manager --create-namespace --version v1.12.0  > cert-manager.custom.yaml`
  * This can be a slight improvement on trying to preview our stuff in-place as we use a _chart of charts_ to target cert-manager which means the values file may go funny (same with Artifactory)
