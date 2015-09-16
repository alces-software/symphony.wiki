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

*When to use a stock image:*

* Minimal customization required, for example installing a few packages via package installation manager, or creating local user accounts. This can be performed via cloudinit or manually once the instance has booted
* Commercial support is available only on the image
* Applications are supplied pre-installed on the stock image

*When to use your own image:*

* More than minimal customization is required, at some point the time taken to perform customization at each instance boot becomes unfeasible
* Apply latest security updates, many stock supplied images are only available at major version releases
* Perform significant application install and configuration manually, specific to a use-case and distribute ready-to-run images
* Create a more minimal image with only the packages required for a particular use-case
* Add additional network devices

*Problems with boot->customize->snapshot method:*
* Disk expansion can create very large images (10GB++)
* Image sys-prep to remove instance personality is difficult
* Cloudinit has already been executed (as part of the original instance boot), and multiple runs are not always supported by upstream cloudinit file distributors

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
