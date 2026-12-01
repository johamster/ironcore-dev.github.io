# Getting Started with Infrastructure as a Service

This section provides a comprehensive guide to getting started with IronCore's Infrastructure as a Service (IaaS) layer. 
It covers the prerequisites, local setup, and how to create and manage resources such as virtual machines, storage, 
and networking.

Before you use IronCore IaaS, make yourself familiar with the core concepts of IronCore as described in the
[architecture overview section](/iaas/architecture/).

## Local Setup

The fastest way to get started with IronCore IaaS is to run it locally inside a `kind` cluster. Therefore, you can use
[`ironcore-in-a-box`](https://github.com/ironcore-dev/ironcore-in-a-box) which is a project tailored to run IronCore IaaS locally. 

![ironcore-in-a-box](/ironcore-in-a-box.png)

### Prerequisites

- curl
- make 
- go
- docker (recommended) or podman

On Linux, the following kernel options must also be enabled, at least as modules (`=m`):

- `CONFIG_LWTUNNEL`
- `CONFIG_LWTUNNEL_BPF`
- `CONFIG_IPV6_TUNNEL`

Most modern Linux distributions enable these options by default. Minimal installations and the default WSL2 kernel may require a custom kernel or module loading.

### Installation

To do that clone the `ironcore-in-a-box` repository and run the provided script:

```shell
git clone https://github.com/ironcore-dev/ironcore-in-a-box.git
```

To start the IronCore stack you simply run:

```shell
make up
```

Inside the `ironcore-in-a-box` directory. This will create a `kind` cluster and deploy the IronCore IaaS stack. By default, storage is not deployed. To include Ceph storage and enable IronCore volumes, use:

```shell
make up-storage
```

The storage-enabled setup creates a loop device on the host running the kind container. Follow the project's storage cleanup instructions when removing the environment.

For Linux users with the required kernel options enabled, everything should work out of the box. Please consult the project [README](https://github.com/ironcore-dev/ironcore-in-a-box/blob/main/README.md)
for more details on how to run the stack on macOS or Windows.

### Usage

Once all IronCore components are up and running, you can start using the IaaS layer. The `ironcore-in-a-box` project provides a
comprehensive example on how to create a Machine and all necessary resources to run a virtual machine [here](https://github.com/ironcore-dev/ironcore-in-a-box/blob/main/examples/machine/machine.yaml).

```shell
kubectl apply -f https://raw.githubusercontent.com/ironcore-dev/ironcore-in-a-box/refs/heads/main/examples/machine/machine.yaml
```

More examples can be found in the [Usage Guides](/iaas/usage-guides/) section, which provides detailed instructions on 
how to create and manage various resources.
