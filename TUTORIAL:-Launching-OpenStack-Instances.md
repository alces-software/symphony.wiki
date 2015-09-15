#Creating an instance
Creating via CLI | Creating via GUI
:---: | :---:
[[[images/BuildingImages.png]]](#creating-an-instance-via-cli) | [[[images/CreatingInstance.png]]](#creating-an-instance-via-horizon)

Once the image has succesfully been uploaded for Glance and marked ready for use, we can create our first instance using the new image. There are several methods available for creating a new instance in an OpenStack environment, using either [GUI](#creating-an-instance-via-horizon) *or* [command-line](#creating-an-instance-via-cli). 

This guide assumes the appropriate OpenStack network features have previously been [set up](https://github.com/alces-software/symphony/wiki/TUTORIAL%3A-OpenStack-User-Networking-Setup) together with appropriate [environment access](https://github.com/alces-software/symphony/wiki/TUTORIAL%3A-OpenStack-Environment-Access), to summarise - the following will need to be setup in order to create and run an instance:
* __VPN__ VPN access to the public DMZ network
* __Neutron__ Network with appropriate subnet
* __Neutron__ Router to connect to `public` network
* __Neutron__ Floating IP allocations
* __Neutron__ Security group enabling SSH access *(optional)*

##Creating an instance via CLI 
SSH to the login node of the OpenStack environment using the provided credentials, and source the appropriate OpenStack RC file to begin using OpenStack services (e.g. `. OpenStackRC.sh`. 
If no RC file is available, please contact your system administrator for assistance with obtaining the appropraite OpenStack RC file. 

Once appropriate OpenStack networking features have been set up, we can create a simple instance using our previously made image. The `$NETWORK` variable is the previously set unique ID of our OpenStack user network.  
```
nova boot VM-NAME \
--flavor 1
--image IMAGE_NAME # use previously created Glance image name \
--key-name KeystoneKeyPair appropriate keypair previously created \
--nic net-id=$NETWORK # use the unique network ID through neutron net-list\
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

##Creating an instance via Horizon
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

Once the instance has started booting, [assign a Floating IP address](https://github.com/alces-software/symphony/wiki/TUTORIAL:-OpenStack-User-Networking-Setup#floating-ip-allocation) 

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
