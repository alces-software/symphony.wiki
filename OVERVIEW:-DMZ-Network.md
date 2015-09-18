#Cluster DMZ network
An Alces OpenStack environment is configured with a cluster DMZ network to provide secure access to user-facing cluster nodes and services including the cluster login node and OpenStack Horizon dashboard. 

The DMZ network is also configured as the default network for Nova [Floating IP addresses](https://github.com/alces-software/symphony/wiki/TUTORIAL%3A-OpenStack-User-Networking-Setup#floating-ip-allocation)

Services typically accessible through the standard DMZ network setup include: 

Service | Location
--- | ---
Router node | `10.200.0.254`
Horizon GUI | `openstack.clustername.compute.estate`
Nova instances (with Floating IP) | `10.200.100.X`

[[images/OpenStack-DMZ.png]]

As the cluster DMZ network is configured to present Nova instances and user-facing services, access is obtained via [VPN connection](https://github.com/alces-software/symphony/wiki/TUTORIAL%3A-OpenStack-Environment-Access#vpn-access). 
