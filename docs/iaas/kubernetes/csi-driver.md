# Container Storage Interface (CSI) Driver

The [Container Storage Interface (CSI)](https://kubernetes.io/docs/concepts/storage/volumes/#csi) driver is a standardized 
way for Kubernetes to interact with storage systems. The IronCore CSI driver enables Kubernetes to manage IronCore 
volumes as Persistent Volumes (PVs) and Persistent Volume Claims (PVCs). The driver implements the 
[CSI specification](https://github.com/container-storage-interface/spec/blob/master/spec.md) to provide storage 
management capabilities.

## IronCore CSI Driver Integration

The [IronCore CSI Driver](https://github.com/ironcore-dev/ironcore-csi-driver) is implemented as a Kubernetes storage 
plugin that bridges the gap between Kubernetes storage management and IronCore's `storage` resource types. 

The core components of the IronCore CSI driver include:

- **CSI Controller Plugin**: Runs as a StatefulSet in the Kubernetes cluster and handles volume provisioning, deletion, attachment, snapshots, and controller-side expansion
- **CSI Node Plugin**: Runs as a DaemonSet on each Kubernetes node and manages volume staging, mounting, unmounting, and filesystem expansion

## `StorageClass` Configuration

The CSI driver supports various storage class parameters for customizing volume provisioning:

- **`parameters.type`**: Specifies the name of the IronCore `VolumeClass` used to create the volume.
- **`allowVolumeExpansion`**: Allows Kubernetes to request expansion when set to `true`. The referenced `VolumeClass` must also have its `resizePolicy` set to `ExpandOnly`.

### Volume Management

The CSI driver integrates with IronCore's `storage` API to provide:

- Dynamic provisioning of volumes based on PVC specifications
- Volume attachment and detachment operations
- Volume resizing capabilities

### Node Integration

On each Kubernetes node, the CSI driver:

- Formats and mounts attached devices at the staging path
- Bind-mounts staged volumes into workload target paths
- Unmounts workload and staging paths and removes their directories
- Expands the filesystem after controller-side volume expansion

## Volume Lifecycle Management

The CSI driver manages the complete lifecycle of volumes in Kubernetes, from creation to deletion. Here's a detailed 
explanation of how the APIs are implemented in the IronCore CSI driver for different volume operations.

### Volume Creation

- The `CreateVolume` method is called when a new PersistentVolumeClaim is created
- Validates the storage class parameters and volume capabilities
- Creates a new Volume object in IronCore with specified parameters
- Sets up the volume with the appropriate size, access mode, and other configurations
- Returns a unique volume ID that will be used to identify the volume in later operations

### Volume Deletion

- The `DeleteVolume` method is called when a PersistentVolume is deleted
- Deletes the IronCore `Volume` named by the CSI volume ID
- Treats an already-missing `Volume` as successfully deleted, making the operation idempotent
- Returns an error for other deletion failures

## Node Operations

The CSI driver runs as a node plugin on each Kubernetes node to handle volume mounting and unmounting operations.

### Volume Staging and Publishing

- `NodeStageVolume` locates the device using the `deviceName` returned during controller publication, then formats it if necessary and mounts it at the staging path with the requested filesystem and mount options.
- `NodePublishVolume` creates the workload target path if needed and bind-mounts the staged path there. Read-only and other requested mount options are applied.

### Volume Unpublishing and Unstaging

- `NodeUnpublishVolume` unmounts the workload target path if it is still mounted and removes that directory. It does not detach the IronCore volume from the machine.
- `NodeUnstageVolume` separately unmounts the staging path and removes that directory.
- Controller detachment is performed by `ControllerUnpublishVolume`, not by either node operation.

## Controller Operations

The CSI driver also runs as a controller plugin to manage volume provisioning and attachment.

### Volume Attachment

- `ControllerPublishVolume` resolves the CSI node ID to the same-named IronCore `Machine`.
- It adds a volume attachment named `<volume-id>-attachment` to `Machine.spec.volumes` if that attachment is not already present.
- After validating the attachment and device, it returns the `deviceName` in the CSI publish context. The node plugin uses this value as the device path for staging.

### Volume Detachment

- `ControllerUnpublishVolume` removes the `<volume-id>-attachment` entry from the same-named Machine's `spec.volumes` if it is present.
- The operation succeeds without changing a Machine when the corresponding Kubernetes Node no longer exists.
- Node unpublishing and unstaging handle only local mounts; they do not perform this Machine update.

## Volume Expansion

The CSI driver supports expansion when allowed by the `StorageClass` and the referenced `VolumeClass` has `resizePolicy: ExpandOnly`. Expansion is performed in two CSI stages:

- `ControllerExpandVolume` validates that the requested size is not smaller than the current size, patches the IronCore `Volume` storage request, and responds with `nodeExpansionRequired: true`.
- `NodeExpandVolume` then resizes the filesystem on the node and returns the resulting device capacity.

The controller response requires node-side expansion, so controller expansion alone does not complete filesystem resizing. Whether expansion can be performed without workload disruption also depends on the volume runtime, filesystem, and workload; the CSI driver does not guarantee downtime-free expansion.
