# Overview

The bare metal management architecture is described in the diagram below. It consists of two main concepts: out-of-band 
server management and in-band server boot automation.

![Bare Metal Management Architecture](/metal-management-overview.png)

## Out-of-Band Automation

The out-of-band automation is responsible for the initial provisioning of bare metal servers. Here the main component
is the `metal-operator`, which is responsible for managing the lifecycle of bare metal server. In the out-of-band
network, BMCs (Baseboard Management Controllers) are assigned IP addresses (via FeDHCP) and are then reachable
via the `metal-operator`. The `metal-operator` can then perform actions like [discovering](/baremetal/architecture/discovery)
and [provisioning](/baremetal/architecture/provisioning) servers. In v0.7.x it also handled the [maintenance](/baremetal/architecture/maintenance)
workflow. Starting with v0.8.0, BMC user management, BIOS/BMC settings, firmware updates, and `ServerMaintenance` workflows were removed from `metal-operator`; these day-2 operations must be handled by external tooling such as [`metal-maintenance-operator`](https://github.com/ironcore-dev/metal-maintenance-operator).

## In-Band Automation

On the in-band network, the `boot-operator` is responsible for serving server boot images and Ignition files to the
bare metal servers. It does so by offering an HTTP server endpoint that serves the boot images and Ignition files
and is presented to the bare metal servers via DHCP. 
