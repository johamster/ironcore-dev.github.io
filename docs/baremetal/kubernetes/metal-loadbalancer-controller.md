# Metal Loadbalancer Controller

The [metal-loadbalancer-controller](https://github.com/ironcore-dev/metal-load-balancer-controller) is responsible
for managing the lifecycle of `Services` of type `LoadBalancer` in a Kubernetes cluster running on bare metal servers.
The project consists of two main components: 
- **Controller**: The main component that watches for changes in `Service` resources and manages the lifecycle of load balancers.
- **Speaker**: Is responsible for announcing the load balancer IP address to `metalbond` which acts as a route reflector to the bare metal servers. 

The `metal-loadbalancer-controller` is designed to work in an IPv6 only environment.

## Controller

The controller component has the following responsibilities:
- Watches for changes in `Service` resources of type `LoadBalancer` and copies the `Service`'s IPv6 `ClusterIP` into `Service.status.loadBalancer.ingress`.

The controller does not assign Node pod CIDRs. Optional pod CIDR assignment is implemented by the separate
`cloud-provider-metal` Node reconciler and is controlled by its `--pod-prefix-size` flag. See
[Pod CIDR Assignment](/baremetal/kubernetes/cloud-controller-manager#pod-cidr-assignment) for details.

## Metalbond-Speaker

The speaker is typically deployed as a `DaemonSet` in a bare metal cluster. For each `LoadBalancer` Service, it announces
`Service.spec.clusterIP` as an IPv6 `/128` route to `metalbond`, using the speaker's configured node address as the next hop.
The `--vni`, `--metalbond-server`, and `--node-address` flags configure the announcement.
