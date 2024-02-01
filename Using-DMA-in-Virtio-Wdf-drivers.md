**(This page is under construction)**

All the operations required for DMA transfer must be implemented via WDF DMA API and not via legacy routines for physical memory manipulation (otherwise the device driver is not compatible with IOMMU and VIRTIO_F_ACCESS_PLATFORM feature). These operations include:
* Allocation of physical memory suitable for DMA transfer
* Obtaining physical/virtual addresses of allocated memory blocks
* Mapping of existing memory (for example buffers of WDF requests) in order to use it for DMA transfers

Virtio-WDF library includes necessary procedures to simplify implementation of DMA transfer between guest driver and virtio PCI device.

Initialization

Clean-up:

Allocation of physical memory suitable for DMA transfer

Contiguous memory blocks

Obtaining physical address 

Sliced memory blocks

Obtaining physical address 

Using virtual memory buffers

Using memory buffers of to WDF output requests

