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

The method used to build OpenStack ready images uses the popular virtualization API *libvirt* to build instances ready for OpenStack. Several methods of building OpenStack images are available, including: 
* Crafting images through Libvirt etc
* Booting publically available Cloud images
  * [CentOS7 cloud images](http://cloud.centos.org/centos/7/images/)
  * [CentOS6 cloud images](http://cloud.centos.org/centos/6/images/)
  * [Ubuntu 14 cloud images](http://uec-images.ubuntu.com/releases/14.04/release/)
  * [Fedora 22 cloud images](https://getfedora.org/en/cloud/download/)
 
Whilst it is possible to create customized bootable OpenStack images using the readily available Cloud images together with the OpenStack *Snapshot* capability, our guide uses the Libvirt/KVM method of crafting images. 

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
The following guide details the steps required to launch an instance using OpenStack Nova: 
* [Launching OpenStack Instances](https://github.com/alces-software/symphony/wiki/TUTORIAL:-Launching-OpenStack-Images) 

##Accessing instance
###Access via CLI
With a Floating IP now assigned to the instance, logging in requires using the default image username created when building the image in libvirt, together with the keypair file created using Keystone from the cluster login/router node from the cluster login/router node, e.g.: 
***
`$ ssh -i /path/to/keypair.pem username@FLOATING_IP`
***

###Access via Horizon
Access to the instance can be gained through the Console tab of the instance page using the username and password created in the OpenStack image creation step. 

Once logged into the instance either via CLI or console access, we can verify our previous application installation e.g.
***
`$ module load apps/memtester`

`$ memtester 4096 4`
***
