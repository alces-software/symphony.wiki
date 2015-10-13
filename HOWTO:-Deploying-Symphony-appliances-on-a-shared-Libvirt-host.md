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

`$ virsh net-define mooseprv.xml`

`$ virsh net-start mooseprv`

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

`$ virsh define /opt/vm/symphony-cluster/symphony-director.xml`

`$ virsh start symphony-director`

To obtain the external IP from the symphony-director machine for external access, log in using `virsh console symphony-director`. 

##Deploying virtual HPC headnodes, login nodes and compute nodes
Using the Cobbler deployment system on symphony-director, we can deploy HPC headnodes, login nodes and compute nodes. 

To begin - start by setting up the required nodes within the Cobbler system. The following templates are useful for deploying virtual machines with Libvirt/Cobbler. 

###Cobbler templates
* HPC Headnode

Create new headnode, required info: name, IP quad 3, IP quad 4. Run using `/var/lib/symphony/cobbler/bin/cobbler_helpers/new_server.sh`, for example to create headnode1 with the build network IP address 10.78.0.20: 

`$ ./new_server.sh headnode1 0 20`

```bash
cat << EOF > /var/lib/symphony/cobbler/bin/cobbler_helpers/config/vheadnode
#Main info
#vm or hw
HOSTTYPE=vm
PROFILE=CentOS6

#IP ADDRESSES
IPBUILD=10.78.$IPQUAD3.$IPQUAD4
IPBMC=10.111.$IPQUAD3.$IPQUAD4
IPMGT=10.111.`expr $IPQUAD3 + 1`.$IPQUAD4
IPPRV=10.110.$IPQUAD3.$IPQUAD4
IPIB=10.112.$IPQUAD3.$IPQUAD4

#Interface names (leave blank if no interface on relating network)
PRV_INT=eth1
IB_INT=
#required
BUILD_INT=eth0
MGT_INT=

#Disk info
DISKLAYOUT=default-small
#usually sda for a hw machines or vda for a vm
DISK=vda
#Leave blank if none (used for multidisk layouts)
DISK2=
EOF
```

* HPC Login node 

Create new login node, required info: name, IP quad 3, IP quad 4. Run using `/var/lib/symphony/cobbler/bin/cobbler_helpers/new_server.sh`, for example to create login1 with the build network IP address 10.78.0.30: 

`$ ./new_server.sh login1 0 30`

```bash
cat << EOF > /var/lib/symphony/cobbler/bin/cobbler_helpers/config/vlogin
#vm or hw
HOSTTYPE=vm
PROFILE=CentOS6

#IP ADDRESSES
IPBUILD=10.78.$IPQUAD3.$IPQUAD4
IPBMC=10.111.$IPQUAD3.$IPQUAD4
IPMGT=10.111.`expr $IPQUAD3 + 1`.$IPQUAD4
IPPRV=10.110.$IPQUAD3.$IPQUAD4
IPIB=10.112.$IPQUAD3.$IPQUAD4

#Interface names (leave blank if no interface on relating network)
PRV_INT=eth1
IB_INT=
#required
BUILD_INT=eth0
#Special case only! (eg masters, HA nodes)
MGT_INT=

#Disk info
DISKLAYOUT=default-small
#usually sda for a hw machines or vda for a vm
DISK=vda
#Leave blank if none (used for multidisk layouts)
DISK2=
EOF
```

* HPC Compute node

Create new compute node, required info: name, IP quad 3, IP quad 4. Run using `/var/lib/symphony/cobbler/bin/cobbler_helpers/new_server.sh`, for example to create node1 with the build network IP address 10.78.1.1: 

`$ ./new_server.sh node1 1 1`

```bash
cat << EOF > /var/lib/symphony/cobbler/bin/cobbler_helpers/config/vcompute
#vm or hw
HOSTTYPE=vm
PROFILE=CentOS6

#IP ADDRESSES
IPBUILD=10.78.$IPQUAD3.$IPQUAD4
IPBMC=10.111.$IPQUAD3.$IPQUAD4
IPMGT=10.111.`expr $IPQUAD3 + 1`.$IPQUAD4
IPPRV=10.110.$IPQUAD3.$IPQUAD4
IPIB=10.112.$IPQUAD3.$IPQUAD4

#Interface names (leave blank if no interface on relating network)
PRV_INT=eth0
IB_INT=
#required
BUILD_INT=eth1
#Special case only! (eg masters, HA nodes)
MGT_INT=

#Disk info
DISKLAYOUT=default
#usually sda for a hw machines or vda for a vm
DISK=sda
#Leave blank if none (used for multidisk layouts)
DISK2=
EOF
```

