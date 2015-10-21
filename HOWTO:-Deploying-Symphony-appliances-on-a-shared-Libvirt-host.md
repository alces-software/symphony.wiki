#Deploying Symphony symphony-clusters on a shared Libvirt host
For development purposes etc, the symphony-clusters can be deployed using isolated libvirt networks on a shared Libvirt host. 

We will need to create several isolated libvirt networks to support the Symphony symphony-cluster environment: 

* Private network
* Management network
* Build network
* DMZ network

A suitable libvirt DMZ network with internet access should also exist, if not - create a Libvirt NAT network connected to an appropriate interface on the Libvirt host. 

##Creating networks

Create a working directory in a suitable location on the Libvirt host, i.e. `/opt/vm/symphony-cluster`

For best practice in a shared environment, it is best to use user-specific network names and interface names. For each network in the series of `prv`, `mgt`, `build`, and `dmz` - we will need to create a Libvirt network configuration file - here is an example of the private network configuration: 

```rss
<network>
  <name>mooseprv</name>
    <bridge name='mooseprv' stp='on' delay='0' />
</network>
```

Once each of the required networks have had their configuration files created, we will need to define and start the networks using the Libvirt tools - 

Define each network, e.g. 

`# virsh net-define mooseprv.xml`

`# virsh net-start mooseprv`

Define and start each of the created network configurations, then ensure successful creation and startup with `virsh net-list --all`: 

```
Name                 State      Autostart     Persistent
--------------------------------------------------
moosebuild           active     yes           yes
mooseprv             active     yes           yes
moosedmz             active     yes           yes
moosemgt             active     yes           yes
ext                  active     yes           yes
```

##Obtaining, configuring and installing Symphony symphony-clusters
Either download from S3 or copy a local copy of the Symphony symphony-cluster QCOW tar ball and Symphony symphony-cluster configuration file folder and place them in your working directory. 

Each of the configuration files will need configuring appropriately for the environment - 

In each of the `.xml` configuration files - the following changes should be applied: 

Old string | New string
:---: | :---: 
`/opt/vm/` | Working directory, e.g. `/opt/vm/symphony-cluster/`
`build.sfn` | Symphony build network, e.g. `moosebuild`
`build.sfn2` | Symphony prv network, e.g. `mooseprv`
`build.sfn3` | Symphony mgt network, e.g. `moosemgt`
`ext` | Libvirt ext network, e.g. `ext`

Also ensure that VM names in the `<name></name>` field will not clash with any existing Libvirt VMs. 

Once the configuration files are complete - define and start each virtual machine with: 

`# virsh define /opt/vm/symphony-cluster/symphony-director.xml`

`# virsh start symphony-director`

To obtain the external IP from the symphony-director machine for external access, log in using `virsh console symphony-director`. 

##Configuring Symphony appliances
Once the appliances have launched - configure and customise the appliances ready to begin launching additional virtual HPC nodes: 

