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

##Requirements
The method used to build OpenStack ready images uses the popular virtualization API *libvirt* to build instances ready for OpenStack. 

A suitable virtual machine build instance is required to perform the libvirt installation - a virtual machine on a laptop, public cloud etc is sufficient. 

If no access is available to public or private Cloud services - images can be built using a local workstation and the popular software package *VirtualBox* together with *Vagrant*.

###CentOS-7.x virtual build machine
The following packages are required to begin building the OpenStack image: 
```
sudo yum groupinstall -y 'Virtualization Tools'
sudo yum install -y libguestfs libguestfs-tools virt-manager libvirt
shutdown -r now # restart VM to start using libvirt
```

###CentOS-6.6 virtual build machine
The following packages are required to begin building the OpenStack image: 
```
sudo yum groupinstall -y 'virtualization'
sudo yum install -y libguestfs libguestfs-tools virt-manager libvirt
shutdown -r now # restart VM to start using libvirt
```

##Preparing Cloud ready images using libvirt
Once the libvirt installation is complete, we can begin preparing the image for customization - our guide will demonstrate the creation of several popular flavors of Linux distributions ready for use with your OpenStack environment. 

###CentOS-7.x
####Preparing in libvirt
To prepare a CentOS-7.x image, we will install from public mirrors, using default known-working virsh settings
To begin the installation process, run:
```
virt-install --connect=qemu:///system \
	--network=bridge:virbr0 \
	--name=centos7.1 \
	--disk path=/var/lib/libvirt/images/centos7.1.qcow2,format=qcow2,size=10,cache=none \
	--ram 1024 # adjust if more memory available \
	--vcpus 1 \
	--check-cpu \ 
	--accelerate \
	--os-type linux \
	--location=http://mirror.i3d.net/pub/centos7/os/x86_64/ \
	--nographics \
	--extra-args="console=tty0 console=ttyS0,115200 serial rd_NO_PLYMOUTH" 
```

Follow the installation procedure using text mode, our default reccomended settings are: 

| Option | Recommended setting |
| --- | --- |
| 1. Language settings | Users preference |
| 2. Timezone settings | Users preference |
| 3. Software selection | `Compute node` |
| 4. Installation source | `Network` (default) |
| 5. Network settings | Default settings |
| 6. Install destination | `Use all free space` + `LVM partition` |
| 7. Kdump | `Enable kdump` |
| 8. Create user | `No user will be created` |
| 9. Root password | Enter random password - save for later use |

####Post-installation
Once installation is complete, the console will provide a login prompt - log in using either the `root` account or the previously made user account and set password. 

#####Configuration tasks
######Install required packages
To prepare the image for use in a Cloud environment, we will need to install several packages: 
```
yum install -y cloud-init cloud-utils cloud-utils-growpart
```

######Enable growpart
During the libvirt installation process, we created a QCOW2 disk file with 10GB allocated. To enable automatic resizing of the root partition when using OpenStack Nova *flavors* with a lower or higher ephemeral disk size, we need to adjust the `/etc/cloud/cloud.cfg` configuration file. Append the following to the `/etc/cloud/cloud.cfg` to use the `cloud-init growpart` utility: 
```
growpart:
  mode: auto
  devices: ['/']
  ignore_growroot_disabled: false
``` 
 
#####Image customisation
Once the appropriate configuration tasks have been completed - any customisations to the image can be performed including package and application installations or data transfers and storage of datasets for later use by fellow researchers. 

######Clusterware application installation

