# Cloud Controller Manager (Bare Metal)

[Cloud-Controller-Manager](https://kubernetes.io/docs/concepts/architecture/cloud-controller) (CCM) is the bridge
between Kubernetes and a cloud-provider. CCM uses the cloud-provider (IronCore Bare Metal API in this case) API to manage these
resources. The [cloud provider interface](https://github.com/kubernetes/cloud-provider/blob/master/cloud.go)
is implemented in the [`cloud-provider-metal`](https://github.com/ironcore-dev/cloud-provider-metal) repository.
Here is more detail on how these APIs are implemented in the IronCore bare metal cloud-provider for different objects.

The provider implements `InstancesV2` and also runs ServerClaim and Node reconcilers. Its binary is `metal-cloud-controller-manager`, and its cloud-provider name is lowercase `metal`. It does **not** enable the `Instances`, `LoadBalancer`, `Routes`, `Zones`, or `Clusters` cloud-provider interfaces.

The cloud config requires `clusterName`. The `networking.configureNodeAddresses` setting controls address assignment; `networking.ipamKind` optionally selects Cluster API `IPAddress` objects as the address source. Use `--metal-kubeconfig` to access the management cluster and `--metal-namespace` to override its namespace. Without a kubeconfig flag, the provider uses in-cluster credentials and the `NAMESPACE` environment variable.

## Instance Existence and Shutdown

The provider resolves the `ServerClaim` from `node.spec.providerID`. Before a provider ID is assigned, it can match a claim by comparing `node.status.nodeInfo.systemUUID` with the referenced Server's `spec.systemUUID`.

- `InstanceExists` reports whether the Node's `ServerClaim` can be found.
- `InstanceShutdown` reads the referenced Server's `status.powerState` and reports shutdown when it is `Off`.

## Instance Metadata

`InstanceMetadata` provides the following information:

- `ProviderID`: Preserves `node.spec.providerID` when set. Otherwise, it uses `metal://<metal-namespace>/<server-claim-name>`.
- `InstanceType`: Read from the Server's `metal.ironcore.dev/instance-type` label.
- `Zone` and `Region`: Read from the standard `topology.kubernetes.io/zone` and `topology.kubernetes.io/region` labels on the Server.
- `AdditionalLabels`: Contains the Server's labels.

During metadata reconciliation, the provider adds `kubernetes.io/cluster: <clusterName>` to the ServerClaim. It also keeps the claim powered off while the Node has a `metal.ironcore.dev/power-off` annotation with any value; without that annotation, it ensures that a powered-off claim is requested to power on.

### Node Addresses

Address assignment is skipped unless `networking.configureNodeAddresses` is enabled. Without a configured `ipamKind`, the provider first uses `metadata.metal.ironcore.dev/prefix` on the Server, selecting the first usable host IP from that prefix. If that annotation is absent or invalid, it falls back to IPs in the Server's network-interface status.

When `ipamKind` selects Cluster API `IPAddress` resources, the provider retrieves addresses allocated through the ServerClaim's labeled `IPAddressClaim` objects.

## Pod CIDR Assignment

The Node reconciler can assign pod CIDRs to Nodes. This behavior is disabled by default. Set `--pod-prefix-size` to a positive
value to enable it; zero or a negative value disables pod CIDR assignment.

For a Node with an empty `spec.podCIDR`, the reconciler:

1. Resolves the Node's `spec.providerID` to the corresponding `ServerClaim`.
1. Retrieves the claimed `Server` and reads its `metadata.metal.ironcore.dev/prefix` annotation, which specifies the prefix
   assigned to the Server in CIDR notation.
1. Derives a pod prefix with the size configured by `--pod-prefix-size` and validates that it is contained within the Server's prefix.
1. Patches the Node's `spec.podCIDR` and appends the derived pod CIDR to `spec.podCIDRs`.

The reconciler does not overwrite an existing `spec.podCIDR`. If the claimed Server or its prefix annotation is unavailable,
the reconciler leaves the pod CIDR unset.

This behavior belongs to `cloud-provider-metal`, not the metal load-balancer controller.

## Load Balancing for Services of Type LoadBalancer

Load balancing is provided by the separate [metal-loadbalancer-controller](/baremetal/kubernetes/metal-loadbalancer-controller). The `cloud-provider-metal` LoadBalancer interface is disabled, and it does not annotate Services or allocate their ingress IPs.