[Deploying Symphony appliances](https://github.com/alces-software/symphony/wiki/INSTALL:-Deploying-Symphony-Appliances)

##Deploying virtual HPC headnodes, login nodes and compute nodes
Using the Cobbler deployment system on symphony-director, we can deploy HPC headnodes, login nodes and compute nodes. 



###Libvirt templates
The following templates can be used on the Libvirt host to; create a QCOW2 image in your working directory, create a Libvirt XML config and define as a host.

For each template - replace the `symphonydir`, `symphonyprv` and `symphonybuild` variables with the working directory and libvirt network interface names of your cluster. 

For each virtual machine, a QCOW2 image will need to be allocated, allocate an image using `qemu-img create -f qcow2 /opt/vm/symphony-cluster/login1.cluster.qcow2 40G`

Libvirt XML templates for each of the new virtual machines will need to be created. Below is a sample Libvirt XML config for a login node with 2 interfaces:

```
<domain type='kvm'>
  <name>headnode1.bullwinkle</name>
  <memory unit='KiB'>4194304</memory>
  <vcpu placement='static'>2</vcpu>
  <os>
    <type arch='x86_64' machine='rhel6.4.0'>hvm</type>
  </os>
  <features>
    <acpi/>
    <apic/>
    <pae/>
  </features>
  <clock offset='utc'/>
  <on_poweroff>destroy</on_poweroff>
  <on_reboot>restart</on_reboot>
  <on_crash>restart</on_crash>
  <devices>
    <emulator>/usr/libexec/qemu-kvm</emulator>
    <disk type='file' device='disk'>
      <driver name='qemu' type='qcow2'/>
      <source file='/opt/vm/headnode1.bullwinkle.qcow2'/>
      <backingStore/>
      <target dev='vda' bus='virtio'/>
      <boot order='2'/>
      <alias name='virtio-disk0'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x07' function='0x0'/>
    </disk>
    <interface type='bridge'>
      <source bridge='prv'/>
      <model type='virtio'/>
      <alias name='net0'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x03' function='0x0'/>
    </interface>
    <interface type='bridge'>
      <source bridge='build'/>
      <model type='virtio'/>
      <boot order='1'/>
      <alias name='net1'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x04' function='0x0'/>
    </interface>
  </devices>
  <seclabel type='none' model='none'/>
</domain>
```

For each XML config file, several important chunks will need to be edited. 

* Set a name: 

```rss
<name>vnode1</name>
```

* Define the disk file: 

```rss
<source file='/opt/vm/vnode1.qcow2'/>
```

* For each interface, set the bridge network (e.g. `mooseprv`). Ensure that the `build` network has `<boot order='1'/>` set within the `<interface></interface>` tags. 

```rss
<source bridge='prv'/>
```

Each virtual machine will then need "defining" in the Libvirt pool, with `virsh define /opt/vm/symphony-cluster/login1.cluster.xml`

###Cobbler configuration

* From symphony-director
We will now need to set up the new nodes within the Cobbler system. The following templates are useful for deploying virtual machines with Libvirt/Cobbler. 

[Deploying a compute environment with Symphony appliances](https://github.com/alces-software/symphony/wiki/HOWTO:-Deploying-a-compute-environment-with-Symphony-appliances)


The above guide assists with creating additional systems within Cobbler, however some useful tips for deploying virtual machines are below: 

Node type | `hw=` field | `PRV_INT=` field | `BUILD_INT=` field | `MGT_INT=` field
--- | :---: | :---: | :---: | :---:
Headnode | `vm` | `eth0` | `eth1` | `eth2`
Login node | `vm` | `eth0` | `eth1` | `<none>`
Compute node | `vm` | `eth0` | `eth1` | `<none>`

With the modified configuration file, create a new Cobbler system e.g. `./new_server.sh config/login login1 0 20` to create login1 an IP address ending 0.20

**Note - when creating virtual machines, it is best to use the disk layout `default-tiny`**

Firstly, ensure the newly created Cobbler templates have created successfully e.g. 

`# cobbler system report --name headnode1`

Once templates have been verified - run `cobbler sync`.

* From symphony-directory

For each of the new hosts created, we will need to add an entry into FreeIPA to ensure successful realm join. 

For each host, add an entry using the hosts private IP address e.g.

`# kinit admin (enter Secure Admin password)`

`# ipa host-add headnode1.prv.demo1.compute.estate --ip-address 10.110.0.20`

* From symphony-director

Prepare the director to search for the MAC addresses of the newly created virtual machines. Replace `eth0` with the build interface of your machine (usually `eth1`). 

`# metal hunter --cobblerinterface eth1`

Leave the session open and open a new session on the Libvirt host. 

```
[root@symphony-director(calculon) cobbler_helpers]# metal hunter --cobblerinterface em1
WAITING FOR NEW NODES TO APPEAR ON THE NETWORK, PLEASE NETWORK BOOT THEM NOW... (CTRL+C TO TERMINATE)
Detected a machine on the network (52:54:00:CD:23:13). Please enter the hostname [node00]: vnode3
Updating stored information for host:vnode3 (52:54:00:CD:23:13)..OK
```

* From the Libvirt host

Start each of the new Libvirt hosts with approximately 10-15 second gap and prepare to enter the host name on the symphony-director session. As each VM attempts to PXE boot, the symphony-director machine should pick up the address - enter the hostname and press enter to store the MAC address in the Cobbler database. 

Once all MAC addresses have been collected - run `cobbler sync` and reboot each of the virtual machines - they will all begin building. 
