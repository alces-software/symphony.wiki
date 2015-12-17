[[images/Alces-Symphony-nobg.png]]
A set of discrete virtual machine appliances to run and monitor research compute environments.

1. **[Overview](https://github.com/alces-software/symphony/wiki#overview)**
2. **[Appliance installation](https://github.com/alces-software/symphony/wiki#appliance-installation)**
3. **[Administrator guides](https://github.com/alces-software/symphony/wiki#administrator-guides)**
4. **[User tutorials](https://github.com/alces-software/symphony/wiki#user-tutorials)**

##Overview
[[images/Alces-Symphony.png]]

[Symphony architecture](https://github.com/alces-software/symphony/wiki/OVERVIEW%3A-Symphony-Architecture)

###Symphony-director (software deployment)
Based on open-source tools Cobbler and Puppet, the deployment appliance is configured to provision each compute node in the environment. Cobbler allows comprehensive kickstart and DHCP server management, and is capable of deploying a wide range of Linux distributions. 
Node customization is performed via Puppet, providing an always-up-to-date software configuration management database for all servers in the environment. 

Read more about each of the key components in the *symphony-director* appliance:

* [Cobbler](http://cobbler.github.io)
* [Puppet](https://puppetlabs.com/puppet/puppet-open-source)

###Symphony-repo (repository management)
Based on the open-source Pulp tool, the repository management appliance provides advanced software package management, including local caching, automatic update collection and distribution, and customized repository creation. Pulp has recently been selected by RedHat as the core of their Enterprise Satellite software management product.

Read more about each of the key components in the *symphony-repo* appliance:

* [Pulp](http://www.pulpproject.org)

###Symphony-monitor (performance and availability monitoring)
Performing both out-of-band and OS-level monitoring, this appliance provides administrators with real-time performance data via the popular Ganglia software suite, and availability and alerting capabilities via Nagios software. 

Read more about each of the key components in the *symphony-monitor* appliance:

* [Nagios](https://www.nagios.org)
* [Ganglia](http://ganglia.sourceforge.net)

###Symphony-directory (user authentication, DNS)
Implemented using FreeIPA, the directory appliance provides robust name services and user credential management for the cluster. Available with both a graphical web interface and a set of comprehensive command-line tools, IPA implements a secure Kerberos network to manage user accounts, groups and authorization levels. Capable of being integrated with existing LDAP and active-directory environments.

Read more about each of the key components in the *symphony-directory* appliance: 

* [FreeIPA](https://www.freeipa.org/page/Main_Page)

###Symphony-app (clusterware, gridware)
Home to the cluster application repository using both Alces Clusterware and Gridware tools; providing cluster and application management tools to the environment. 

Read more about each of the key components in the *symphony-app* appliance:

* [Alces Clusterware](https://github.com/alces-software/clusterware)

