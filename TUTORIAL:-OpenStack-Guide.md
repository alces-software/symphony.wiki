#OpenStack Guide
The following is an end-to-end guide to creating appropriate OpenStack networks, building an OpenStack ready image with customisations, creating a compute instance, running a basic job and storing output results in a block storage volume/object storage container. 

#OpenStack Overview
OpenStack is a collection of open-source tools, which when combined together form a private cloud - similar to the Amazon EC2 service, consisting of many components including data storage, compute resource scheduling, identity, system management and powerful networking tools. 

#OpenStack as a Research Environment
OpenStack cab serve as a platform for a research environment, where traditional HPC computing does not fulfil the requirements of researchers - providing on-demand provisioning and access to compute, storage and networking resource. 

OpenStack has been widely adopted by the community to meet their high performance compute needs, including NASA and CERN. 

#Symphony Appliances and OpenStack
The symphony appliances provides a stable platform and architecture from which to base your open stack learning experience. The VPN protected secure public network allows easy access to the platform without any site specific access boundaries, and, by standardising upon common research computing methodolgies; skills learnt using one symphony-openstack platform are easily transfereable to another deployment in another environment.

#What you will learn
* Reusable virtual machine creation skills using Libvirt
* OpenStack and general cloud-platform usage skills
* Creating and customising compute instances
* Interacting with storage volumes
* Deploying demonstration environments

#Main topics - The Symphony OpenStack environment
* Alces Symphony OpenStack environment
  * General architecture
  * User networking capabilities and setup
* Creating virtual machine images
  * Enabling images for Cloud-use
  * Customising images with application installs
* Creating and interacting with instances in an OpenStack environment
  * Creating basic instances
  * Deploying demonstration environments

#Exercises 
1. **OpenStack Overview**
  * [DMZ Network](https://github.com/alces-software/symphony/wiki/OVERVIEW%3A-DMZ-Network)
  * [OpenStack Storage](https://github.com/alces-software/symphony/wiki/OVERVIEW%3A-OpenStack-Storage)
2. **Environment Setup**
  * [OpenStack Environment Access](https://github.com/alces-software/symphony/wiki/TUTORIAL%3A-OpenStack-Environment-Access)
  * [OpenStack User Networking](https://github.com/alces-software/symphony/wiki/TUTORIAL%3A-OpenStack-User-Networking)
  * [Creating a Libvirt Host](https://github.com/alces-software/symphony/wiki/TUTORIAL%3A-Build-Libvirt-Host)
  * [Uploading images](https://github.com/alces-software/symphony/wiki/TUTORIAL%3A-Uploading-OpenStack-Images)
3. **Content**
  * [Building OpenStack Ready Images](https://github.com/alces-software/symphony/wiki/TUTORIAL%3A-Build-OpenStack-Ready-Images)
  * [Customising images at boot with Cloudinit](https://github.com/alces-software/symphony/wiki/TUTORIAL%3A-Customising-Images-At-Boot-With-Cloudinit)
  * [Block storage with OpenStack](https://github.com/alces-software/symphony/wiki/TUTORIAL%3A-Block-Storage-With-OpenStack)
  * [Object Storage with OpenStack](https://github.com/alces-software/symphony/wiki/TUTORIAL%3A-Object-Storage-With-OpenStack)
4. **Demonstration environments**
  * [OpenStack Use Cases: Deploying a demonstration Lustre cluster](https://github.com/alces-software/symphony/wiki/TUTORIAL:-OpenStack-Use-Cases-Create-A-Demonstration-Lustre-Cluster)
  * [OpenStack Use Cases: Deploying an example GridEngine environment](https://github.com/alces-software/symphony/wiki/TUTORIAL:-OpenStack-Use-Cases-Create-A-Demonstration-GridEngine-Environment)

#Lessons learnt
Following the above lessons will provide the basic skills required to interact and make use of the available resources on an OpenStack cloud, skills which are transferrable to most cloud-based providers including EC2, Azure, Google etc.

The tutorials should be provide base experience in using 

* Understanding of basic OpenStack features (compute engine, image service, networking)
* User networking features
* Creating virtual machine images ready for cloud-use
* Customising virtual machine images
* Deploying a Lustre parallel filesystem 
