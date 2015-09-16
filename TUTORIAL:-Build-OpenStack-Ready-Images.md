#Contents  
Stage | Guide
:---: | ---
[[images/Prerequisites.png]] | 1. [Prerequisites](#prerequisites)
[[images/BuildingImages.png]] | 2. [Building OpenStack Ready Images](#building-openstack-ready-images)
[[images/UploadGlance.png]] | 3. [Upload to OpenStack Glance](#upload-to-openstack-glance)
[[images/CreatingInstance.png]] | 4. [Creating an instance](#creating-an-instance)

#Prerequisites

1. [OpenStack Environment Access](https://github.com/alces-software/symphony/wiki/TUTORIAL%3A-OpenStack-Environment-Access)
2. [OpenStack User Networking Setup](https://github.com/alces-software/symphony/wiki/TUTORIAL%3A-OpenStack-User-Networking-Setup)
3. [Libvirt host](https://github.com/alces-software/symphony/wiki/TUTORIAL%3A-Build-Libvirt-Host)
 
#Building OpenStack Ready Images

OpenStack stores virtual machine images into the *Glance* image store, with a number of disk and container formats available including: 

| Disk formats | Container formats |
| :---: | :---: |
| `raw` | `bare` |
| `vhd` | `ovf` |
| `vmdk` | `aki` |
| `iso` | `ari` |
| `qcow2` | `ami` |
| `aki` | `ova` |
| `ari` |  |
| `ami` |  |

The following guide will provide an OpenStack ready image using the `QCOW2` disk format.

The method used to build OpenStack ready images uses the virtualization API *libvirt* to build instances ready for OpenStack. Several methods of building OpenStack images are available, including: 
* Crafting images through Libvirt etc
* Booting publically available Cloud images
  * [CentOS7 cloud images](http://cloud.centos.org/centos/7/images/)
  * [CentOS6 cloud images](http://cloud.centos.org/centos/6/images/)
  * [Ubuntu 14 cloud images](http://uec-images.ubuntu.com/releases/14.04/release/)
  * [Fedora 22 cloud images](https://getfedora.org/en/cloud/download/)
 
Whilst it is possible to create customized bootable OpenStack images using the readily available Cloud images together with the OpenStack *Snapshot* capability, our guide uses the Libvirt/KVM method of crafting images. 
We choose the Libvirt method of installation and customization for: 

* Use of the Alces Clusterware tools and application installations
  * Once an image has been prepared with Clusterware, we can then use `cloud-init` to install application modules on creation
* Additional tools available through `libguestfs-tools` to assist with image creation
  * `virt-sysprep` to remove all unique information stored on the OS e.g. interface MAC addresses, SSH keys, bash history
  * `virt-sparsify` to reduce the overall image size, allowing easier distribution and reducing footprint in Glance

##Preparing Cloud ready images using libvirt
We have included a number of demonstration OpenStack ready images together with application installs using the libvirt host, including: 

1. [CentOS6 OpenStack image](https://github.com/alces-software/symphony/wiki/TUTORIAL:-OpenStack-Ready-Image-CentOS6)
2. [CentOS7 OpenStack image](https://github.com/alces-software/symphony/wiki/TUTORIAL:-OpenStack-Ready-Image-CentOS7)

##Image prepartion
The following guide details the steps required to prepare an image for use with OpenStack: 
* [Libvirt image preparation](https://github.com/alces-software/symphony/wiki/TUTORIAL:-Libvirt-Image-Preparation)

#Upload to OpenStack Glance
The following guide details the steps required to upload an image to OpenStack Glance: 
* [Uploading OpenStack images](https://github.com/alces-software/symphony/wiki/TUTORIAL:-Uploading-OpenStack-Images)

#Creating an instance
The following guide details the steps required to launch and access an instance using OpenStack Nova: 
* [Launching OpenStack Instances](https://github.com/alces-software/symphony/wiki/TUTORIAL:-Launching-OpenStack-Instances) 
