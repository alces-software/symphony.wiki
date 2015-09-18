#OpenStack User Setup
To begin creating OpenStack compute instances, several networking features will need to be set up in order to create and access the compute instances, including: 

| Component | Purpose |
| --- | --- |
| Neutron Network | User or project network |
| Neutron Network Subnet | Subnet attached to Neutron Network |
| Floating IP addresses | IP address assigned to the public DMZ network to access the created instance with |
| Neutron Router | Created to form a route between user or project network and `public` network if required |
| Security Groups | A set of rules applied to an instance, can be applied on build or on a live instance |
| [Nova Keypair](https://github.com/alces-software/symphony/wiki/TUTORIAL%3A-OpenStack-Environment-Access) | Keypair stored in the Keystone database used to access instances |

##Neutron Network
Users and projects can create their own networks, which connect each of the instances connected to the network. Users and projects can have multiple networks, using Neutron Routers to allow access between networks. 

###[[images/CreatingInstance.png]] Creating a network via Horizon
Navigate to and select `Project -> Network -> Networks -> "Create Network"` to begin creating a Neutron Network, we recommend the following settings: 

| Option | Recommended setting |
| --- | --- |
| Network name | `alces-net` |
| Admin state | `UP` |
| Create subnet | `Yes` |
| Subnet name | `alces-subnet` |
| Network address | `10.10.0.0/16` |
| IP Version | `IPv4` |
| Gateway IP | `10.10.0.1` |
| Allocation pools | `Blank` |
| DNS Name Servers | `10.200.0.254` |
| Host routes | `Blank` |

[[images/Neutron-CreateNetworkSubnet.png]]
[[images/Neutron-CreateNetworkDNS.png]]

###[[images/BuildingImages.png]] Creating a network via CLI
To create a simple network and subnet using the Neutron command-line tools, execute the following with any customisations required: 
***
Create the netwith with specified name

`$ neutron net-create alces-net`

Note down the `id` field once the Neutron network has been created, and set a varilable for later use

`$ NETWORK=<uniqueID>`

Create a subnet and attach it to the network

`$ neutron subnet-create --name alces-subnet $NETWORK 10.10.0.0/16`

Note down the `id` field once the Neutron subnet has been created, and set a variable for later use

`$ SUBNET=<uniqueID>`
***

##Neutron Router
OpenStack users and projects can have many networks - routers are used to provide access between Neutron Networks. By default, floating IPs are allocated to the `primary` project on the `public` network - a system administrator can allocate floating IPs to additional projects and networks upon request. 

To create a Neutron Router and link the user network to the public network to allow floating IP allocation -

###[[images/CreatingInstance.png]] Creating a Neutron Router using Horizon 
Navigate to the `Network -> Routers` tab within Horizon, and click the "Create Router" button. We reccommend the following settings: 

`Router name: alces-router`

[[images/Neutron-RouterList.png]]

Once the router has been created, select the `Set Gateway` button: 

`External network: primary`

[[images/Neutron-RouterInterface.png]]

###[[images/BuildingImages.png]] Creating a Neutron Router using command-line
We will now create a router, and attach it to the subnet of the public network, creating a virtual connection between the subnet and the router

***
`$ neutron router-create alces-router`

Note down the `id` field once the Neutron router has been created, and set a varilable for later use

`$ ROUTER=<uniqueID>`

`$ neutron router-gateway-set $ROUTER public`

`$ neutron router-interface-add $ROUTER $SUBNET`
***

Once our networks and routers have been created, we can see the link to the public network through the `Network -> Network Topology` tab within Horizon

[[images/horizon-network-topology.png]]

##Floating IP Allocation
Floating IPs are the "user facing" addresses, and are typically allocated to the DMZ network of the OpenStack environment, allowing access. Floating IP addresses are obtained by a user rather than automatically provisioned like a private network IP address. 
Assigning floating IP addresses to compute instances allow us to access the instance via SSH etc. 

Using our previously created router with the link to the `public` network - we are able to assign floating IP addresses to our compute instances. 

###[[images/BuildingImages.png]] Floating IP: command-line

***
View available floating IP addresses and the network they belong to. Note down the `Id` field of the floating IP you wish to allocate.

`$ nova floating-ip-list`

Attach a floating IP address to an existing OpenStack compute instance

`$ nova add-floating-ip <floating-ip-ID> <nova-instance-ID>`

Fetch the unique ID of your OpenStack compute instance

`$ nova list | grep <instancename> | awk '{ print $2 }'`
***

###[[images/CreatingInstance.png]] Floating IP: Horizon
To assign a Floating IP via Horizon, navigate to the `Compute -> Instances` tab, then using the dropdown menu for your chosen compute instance - click `Assign Floating IP`. Choose the IP you wish to assign and complete.

[[images/Neutron-FloatingIP.png]]
