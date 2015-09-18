#OpenStack Environment Access

1. [VPN Access](#vpn-access)
  * [Mac OS X VPN setup](#mac-os-x-vpn-setup)
  * [Windows 7/8/10 VPN setup](#windows-7810-vpn-setup)
  * [Linux VPN setup](#linux)
2. [OpenStack access](#openstack-access)
3. [OpenStack Keypair](#openstack-keypair)

To gain full access to the OpenStack environment, several configuration steps are required for the local workstation used to access the environment including: 

* VPN access
* Set up OpenStack authentication

##VPN Access
To begin using the OpenStack environment, appropriate VPN access to the cluster [DMZ network](https://github.com/alces-software/symphony/wiki/OVERVIEW%3A-DMZ-Network) is required. By default, the VPN configuration files are located on the cluster login/router node in the `/users/docs/vpn` directory - alternatively, please contact your system administrator for assistance with obtaining the configuration files. 

The `/users/docs/vpn` directory will contain two files: 
```
<clustername>_dmz.ovpn  router1_<clustername>_ca.crt
```

###[[images/OSX.png]] Mac OS X VPN setup
####Tunnelblick
Our recommended VPN client of choice for Mac OS X workstations is the TunnelBlick application. TunnelBlick can be downloaded at: 
```
https://tunnelblick.net
```

#####TunnelBlick Installation
The following guide details the steps required to install and use the TunnelBlick application: 
```
https://openvpn.net/index.php/access-server/docs/admin-guides/183-how-to-connect-to-access-server-from-a-mac.html
```

__Useful information__
* A TunnelBlick configuration file can be created from the two files previously obtained by placing them in a folder together, then adding the TunnelBlick extension using command line: 
```
mv /path/to/vpn/configs/ /path/to/vpn/configs.tblk
```

###[[images/WINDOWS.png]] Windows 7/8/10 VPN setup
####OpenVPN 
Our recommended VPN client of choice for Windows 7/8/10 workstations is the OpenVPN application. OpenVPN can be downloaded at: 
```
https://community.openvpn.net
```

#####OpenVPN Installation
The following guide details the steps required to install and use the OpenVPN application: 
```
https://community.openvpn.net/openvpn/wiki/Easy_Windows_Guide
```

__Useful information__
* Remember to configure for `Run as administrator`

###[[images/BuildingImages.png]] Linux
####OpenVPN/NetworkManager
Our recommended VPN client of choice for most Linux workstations is the OpenVPN package which includes both desktop clients and command-line tools.

#####OpenVPN Installation
The following guide details the steps required to install and use the OpenVPN utility: 
```
https://openvpn.net/index.php/access-server/docs/admin-guides/182-how-to-connect-to-access-server-with-linux-clients.html
```

##OpenStack access
To authenticate using Keystone and begin using the OpenStack command line tools, the OpenStack RC file will need to be downloaded and sourced. 
The OpenStack RC file for the current project can be downloaded using the Horizon GUI. 

To locate and download the OpenStack RC file using Horizon, navigate to:
```
Compute -> Access and Security -> API Access -> "Download OpenStack RC File"
```

[[images/Keystone-OpenStackRC.png]]

Either upload the OpenStack RC file to your environments login/router node, or add the contents of the file to a new file. 

To begin using the OpenStack command line tools, source the newly created OpenStack RC file and enter your credentials when requested: 
```
. OpenStackRC.sh
```

## OpenStack Keypair
###[[images/BuildingImages.png]] Creating via CLI
To enable SSH access into instances, a keypair will need to be created and stored in the OpenStack Nova database, to create a new keypair and save a copy for use with instances - run the following from the cluster login/router node:
```
nova keypair-add <keyname> > /path/to/store/keyname.pem
```

###[[images/CreatingInstance.png]] Creating via Horizon
To create a keypair via Horizon, navigate to the `Compute -> Access and Security -> Key Pairs` tab, and choose either `Create Key Pair` or `Import Key Pair` if you wish to use an existing keypair: 

[[images/Keypaircreate.gif]]
