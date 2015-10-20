#Symphony Director
The symphony director appliance is the core of the Symphony appliance suite, and is responsible for running the majority of the cluster services and networks, as well as management VPN service and deployment tools. 

A few of the key services symphony-director provides: 

* DNS (swmgt network, hwmgt network, ib/stg network)
* Deployment and configuration (Cobbler, Puppet)
* Management VPN (OpenVPN)

##Connected networks

The symphony-directory machine must reside on the following networks:

* Build (eth0)
* Ext (eth1)
* Prv (eth2)
* Mgt (eth3)

##Useful tips
A few useful locations and tips for using the symphony-director machine for various tasks: 

###Cobbler
* [Quick guide to deploying additional hardware/virtual machines](https://github.com/alces-software/symphony/wiki/HOWTO:-Deploying-a-compute-environment-with-Symphony-appliances)

* To install Alces Clusterware automatically on build

`$ cobbler system edit --name node01 --in-place --ksmeta="clusterware=local"`

* To set a node to rebuild from saved Cobbler settings

`$ cobbler system edit --name node01 --netboot=1`

###Management VPN
* Certificates and configuration files can be located in: 

```/etc/openvpn/
manage.client.conf ca.crt
```

* Modify the `remote` field to the external IP of the symphony-director machine to connect in a dev environment