* VM Cobbler disk layout

```bash
cat << EOF > /var/lib/symphony/cobbler/snippets/disklayouts/default-small
zerombr
bootloader --location=mbr --driveorder=$disk1 --append="$bootloaderappend"
clearpart --all --initlabel

#Disk partitioning information
part /boot --fstype ext4 --size=512 --asprimary --ondisk $disk1
part pv.01 --size=1 --grow --asprimary --ondisk $disk1
volgroup system pv.01
logvol  /  --fstype ext4 --vgname=system  --size=16384  --name=root
logvol  /tmp --fstype ext4 --vgname=system  --size=8096  --name=tmp
logvol  swap  --fstype swap --vgname=system  --size=8096  --name=swap1
logvol  /var  --fstype ext4 --vgname=system  --size=1 --grow  --name=var
EOF
```

Once all templates have been installed, run `/var/lib/symphony/cobbler/bin/install_all.sh`

###Libvirt templates
The following templates can be used on the Libvirt host to; create a QCOW2 image in your working directory, create a Libvirt XML config and define as a host.

For each template - replace the `symphonydir`, `symphonyprv` and `symphonybuild` variables with the working directory and libvirt network interface names of your cluster. 

To create a new template, run the script and include both required template name and cluster name for easy identification on a shared Libvirt environment, e.g.

```bash
[root@master1(calculon) build]# sh new_headnode.sh headnode5 mycluster
Formatting '/opt/vm/build/headnode5.mycluster.qcow2', fmt=qcow2 size=32212254720 encryption=off cluster_size=65536 lazy_refcounts=off 
Pool local refreshed
Domain headnode5.mycluster defined from /opt/vm/build/headnode5.mycluster.xml
```

* HPC headnode (/opt/vm/symphony-cluster/new_headnode.sh)

```bash
symphonydir=/opt/vm/symphony-cluster
symphonyprv=demo1prv
symphonybuild=demo1build
name=$1
cluster=$2
if [ -z $name ]; then
  echo "Please include name" >&2
  exit 1
fi

if [ -z $cluster ]; then
  echo "Please include cluster name" > &2
  exit 1
fi

if [ -f $symphonydir/$name.$cluster.qcow2 ]; then
  echo "$name already exists" >&2
  exit 1
fi

qemu-img create -f qcow2 $symphonydir/$name.$cluster.qcow2 30G

virsh pool-refresh local

cat << EOF > $symphonydir/$name.$cluster.xml
<domain type='kvm' id='2'>
  <name>$name.$cluster</name>
  <memory unit='KiB'>4194304</memory>
  <currentMemory unit='KiB'>4194304</currentMemory>
  <vcpu placement='static'>2</vcpu>
  <resource>
    <partition>/machine</partition>
  </resource>
  <os>
    <type arch='x86_64' machine='rhel6.4.0'>hvm</type>
    <boot dev='network'/>
    <boot dev='hd'/>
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
      <source file='/opt/vm/demo1/$name.$cluster.qcow2'/>
      <backingStore/>
      <target dev='vda' bus='virtio'/>
      <alias name='virtio-disk0'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x07' function='0x0'/>
    </disk>
    <controller type='usb' index='0'>
      <alias name='usb0'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x01' function='0x2'/>
    </controller>
    <controller type='pci' index='0' model='pci-root'>
      <alias name='pci.0'/>
    </controller>
    <interface type='bridge'>
      <source bridge='$symphonybuild'/>
      <model type='virtio'/>
      <alias name='net0'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x03' function='0x0'/>
    </interface>
    <interface type='bridge'>
      <source bridge='$symphonyprv'/>
      <model type='virtio'/>
      <alias name='net1'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x04' function='0x0'/>
    </interface>
    <serial type='pty'>
      <source path='/dev/pts/1'/>
      <target port='0'/>
      <alias name='serial0'/>
    </serial>
    <console type='pty' tty='/dev/pts/1'>
      <source path='/dev/pts/1'/>
      <target type='serial' port='0'/>
      <alias name='serial0'/>
    </console>
    <input type='mouse' bus='ps2'/>
    <input type='keyboard' bus='ps2'/>
    <graphics type='vnc' port='5900' autoport='yes' listen='127.0.0.1'>
      <listen type='address' address='127.0.0.1'/>
    </graphics>
    <video>
      <model type='cirrus' vram='16384' heads='1'/>
      <alias name='video0'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x02' function='0x0'/>
    </video>
    <memballoon model='virtio'>
      <alias name='balloon0'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x08' function='0x0'/>
    </memballoon>
  </devices>
  <seclabel type='none' model='none'/>
</domain>
EOF

virsh define $symphonydir/$name.$cluster.xml
```