Alces provide free use of the Clusterware set of Linux tools for installation of applications using our [Gridware](https://github.com/alces-software/packager-base] project, hosting hundreds of Linux _module_ files ready for use. To get started using the Alces Clusterware tools and install an application, run the following: 
```
export alces_OS=el7
curl -L "https://raw.githubusercontent.com/alces-software/clusterware/master/scripts/bootstrap" | /bin/bash
bash -l #reload shell
alces facility install stack https://github.com/alces-software/clusterware-stack
bash -l #reload shell
alces facility install packager https://github.com/alces-software/clusterware-packager
alces pa update # update packages from external github repo
alces pa list # view available packages
alces pa inst apps/memtester/4.3.0 # install the memtester application 
```

Once the installation is complete, verify successful installation of your application - for example: 

```
module load apps/memtester
memtester 4096 4
```

###CentOS-6.6
####Preparing in libvirt
To prepare a CentOS-6.6 image, we will install from public mirrors, using default known-working virsh settings
To begin the installation process, run:
```
virt-install --connect=qemu:///system \
	--network=bridge:virbr0 \
	--extra-args="console=tty0 console=ttyS0,115200 serial rd_NO_PLYMOUTH" \
	--name=centos6.6 \
	--disk path=/var/lib/libvirt/images/centos6.6.qcow2,format=qcow2,size=10,cache=none \
	--ram 1024 # increase if more memory available  \
	--vcpus 1 \
	--check-cpu \
	--accelerate \
	--os-type linux \
	--location=http://mirror.i3d.net/pub/centos/6/os/x86_64/ \
	--nographics
```

Follow the installation procedure using text mode, our default reccomended settings are: 

| Option | Recommended setting |
| --- | :---: |
| Choose a language | User preference |
| Configure TCP/IP | Defaults |
| Use text/VNC | `Use text-mode` |
| Disk reinitialization | `Re-initialize all` |
| Time zone selection | User preference |
| Root password | User preference |
| Partitioning type | `Use entire drive` |

####Post-installation
Once installation is complete, the console will provide a login prompt - log in using the `root` account with the previously set password. 

#####Configuration tasks
######Install required packages
To prepare the image for use in a Cloud environment, we will need to install several packages: 
```
yum install -y cloud-init git parted 
```

######Configure console
CentOS-6.X images require a change to the `/boot/grub/menu.lst` file to enable console access through the Horizon GUI. Append the following to the `kernel` line:
```
console=tty0 console=ttyS0,115200n8
```

######Enable growpart
During the libvirt installation process, we created a QCOW2 disk file with 10GB allocated. 
To enable automatic resizing of the root partition when using OpenStack Nova *flavors* with a lower or higher ephemeral disk size, we need to adjust the `/etc/cloud/cloud.cfg` configuration file. Append the following to the `/etc/cloud/cloud.cfg` to use the `cloud-init growpart` utility: 
```
growpart:
  mode: auto
  devices: ['/']
  ignore_growroot_disabled: false
``` 
 
#####Image customisation
Once the appropriate configuration tasks have been completed - any customisations to the image can be performed including package and application installations or data transfers and storage of datasets for later use by fellow researchers. 

######Clusterware application installation

Alces provide free use of the Clusterware set of Linux tools for installation of applications using our [Gridware](https://github.com/alces-software/packager-base] project, hosting hundreds of Linux _module_ files ready for use. To get started using the Alces Clusterware tools and install an application, run the following: 
```
export alces_OS=el6
curl -L "https://raw.githubusercontent.com/alces-software/clusterware/master/scripts/bootstrap" | /bin/bash
bash -l #reload shell
alces facility install stack https://github.com/alces-software/clusterware-stack
bash -l #reload shell
alces facility install packager https://github.com/alces-software/clusterware-packager
alces pa update # update packages from external github repo
alces pa list # view available packages
alces pa inst apps/memtester/4.3.0 # install the memtester application 
```

Once the installation is complete, verify successful installation of your application - for example: 

```
module load apps/memtester
memtester 4096 4
```
##Image prepartion
Once the above tasks have been performed for your chosen OS distribution, the image will need to be prepared for upload to the private Cloud of choice. From the build machine, prepare the image with the following steps: 
```
virt-sysprep -d IMAGE_NAME # e.g. centos7.1
virt-sparsify --compress --format qcow2 /path/to/existing/image.qcow2 /path/to/final/image.qcow2
```

The above steps will clean the image and prepare for the next user, removing any temporary files. After the image has been prepared, we then reduce the image size by "sparsifying" the image. 

###Post preparation
Once the above tasks have completed, the image will need to be moved to an appropriate location for upload to the OpenStack Glance image registry. 
Our recommended methods include:
* __Upload via CLI:__ Transfer to OpenStack login node via `scp`
* __Upload via Horizon:__ Transfer to workstation used to access Horizon via `scp`

##Upload to OpenStack Glance
Now that our image has been prepared for use with the private Cloud - we can upload it to the OpenStack Glance image registry. 

This guide assumes appropriate access has been granted to either the OpenStack Horizon dashboard or a suitable host via SSH. 

###Upload via command line
SSH to the login node of the OpenStack environment using the provided credentials, and source the appropriate OpenStack RC file to begin using OpenStack services (e.g. `. OpenStackRC.sh`. 
If no RC file is available, please contact your system administrator for assistance with obtaining the appropraite OpenStack RC file. 

Using the `scp` function, we have uploaded our previously created image to our home directory, located at `/users/<username>/centos7.1.qcow2`

To upload the image to the Glance image registry, run the following: 
```
glance image-create \
--name centos7.1 \
--file /users/<username>/centos7.1.qcow2 \
--container-format bare \
--disk-format qcow2 \
--min-disk 8 \
--min-ram 1024 \
--property architecture=x86_64 \
--property os_distro=centos \
--property os_version=7.1 \
--progress
```

The `glance image-create` tool allows us to set many different variables when creating or modifying an image: 

| Option | Purpose |
| :---: | --- |
| `--name` | The image name stored in the Glance registry |
| `--file` | The location of the image file. Use `--location URL` to create an image from a web URL |
| `--container-format` | Specify a container format, used for specialist container types e.g. EC2 `ami` |
| `--disk-format` | The disk format of the image file, our demo uses the `QCOW2` disk format |
| `--min-disk` | The minimum disk space required to boot the image. We recommend setting at least 8GB, although some distributions can use boot with considerably less. |
| `--min-ram` | The minimum memory required to boot and run the image. We recommend at least 512MB. |
| `--property` | The property option is used to provide metadata stored in the Glance image registry and helps to provide users with additional information about the image. |

Once the image upload has completed, we can check the status and verify successful upload, ready for use via the `glance image-list` command. 

###Upload via Horizon
Once logged into the OpenStack Horizon interface, navigate to the `Compute->Images` page - a list of currently available images will be shown. To begin uploading the new image, press the Create Image button. 
To upload our previously made image, use the following options: 

| Option | Reccomended setting |
| --- | :---: |
| Name | User preference |
| Description | Enter a brief description of the image along with any customizations made to the image |
| Image source | `Image location` can be used to upload from a web URL, `Image file` can be used to upload from local machine |
| Image file/location | Choose the location of the QCOW2 file |
| Format | `QCOW2 - QEMU Emulator` |
| Architecture | `X86_64` |
| Minimum Disk (GB) | `8` |
| Minimum RAM (MB) | `1024` |

The image will appear in the Glance image list once successfully uploaded. 

##Creating an instance
Once the image has succesfully been uploaded for Glance and marked ready for use, we can create our first instance using the new image. There are several methods available for creating a new instance in an OpenStack environment, including GUI and command-line. 

This guide assumes the appropriate OpenStack network features have previously been [set up](https://github.com/alces-software/symphony/wiki/link.md) together with appropriate [environment access](https://github.com/alces-software/symphony/wiki/link), to summarise - the following will need to be setup in order to create and run an instance:
* __VPN__ VPN access to the public DMZ network
* __Neutron__ Network with appropriate subnet
* __Neutron__ Router to connect to `public` network
* __Neutron__ Floating IP allocations
* __Neutron__ Security group enabling SSH access *(optional)*

###Creating an instance via CLI 
SSH to the login node of the OpenStack environment using the provided credentials, and source the appropriate OpenStack RC file to begin using OpenStack services (e.g. `. OpenStackRC.sh`. 
If no RC file is available, please contact your system administrator for assistance with obtaining the appropraite OpenStack RC file. 

Once appropriate OpenStack networking features have been set up, we can create a simple instance using our previously made image with the following: 
```
nova boot VM-NAME \
--flavor 1
--image IMAGE_NAME # use previously created Glance image name \
--key-name KeystoneKeyPair appropriate keypair previously created \
--nic net-id=NETWORKID # use the unique network ID through neutron net-list\
--security-groups SECGROUP1,SECGROUP2 # security groups required
```

To create an instance via the Nova command-line tools, we must provide several options in order to appropriately configure our instance for use with our user-defined networks and keypairs: 

Option | Purpose
:---: | ---
`--flavor` | Nova flavor to use e.g. 10GB disk + 1 VCPU + 4GB RAM, view available flavors with `nova flavor-list`
`--image` | Glance image to boot from, use `ID` or `Name` field - view available images with `glance image-list`
`--key-name` | Nova keypair to insert, by default associates with default cloud config user defined in images `/etc/cloud/cloud.cfg` file. View available keypairs with `nova keypair-list`
`--nic net-id` | Which user network to use, view available networks with `neutron net-list`, provide `ID` field
`--security-groups` | Which security groups to enable on the instance. View available security groups with `neutron security-group-list`

Check the instances status with either `nova show <instance name>` or alternatively, add the `--progress` option to the `nova boot` command. 

###Creating an instance via Horizon
To begin creating an instance using our previously created Glance image - navigate to the `Compute -> Instances` tab within Horizon, then click the `Launch Instance` button. 
Several options are available, to create an instance using our previously created Glance image - use the following recommended options together with any preferred customizations: 

Option | Recommended Setting 
:---: | ---
`Details -> Availability Zone` | `regionOne`
`Details -> Instance Name` | User preference - sets hostname of instance
`Details -> Flavor` | Select Nova flavor, view details of Nova flavors in the right-side column
`Details -> Instance Count` | Number of instances to spawn, default setting `1`
`Details -> Instance Boot Source` | `Boot from image -> Select previously created Glance image`
`Access & Security -> Key Pair` | Select Nova keypair to insert to instance 
`Access & Security -> Security Groups` | Select Neutron Security Groups to use, to access via SSH ensure a security group with incoming port 22 (SSH) enabled
`Networking -> Selected Networks` | Select which networks to use
`Post-Creation -> Customization Script Source` | Leave blank, or provide cloud-init content to customise image
`Advanced Options -> Disk Partition` | `Automatic` 

Once the instance has started booting, [assign a Floating IP address](https://github.com/alces-software/symphony/wiki/HOWTO:-OpenStack-User-Networking-Setup#assign-floating-ip) 

###Accessing instance
####Access via CLI
With a Floating IP now assigned to the instance, logging in requires using the default image username created when building the image in libvirt, together with the keypair file created using Keystone, e.g.: 
```
ssh -i /path/to/keypair.pem username@FLOATING_IP
```

####Access via Horizon
Access to the instance can be gained through the Console tab of the instance page using the username and password created in the OpenStack image creation step. 

Once logged into the instance, we can verify our previous application installation e.g.
```
module load apps/memtester
memtester 4096 4
```
