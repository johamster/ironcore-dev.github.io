# Cluster API (CAPI) for IronCore Bare Metal

The [Cluster API (CAPI) for IronCore bare metal](https://github.com/ironcore-dev/cluster-api-provider-ironcore-metal) 
is a project that provides a declarative way to manage bare metal Kubernetes clusters using the Cluster API framework. 
It maps the CAPI concepts to the IronCore's `metal-operator` API types.

The diagram below illustrates the architecture of the Cluster API for IronCore bare metal:

```mermaid
graph TB
    subgraph "cluster.x-k8s.io/v1beta2"
        direction TB
        CAPI_Cluster[Cluster]
        CAPI_MachineDeployment[MachineDeployment]
        CAPI_Machine[Machine]
    end

    subgraph "infrastructure.cluster.x-k8s.io/v1alpha1"
        direction TB
        Metal_Machine[IroncoreMetalMachine]
    end

    subgraph "metal.ironcore.dev/v1alpha1"
        direction TB
        MetalOperator_ServerClaim[ServerClaim]
        MetalOperator_Server[Server]
    end

    CAPI_Cluster -->|creates| CAPI_MachineDeployment
    CAPI_MachineDeployment -->|creates| CAPI_Machine
    CAPI_Machine -->|creates| Metal_Machine
    Metal_Machine -->|creates| MetalOperator_ServerClaim
    MetalOperator_ServerClaim -->|binds| MetalOperator_Server
```

The diagram uses the API versions and resource names in the provider's current source. Earlier Cluster API releases may use `cluster.x-k8s.io/v1beta1`; check the CRD versions served by the installed provider release.

For each `IroncoreMetalMachine`, the provider waits for Cluster API bootstrap data, transforms it into an Ignition configuration in a Secret, and creates a same-named `ServerClaim`. It propagates `spec.image`, `spec.serverSelector`, and `spec.tolerations` to the claim. Once the claim is `Bound`, it sets the infrastructure Machine's provider ID to `metal://<namespace>/<server-claim-name>` and marks the infrastructure as provisioned. Server reservation, boot configuration, and power operations are then handled by `metal-operator` and `boot-operator`.

When `spec.ipamConfig` entries are present, the provider also creates Cluster API `IPAddressClaim` resources and waits for their addresses before creating the `ServerClaim`. The allocated address, prefix, and gateway values are merged into the Ignition metadata.