* HPC Login or compute node (/opt/vm/symphony-cluster/new_node.sh)

```bash
symphonydir=/opt/vm/symphony-cluster
symphonyprv=demo1prv
symphonybuild=demo1build
name=$1
cluster=$2
if [ -z $name ]; then
  echo "Please include name" >&2
  exit 1
fi

if [ -z $cluster ]; then
  echo "Please include cluster name" > &2
  exit 1
fi

if [ -f $symphonydir/$name.$cluster.qcow2 ]; then
  echo "$name already exists" >&2
  exit 1
fi

qemu-img create -f qcow2 $symphonydir/$name.$cluster.qcow2 30G

virsh pool-refresh local

cat << EOF > $symphonydir/$name.$cluster.xml
<domain type='kvm' id='2'>
  <name>$name.$cluster</name>
  <memory unit='KiB'>4194304</memory>
  <currentMemory unit='KiB'>4194304</currentMemory>
  <vcpu placement='static'>2</vcpu>
  <resource>
    <partition>/machine</partition>
  </resource>
  <os>
    <type arch='x86_64' machine='rhel6.4.0'>hvm</type>
    <boot dev='network'/>
    <boot dev='hd'/>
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
      <source file='/opt/vm/demo1/$name.$cluster.qcow2'/>
      <backingStore/>
      <target dev='vda' bus='virtio'/>
      <alias name='virtio-disk0'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x07' function='0x0'/>
    </disk>
    <controller type='usb' index='0'>
      <alias name='usb0'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x01' function='0x2'/>
    </controller>
    <controller type='pci' index='0' model='pci-root'>
      <alias name='pci.0'/>
    </controller>
    <interface type='bridge'>
      <source bridge='$symphonybuild'/>
      <model type='virtio'/>
      <alias name='net0'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x03' function='0x0'/>
    </interface>
    <interface type='bridge'>
      <source bridge='$symphonyprv'/>
      <model type='virtio'/>
      <alias name='net1'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x04' function='0x0'/>
    </interface>
    <serial type='pty'>
      <source path='/dev/pts/1'/>
      <target port='0'/>
      <alias name='serial0'/>
    </serial>
    <console type='pty' tty='/dev/pts/1'>
      <source path='/dev/pts/1'/>
      <target type='serial' port='0'/>
      <alias name='serial0'/>
    </console>
    <input type='mouse' bus='ps2'/>
    <input type='keyboard' bus='ps2'/>
    <graphics type='vnc' port='5900' autoport='yes' listen='127.0.0.1'>
      <listen type='address' address='127.0.0.1'/>
    </graphics>
    <video>
      <model type='cirrus' vram='16384' heads='1'/>
      <alias name='video0'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x02' function='0x0'/>
    </video>
    <memballoon model='virtio'>
      <alias name='balloon0'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x08' function='0x0'/>
    </memballoon>
  </devices>
  <seclabel type='none' model='none'/>
</domain>
EOF

virsh define $symphonydir/$name.$cluster.xml
```

####Pre-build configuration
Before building the newly created virtual machine images, we will need to perform a few actions on both the symphony-director, symphony-directory and Libvirt host machines.

* From symphony-director

Firstly, ensure the newly created Cobbler templates have created successfully e.g. 

`$ cobbler system report --name headnode1`

Once templates have been verified - run `cobbler sync`.

* From symphony-directory

For each of the new hosts created, we will need to add an entry into FreeIPA to ensure successful realm join. 

For each host, add an entry using the hosts private IP address e.g.

`$ kinit admin (enter Secure Admin password)`

`$ ipa host-add headnode1.prv.demo1.compute.estate --ip-address 10.110.0.20`

* From symphony-director

Prepare the director to search for the MAC addresses of the newly created virtual machines: 

`$ metal hunter --cobblerinterface eth0`

Leave the session open and open a new session on the Libvirt host. 

* From the Libvirt host

Start each of the new Libvirt hosts with approximately 10-15 second gap and prepare to enter the host name on the symphony-director session. As each VM attempts to PXE boot, the symphony-director machine should pick up the address - enter the hostname and press enter to store the MAC address in the Cobbler database. 

Once all MAC addresses have been collected - run `cobbler sync` and reboot each of the virtual machines - they will all begin building. 