![Alces](http://i.imgur.com/29ZCCNx.jpg)
#Alces Symphony

A set of discrete virtual machine appliances to run and monitor research compute environments.

##Architecture
![Architecture](http://i.imgur.com/rWmjBHg.png)

###Symphony-director (software deployment)
Based on open-source tools Cobbler and Puppet, the deployment appliance is configured to provision each compute node in the environment. Recently adopted by RedHat as the core of their RDO distribution, Cobbler allows comprehensive kickstart and DHCP server management, and is capable of deploying a wide range of Linux distributions. 
Node customization is performed via Puppet, providing an always-up-to-date software configuration management database for all servers in the environment. 

###Symphony-repo (repository management)
Based on the open-source Pulp tool, the repository management appliance provides advanced software package management, including local caching, automatic update collection and distribution, and customized repository creation. Pulp has recently been selected by RedHat as the core of their Enterprise Satellite software management product.

###Symphony-monitor (performance and availability monitoring)
Performing both out-of-band and OS-level monitoring, this appliance provides administrators with real-time performance data via the popular Ganglia software suite, and availability and alerting capabilities via Nagios software. 

###Symphony-directory (user authentication, DNS)
Implemented using FreeIPA, the directory appliance provides robust name services and user credential management for the cluster. Available with both a graphical web interface and a set of comprehensive command-line tools, IPA implements a secure Kerberos network to manage user accounts, groups and authorization levels. Capable of being integrated with existing LDAP and active-directory environments.

###Symphony-app (clusterware, gridware)
Home to the cluster application repository using both Alces Clusterware and Gridware tools; providing cluster and application management tools to the environment. 

##Appliance installation:

1 Pre-requisite | 2 Install | 3 Customization
--- | --- | ---
[[Prepare base os image|INSTALL:-Create-initial-Symphony-VMs]] | [[Build the DIRECTOR node|INSTALL:-Build-Symphony-Director]] | [[Fetch and install Pre-built Appliances|CONFIGURE:-Install-Appliance]]
 | [[Build the REPO node|INSTALL:-Build-Symphony-Repo]] | [[Appliance initial customisation|CONFIGURE:-Configure-Appliance]]
 | [[Build the MONITOR node|INSTALL:-Build-Symphony-Monitor]] | 
 | [[Build the APP node|INSTALL:-Build-Symphony-APP]] | 
 | [[Build the DIRECTORY node|INSTALL:-Build-Symphony-Directory]] | 

##General Howtos:

* [[Symphony kickstarts & Cobbler|HOWTO:-Customise-the-default-symphony-kickstarts-with-ksmeta]]
* [[Cobbler Recipes|HOWTO:-Common-cobbler-usecases]]
* [[Import Redhat channels to pulp|HOWTO:-Pulp-import-Redhat-channels]]
* [[OpenVPN Internal Networks|HOWTO:-Setup-openvpn-to-access-internal-networks]]

##Content Howtos

###Alces HPC Stack
* [[Install and run Alces HPC Stack modules|HOWTO:-Alces-HPC-Puppet-Modules]]
* [[Install and run puppet-labs OpenStack modules|HOWTO:-Openstack-puppetlabs]]
* [[Configure symphony monitor Nagios for an HPC cluster|HOWTO:-Setup-NAGIOS-for-an-HPC-cluster]]

###User management
* [[IPA Directory server|HOWTO:-Directory-Server]]

###Incoming (scratch)
* [[Install and configure Alces Reference Openstack|HOWTO:-Openstack-Alces]]
* [[Install and configure Alces Reference Ceph|HOWTO:-Ceph-Alces]]
