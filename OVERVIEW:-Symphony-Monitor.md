#Symphony Monitor
The symphony monitor appliance is deployed to monitor both availability and performance of cluster hosts and services, both software and hardware.

The symphony-monitor appliance uses two main pieces of software: 

* **Nagios** - availability monitoring and alerting 
* **Ganglia** - performance monitoring

##Connected networks
The symphony-monitor appliance must reside on the following networks: 

* Build (eth0)
* Mgt (eth1)

##Useful tips
###Nagios 
Hosts, host groups and services to be checked can be added and modified in the `/etc/nagios/objects/alces/` directory, the default appliance build contains a default set of hosts and services configured. 