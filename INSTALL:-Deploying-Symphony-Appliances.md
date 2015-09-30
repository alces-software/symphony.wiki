#Deploying Symphony Appliances
Guide for deploying pre-built Symphony virtual machine appliances. 

#Prerequisites
##Setup networks
We recommend several default settings when designing and configuring a network used with the Alces Symphony appliances. 

###VLANs
We recommend configuring all appropriate switches in the environment with the following VLANs:

VLAN ID | VLAN name | Purpose | Traffic
:---: | :---: | --- | ---
`1` | `hwmgt` / `default` | Hardware management | BMC, switch interface etc.
`2` | `private` | Private network | Private cluster network
`3` | `swmgt` | Software management/build network | PXE boot, Ganglia, Nagios
`4` | `dmz` | DMZ network | DMZ network traffic e.g. cluster VPN access, OpenStack instance access
`5` | `external` | External site network | Inbound/outbound site network access

###Internal networks
We recommend the following internal network setups when using the Alces Symphony appliances: 

Network name | VLAN | Network | Netmask
:---: | :---: | :---: | :---:
`mgt` | 1 | 10.111.0.0 | 255.255.0.0
`prv` | `2` | 10.110.0.0 | 255.255.0.0
`build` | `3` | 10.78.0.0 | 255.255.0.0
`dmz` | `4` | 10.200.0.0 | 255.255.0.0
`external` | `5` | `site specific` | `site specific`