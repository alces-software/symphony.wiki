

Symphony-director includes a number of provisioning tools to assist administrators with deploying both additional virtual machine and hardware cluster nodes with specific site customisations. 

#Prerequisites
* [A suitable Symphony network](https://github.com/alces-software/symphony/wiki/OVERVIEW:-Symphony-Architecture)

* [A suitable Symphony appliance environment](https://github.com/alces-software/symphony/wiki/INSTALL:-Deploying-Symphony-Appliances)

Each additionally deployed node will require - 

1. 1 x 1/10 gigabit Ethernet connection with VLAN2+3 connectivity
  * Nodes can also be deployed with dedicated links to each VLAN, e.g. 1 x VLAN2 connection, 1 x VLAN3 connection
  * Note down which link is in which port - the interface name will be required to correctly build the machines
2. 1 x dedicated lights-out-management connection with VLAN1 connectivity
3. BIOS setup as per Alces recommendations - see [knowledgebase](https://github.com/alces-software/knowledgebase/wiki) for different vendor BIOS settings

#Deploying a compute environment with Symphony Appliances (v1.2.0)

##Symphony-director
Once the above steps have been completed, we can begin adding additional nodes to our environment. The symphony-director appliance includes the Cobbler provisioning tool with pre-installed scripts ready to deploy Alces Symphony compute environments. 

Begin by performing the appropriate customisations in the `/var/lib/symphony/cobbler/bin/cobbler_helpers/config/site` file, choosing the required passwords and IPA Realm names etc.

From the symphony-director node, we can view the available profiles/OS distributions available for installation: 

```bash
$ cobbler profile list
    CentOS6
    CentOS7
```

Additional profiles can be installed with the `install_distro` script located in `/var/lib/symphony/cobbler/bin`, to install the CentOS6 profile - run: 

```bash
$ /var/lib/symphony/cobbler/bin/install_distro.sh CentOS7
```

Let's begin by adding a system to the Cobbler repository. The Alces symphony-director appliance includes a number of helpful configuration files for deploying different node configurations. 

To begin deploying a basic compute node, navigate to the `/var/lib/symphony/cobbler/bin/cobbler_helpers` directory. The directory contains both the `new_server.sh` script and the `config` directory. The `config` directory contains a number of templates used to assist in the creation of new Cobbler systems together with the `new_server.sh` script. 

Start by editing the `/var/lib/symphony/cobbler/bin/cobbler_helpers/config/hpcnode` template. There are a few important variables we will need to change to ensure a correctly built node: 

```bash
HOSTTYPE=hw #vm or hw, change if bare metal or virtual machine 
PROFILE=CentOS6 #choose from available installed Cobbler profiles
BUILD_INT= #required for build, use port connected to VLAN3, e.g. eth1
PRV_INT= #set to VLAN2 connected port, or VLAN tag the VLAN3 connected port, e.g. eth1.2
IB_INT= #optional if Infiniband present, usually ib0
DISKLAYOUT=default #select disk configuration, templates can be found in /var/lib/symphony/cobbler/snippets/disklayouts
```

Once the configuration file has been saved, from the `/var/lib/symphony/cobbler/bin/cobbler_helpers` directory, run the `new_server.sh` script with the required node name and IP address third and fourth block, e.g.

```bash
$ ./new_server.sh config/hpcnode node01 5 1
```

The above command will create the `node01` configuration to the database, with an IP address ending `5.1.`, e.g. `10.78.5.1` for the build network address. 

When modifying Cobbler templates, it is important to run the `/var/lib/symphony/cobbler/bin/install_all.sh` script. 

Once the `node01` system has been added to the repository, sync the changes with Cobbler using the `cobbler sync` command. 

We'll then need to perform MAC address collection of the build network connection. The symphony-director machine includes the Alces Metalware tools which can assist with MAC address collection. Assuming the build network connection is in port 1, run: 

```bash
$ metal hunter --cobblerinterface em1
```

Power the node on and wait for PXE boot - then return to the console, when the node is attempting to PXE boot a prompt will appear with the MAC address - enter the node name and allow Metal to update the node names build interface with its MAC address. 

Once MAC address collection has been performed, run the `cobbler sync` command once again.

##Symphony-directory (IPA)
If using the symphony-directory appliance with the FreeIPA user/DNS management suite, some steps are required to add the new node(s). From the symphony-directory node, for each new node added - run: 

```bash
$ ipa host-add node1.prv.clustername.compute.estate --ip-address 10.110.5.1
```

Once complete - restart the compute node and allow it to begin PXE booting and building. The node progress can be viewed either via direct screen, or running `tail -f /var/log/slave/node1.mgt.symphony.local/messages.log` from the symphony-director node. 

Once the node has successfully built, [node customisation via Puppet](https://github.com/alces-software/symphony/wiki/HOWTO:-Alces-HPC-Puppet-Modules) can be performed. 

The compute node will then begin building its operating system using the template provided. 

##Redeploying nodes
If build is unsuccessful, or you wish to redeploy the node for a different purpose or new profile etc, perform the following steps: 

###Symphony-directory
* Disable the host and set one-time join password

```bash
$ kinit admin
$ ipa host-disable node1
$ ipa host-mod node1 --password <enterjoinpassword> #join password is set in /var/lib/symphony/cobbler/bin/cobbler_helpers/config/site
```

###Symphony-director
* *(Optional)* Select a new OS profile

```bash
$ cobbler system edit --name node1 --profile CentOS7
```

* Set the node to rebuild on next boot

```bash
$ cobbler system edit --name node1 --netboot=1
```

##Configuring a shared users environment
Using the Alces Symphony puppet environment, we can configure additionally deployed nodes to mount a shared users directory across user facing nodes.

To begin, a shared users directory will need to be created - this should be created on a physical/virtual cluster headnode or login node. 

On the chosen node, create the directory: 

`# mkdir /users`

We will need to add the new directory to the nodes NFS exports file: 

```bash
cat << EOF >> /etc/exports
/users/ 10.110.0.0/16(rw,no_root_squash,no_subtree_check,sync)
EOF
```

Ensure the NFS server is started and enabled to start on boot: 

`# systemctl enable nfs && systemctl start nfs #CentOS7`

`# chkconfig on && service nfs start #CentOS6`

From the symphony-director machine, we can create new profiles for each of the nodes in our compute environment, e.g. 

* Login nodes
* Compute nodes

We will create a new Puppet configuration for `node1`, which will mount the `/users` directory on `node1`.

```bash
cat << EOF > /etc/puppet/environments/symphony/hieradata/node1.yaml
symphonyrepo::yum::enable_symphonyrepos:
 - epel
 - symphony
symphony::nfsimports:
 'master1.prv.calculon.compute.estate:/users':
   target: '/users'
   options: intr,rsize=32768,wsize=32768,_netdev
 'symphony-app.mgt.symphony.local:/opt/gridware':
   target: '/opt/gridware'
   options: intr,rsize=32768,wsize=32768,_netdev
EOF
```

From node1, run `puppet agent -t --environment symphony`. The `/users` directory from `headnode1` etc should now be mounted.

#Deploying OpenStack nova hosts (v1.2.0)
With the Alces Symphony OpenStack appliances installed and configured, Nova compute hosts can easily deployed using the available tools. 

To begin deploying OpenStack Nova hosts in the Alces Symphony environment, create an initial Puppet configuration for the Nova hosts from the `symphony-director` appliance, e.g. 

```
cat << EOF > /etc/puppet/environments/symphony/hieradata/node01.yaml
symphonyrepo::yum::enable_symphonyrepos:
 - epel
 - symphony
 - rdo-kilo
symphony::nfsimports:
```

Next, modify the `/var/lib/symphony/cobbler/bin/cobbler_helpers/config/osnode` file, making the following changes: 

* Modify `BUILD_INT` to the interface connected to the build network
* Modify `PRVINT` to the interface connected to the private network, or if using a single connection - tag from `BUILD_INT` interface e.g. `em1.2`

We can then add the Nova host(s) Cobbler profiles (using the `/var/lib/symphony/cobbler/bin/cobbler_helpers/new_server.sh` script) and begin collecting MAC addresses for each of the deployed Nova hosts.

Once the Nova hosts have successfully built, SSH to the Nova host to continue deployment. 

##Nova host
For each Nova host deployed - perform the following actions: 

```
rm -rf /var/lib/symphony/
yum -y install git
cd /var/lib
git clone -b 1.2.0 https://github.com/alces-software/symphony.git
scp symphony-controller:/var/lib/symphony/openstack/kilo/bin/vars /var/lib/symphony/openstack/kilo/bin/vars
```

Modify `/var/lib/symphony/openstack/kilo/bin/install-nova-kilo.sh` with the following changes: 

* Modify the network interface name in the `$BUILDINT` variable to match the hosts build network interface, e.g. `echo "em1" || echo "$1"`
* Modify the network interface name in the `$PRVINT` variable to match the hosts private network interface, e.g. `echo "em2" || echo "$2"`
* Run the `/var/lib/symphony/openstack/kilo/bin/install-nova-kilo.sh` script

Once the script has completed - from the nodes console, bring up the correct interfaces: 

```
ifdown em1
ifdown em2
ifup em1
ifup em2
```

Check the bridged interfaces now appear in `ifconfig`, e.g.: 

```
[root@nova01(demo) ~]# ifconfig
br-build: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 10.78.20.1  netmask 255.255.0.0  broadcast 10.78.255.255
        inet6 fe80::b283:feff:fee9:6147  prefixlen 64  scopeid 0x20<link>
        ether b0:83:fe:e9:61:47  txqueuelen 0  (Ethernet)
        RX packets 167816  bytes 989500018 (943.6 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 131056  bytes 13499999 (12.8 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

br-int: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet6 fe80::6879:c7ff:fe70:a045  prefixlen 64  scopeid 0x20<link>
        ether 6a:79:c7:70:a0:45  txqueuelen 0  (Ethernet)
        RX packets 120  bytes 11300 (11.0 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 8  bytes 648 (648.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

br-prv: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 10.110.20.1  netmask 255.255.0.0  broadcast 10.110.255.255
        inet6 fe80::b283:feff:fee9:6148  prefixlen 64  scopeid 0x20<link>
        ether b0:83:fe:e9:61:48  txqueuelen 0  (Ethernet)
        RX packets 6  bytes 546 (546.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 12  bytes 816 (816.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

em1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet6 fe80::b283:feff:fee9:6147  prefixlen 64  scopeid 0x20<link>
        ether b0:83:fe:e9:61:47  txqueuelen 1000  (Ethernet)
        RX packets 692450  bytes 1026901852 (979.3 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 131545  bytes 14065773 (13.4 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device interrupt 18

em2: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet6 fe80::b283:feff:fee9:6148  prefixlen 64  scopeid 0x20<link>
        ether b0:83:fe:e9:61:48  txqueuelen 1000  (Ethernet)
        RX packets 329  bytes 29442 (28.7 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 9  bytes 754 (754.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device interrupt 19
```

* Run the `/var/lib/symphony/openstack/kilo/bin/nova-config.sh` script

* Restart the machine

###Symphony-controller
Verify nodes have successfully registered and started the OpenStack nova compute service with `nova hypervisor-list`: 

```
[stackadmin] [root@symphony-controller(demo) ~]# nova hypervisor-list
+----+--------------------------------+-------+---------+
| ID | Hypervisor hostname            | State | Status  |
+----+--------------------------------+-------+---------+
| 2  | nova01.prv.demo.compute.estate | up    | enabled |
+----+--------------------------------+-------+---------+
```