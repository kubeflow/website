+++
title = "Installation"
weight = 1
+++

{{% kfp-v2-keywords %}}

As an alternative to deploying Kubeflow Pipelines (KFP) as part of the [Community distribution](/docs/started/installing-kubeflow),
you can also choose to deploy only Kubeflow Pipelines standalone.

You should be familiar with [Kubernetes](https://kubernetes.io/docs/home/),
[kubectl](https://kubernetes.io/docs/reference/kubectl/overview/), and [kustomize](https://kustomize.io/).

> **Note:** The placeholder `{{% pipelines/latest-version %}}` automatically resolves to the latest Kubeflow Pipelines release (e.g., `2.16.1`).
> Users do not need to manually update this value each time a new release is published.

## Deploying Kubeflow Pipelines

### 1. Deploy standalone Kubeflow Pipelines for evaluation

Use the `env/platform-agnostic` overlay to install the container images that match the KFP release.
The `env/dev` overlay uses development images tagged `master` even when you specify a release tag.

> **ARM64 support in KFP 2.18.x:** The ML Metadata (MLMD) server and KFP metadata writer
> images are only available for `linux/amd64`. Use AMD64 worker nodes or, for local testing
> on Apple Silicon, [prepare your kind cluster for AMD64 emulation](#apple-silicon) before running these commands.

```bash
export PIPELINE_VERSION={{% pipelines/latest-version %}}
kubectl apply -k "github.com/kubeflow/pipelines/manifests/kustomize/cluster-scoped-resources?ref=$PIPELINE_VERSION"
kubectl wait --for condition=established --timeout=60s crd/applications.app.k8s.io
kubectl apply -k "github.com/kubeflow/pipelines/manifests/kustomize/env/platform-agnostic?ref=$PIPELINE_VERSION"
```

#### Apple Silicon with Docker Desktop and kind {#apple-silicon}

For KFP 2.18.x, you can try running just the two AMD64 images under emulation on an ARM64 kind cluster.
In [Docker Desktop settings](https://docs.docker.com/desktop/settings-and-maintenance/settings/),
select **Apple Virtualization framework** and enable **Use Rosetta for x86_64/amd64 emulation on Apple Silicon**.
Apply the changes and check that this command prints `x86_64`:

```bash
docker run --rm --platform linux/amd64 alpine:3.23 uname -m
```

Docker and kind nodes have separate image stores. After creating your cluster, pull the AMD64
images and [load them into kind](https://kind.sigs.k8s.io/docs/user/quick-start/#loading-an-image-into-your-cluster).
Set `CLUSTER_NAME` to your kind cluster name and use the same KFP {{% pipelines/latest-version %}} version as in the installation commands.
The [single-platform export](https://docs.docker.com/reference/cli/docker/image/save/) requires Docker API 1.48 or later.

```bash
CLUSTER_NAME=kind
PIPELINE_VERSION={{% pipelines/latest-version %}}
MLMD_IMAGE=gcr.io/tfx-oss-public/ml_metadata_store_server:1.14.0
WRITER_IMAGE=ghcr.io/kubeflow/kfp-metadata-writer:$PIPELINE_VERSION

docker pull --platform linux/amd64 "$MLMD_IMAGE"
docker pull --platform linux/amd64 "$WRITER_IMAGE"
ARCHIVE=$(mktemp)
docker image save --platform linux/amd64 -o "$ARCHIVE" "$MLMD_IMAGE" "$WRITER_IMAGE"
kind load image-archive "$ARCHIVE" --name "$CLUSTER_NAME"
rm "$ARCHIVE"
```

Run the standalone installation commands above. If the pods fail with `exec format error`
even though the Docker check passed, use a cluster with AMD64 nodes.

### 2. Deploy Kubeflow Pipelines as part of the community distribution for production ready environments:

This includes proper RBAC and security settings for multi-tenant enterprise environments.

- [Install just KFP](https://github.com/kubeflow/manifests#kubeflow-pipelines)
- [Reproducible GHA workflow](https://github.com/kubeflow/manifests/blob/master/.github/workflows/pipeline_test.yaml)
- [Install with a single command](https://github.com/kubeflow/manifests#install-with-a-single-command)

### 3. Deploying Kubeflow Pipelines in Kubernetes Native API Mode for non-production experiments:

Kubeflow Pipelines can be deployed in Kubernetes native API mode, which stores pipeline definitions as Kubernetes Custom Resources instead of using external database storage. This mode provides better integration with Kubernetes native tooling and GitOps workflows.

```bash
export PIPELINE_VERSION={{% pipelines/latest-version %}}
kubectl apply -k "github.com/kubeflow/pipelines/manifests/kustomize/cluster-scoped-resources?ref=$PIPELINE_VERSION"
kubectl wait --for condition=established --timeout=60s crd/applications.app.k8s.io
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.18.2/cert-manager.yaml
kubectl wait --for=condition=Ready pod -l app.kubernetes.io/instance=cert-manager -n cert-manager --timeout=300s
kubectl apply -k "github.com/kubeflow/pipelines/manifests/kustomize/env/cert-manager/platform-agnostic-k8s-native?ref=$PIPELINE_VERSION"
# Alternatively, for multi-user environments with multiple teams or users requiring isolation and RBAC controls on who can access which pipelines (still not production-ready like the community distribution), you can use the multi-user Kubernetes native mode (requires Istio to be installed, so we strongly recommend using the community distribution instead):
# kubectl apply -k "github.com/kubeflow/pipelines/manifests/kustomize/env/cert-manager/platform-agnostic-multi-user-k8s-native?ref=$PIPELINE_VERSION"
```

> 💡 **Migration Note**: If you are upgrading from a previous version not deployed in Kubernetes native API mode, consider leveraging the [migration script](https://github.com/kubeflow/pipelines/tree/master/tools/k8s-native) to export all existing pipelines and pipeline versions as Kubernetes manifests which can be applied after upgrading Kubeflow Pipelines.

## Deploying Kubeflow Pipelines with Pod-to-Pod TLS Enabled
Kubeflow Pipelines can be deployed with pod-to-pod TLS enabled. The API server serves over TLS, and all connecting deployments are mounted with CA certificates. This mode provides enhanced security.  Pod-to-pod TLS is available for standalone deployments only; it is not available for multi-user deployments.

Deploy KFP on a KinD cluster with pod-to-pod TLS enabled using the Makefile target [here](https://github.com/kubeflow/pipelines/blob/master/backend/Makefile). The corresponding manifests can be manually accessed [here](https://github.com/kubeflow/pipelines/tree/master/manifests/kustomize/env/cert-manager/platform-agnostic-standalone-tls). 

## Deploying Kubeflow Pipelines with PostgreSQL

PostgreSQL configuration is available only for development and evaluation; it is not supported for production KFP 2.18 deployments. KFP 2.18 still depends on ML Metadata (MLMD), whose PostgreSQL backend has a [known concurrency limitation](https://github.com/kubeflow/pipelines/issues/14353): concurrent first-time metadata type creation can fail runs and leave duplicate metadata type records. Use the default MySQL-backed deployment for production.

For development or evaluation, KFP components and manifests can be configured with PostgreSQL using the `pgx` driver through the `platform-agnostic-postgresql` and `platform-agnostic-multi-user-postgresql` overlays. The available overlays require the execution cache enabled, with proxy and pod-to-pod TLS disabled.

For development and evaluation instructions, see [Database Configuration](/docs/components/pipelines/operator-guides/configure-database/).

## Accessing the Kubeflow Pipelines UI

The Kubeflow Pipelines deployment requires approximately 3 minutes to complete.

### Standalone / non-production

```bash
kubectl port-forward -n kubeflow svc/ml-pipeline-ui 8080:80
```
Open http://localhost:8080 on your browser to see the Kubeflow Pipelines UI.

### Community Distribution
[Port-Forward / LoadBalancer / Ingress](https://github.com/kubeflow/manifests#port-forward)
