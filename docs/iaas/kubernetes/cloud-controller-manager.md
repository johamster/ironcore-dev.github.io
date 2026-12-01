# Cloud Controller Manager (IaaS)

[Cloud-Controller-Manager](https://kubernetes.io/docs/concepts/architecture/cloud-controller) (CCM) is the bridge 
between Kubernetes and a cloud-provider. CCM is responsible for managing cloud-specific infrastructure resources such 
as `Routes`, `LoadBalancer` and `Instances`. CCM uses the cloud-provider (IronCore in this case) APIs to manage these 
resources. The [cloud provider interface](https://github.com/kubernetes/cloud-provider/blob/master/cloud.go)
is implemented in the [`cloud-provider-ironcore`](https://github.com/ironcore-dev/cloud-provider-ironcore) repository.
Here is more detail on how these APIs are implemented in the IronCore IaaS cloud-provider for different objects.

## Node Lifecycle

The Node Controller within the CCM ensures that the Kubernetes cluster has an up-to-date view of the available `Nodes` 
and their status, by interacting with cloud-provider's API. This allows Kubernetes to manage workloads effectively and 
leverage cloud provider resources. 

Below is the detailed explanation on how APIs are implemented by `cloud-provider-ironcore` for `Node` instance.

### Instance Exists

- The `InstanceExists` method checks for the node existence. A Machine object from IronCore represents the Node instance.

### Instance Shutdown

- The `InstanceShutdown` method checks if the node instance is in shutdown state.

### Instance Metadata

The `InstanceMetadata` method returns metadata of a node instance, which includes:

- `ProviderID`: Preserves `node.spec.providerID` when it is already set. Otherwise, the provider ID is `ironcore://<ironcore-namespace>/<machine-name>`; the provider name is lowercase `ironcore`.
- `InstanceType`: Set to the name of the Machine's referenced `MachineClass`.
- `NodeAddresses`: NetworkInterface status IPs become `InternalIP` addresses, and a NetworkInterface `VirtualIP` becomes an `ExternalIP` address.
- `Zone`: Read from the referenced MachinePool's `topology.ironcore.dev/zone` label. If that label is absent, the MachinePool name is used as a fallback.
- `Region`: Read from the MachinePool's `topology.ironcore.dev/region` label, when present.


## Load Balancing for Services of Type LoadBalancer

A LoadBalancer service allows external access to Kubernetes services within a cluster, ensuring traffic is distributed
effectively. Within the CCM there is a controller that listens for Service objects of type LoadBalancer. It then
interacts with cloud provider specific APIs to provision, configure, and manage the load balancer. Below is the detailed
explanation on how APIs are implemented in IronCore cloud-provider.

### GetLoadBalancerName

- `GetLoadBalancerName` first preserves an existing legacy name of the form `<cluster-name>-<service-name>-<first-service-uid-segment>` when that LoadBalancer exists.
- Otherwise, the name is the Service UID with all hyphens removed. Service annotations record the cluster name and the Service name, namespace, and UID.

### Ensure LoadBalancer

- `EnsureLoadBalancer` resolves the name using the legacy-compatible rules above and applies the IronCore `LoadBalancer` with the Service's ports, protocols, IP families, and the Network reference from the cloud configuration.
- With `--use-nic-selector=true` (the default), the LoadBalancer selects NetworkInterfaces carrying the `kubernetes.io/cluster: <cluster-name>` label. IronCore reconciles the routing; the CCM does not create a `LoadBalancerRouting` in this mode.
- With `--use-nic-selector=false`, the CCM applies and maintains a `LoadBalancerRouting` containing the IP addresses of the Nodes' NetworkInterfaces in the configured Network.
- IronCore supports `Public` and `Internal` load balancers. Setting the `service.beta.kubernetes.io/ironcore-load-balancer-internal: "true"` annotation selects `Internal`; otherwise the type is `Public`. Changing an existing LoadBalancer's type causes the CCM to replace it.
- An internal LoadBalancer requires `prefixName` in the cloud configuration. The CCM requests an IP from an ephemeral Prefix whose parent is that configured Prefix.
- The returned Service ingress status is populated from the IronCore LoadBalancer's `status.ips` after the required addresses have been allocated.

### Update LoadBalancer

- `UpdateLoadBalancer` resolves the LoadBalancer using the same legacy-compatible naming rules.
- When NIC-selector mode is disabled, it updates the `LoadBalancerRouting` destinations from the current Nodes.
- In NIC-selector mode, destination routing is delegated to IronCore and the CCM does not update a `LoadBalancerRouting`.


### Delete LoadBalancer

- `EnsureLoadBalancerDeleted` resolves the same name, deletes the LoadBalancer, and waits for deletion. An already-missing LoadBalancer is treated as successfully deleted.
- The managed `LoadBalancerRouting` has the LoadBalancer as its owner and is garbage-collected with it when explicit routing is used.

## Managing Routes

The Route Controller within the CCM is specifically tasked with creating and maintaining network routes within the cloud
provider's infrastructure to enable pods on different nodes to communicate. IronCore cloud-provider implements below 
interfaces to ensure this functionality.

### Creating Routes

- The create route method retrieves the Machine object corresponding to the target node name.
- It iterates over all target node addresses and identifies the matching NetworkInterface using internal IPs.
- If a matching NetworkInterface is found, it proceeds with finding the prefix. If a prefix already exists, the route is already present.
- If the prefix is not found, it adds it to the NetworkInterface specification.

### Deleting Routes

- The delete route method retrieves the Machine object corresponding to the target node name.
- It iterates over all target node addresses and identifies the matching NetworkInterface using internal IPs.
- If a matching NetworkInterface is found, it attempts to remove the prefix.
- It checks for the prefix in the NetworkInterface spec and removes it if present.

### Listing Routes

- The list route method retrieves all NetworkInterfaces matching the given namespace, network, and cluster label.
- It iterates over each NetworkInterface and compiles route information based on its prefixes.
- It also verifies that the NetworkInterface is associated with a Machine reference and retrieves node addresses based on the Machine reference name.
- Based on all the collected information (Name, DestinationCIDR, TargetNode, TargetNodeAddresses), the Route list is returned.
