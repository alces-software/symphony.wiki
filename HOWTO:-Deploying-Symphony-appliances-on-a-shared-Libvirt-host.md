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

##Configuration files
###Symphony VM XML
####symphony-director
```bash
cat << EOF > /opt/vm/symphony-cluster/symphony-director.xml
<domain type='kvm'>
  <name>demo1-symphony-director</name>
  <memory unit='KiB'>4194304</memory>
  <currentMemory unit='KiB'>4194304</currentMemory>
  <vcpu placement='static'>2</vcpu>
  <os>
    <type arch='x86_64' machine='rhel6.4.0'>hvm</type>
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
      <source file='/opt/vm/symphony-cluster/symphony-director-v1.1.0.qcow2'/>
      <target dev='vda' bus='virtio'/>
    </disk>
    <controller type='usb' index='0'>
    </controller>
    <interface type='bridge'>
      <source bridge='demo1build'/>
      <model type='virtio'/>
    </interface>
    <interface type='bridge'>
      <source bridge='dmz'/>
      <model type='virtio'/>
    </interface>
    <interface type='bridge'>
      <source bridge='demo1prv'/>
      <model type='virtio'/>
    </interface>
    <interface type='bridge'>
      <source bridge='demo1mgt'/>
      <model type='virtio'/>
    </interface>
    <serial type='pty'>
      <target port='0'/>
    </serial>
    <console type='pty'>
      <target type='serial' port='0'/>
    </console>
    <input type='mouse' bus='ps2'/>
    <graphics type='vnc' port='-1' autoport='yes'/>
    <video>
      <model type='cirrus' vram='9216' heads='1'/>
    </video>
    <memballoon model='virtio'>
    </memballoon>
  </devices>
  <seclabel type='none'/>
</domain>
EOF
```

####symphony-app

```bash
cat << EOF > /opt/vm/symphony-cluster/symphony-app.xml
<domain type='kvm'>
  <name>demo1-symphony-app</name>
  <memory unit='KiB'>4194304</memory>
  <vcpu placement='static'>2</vcpu>
  <os>
    <type arch='x86_64' machine='rhel6.4.0'>hvm</type>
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
      <source file='/opt/vm/symphony-cluster/symphony-app-v1.1.0.qcow2'/>
      <target dev='vda' bus='virtio'/>
    </disk>
    <controller type='usb' index='0'>
    </controller>
    <interface type='bridge'>
      <source bridge='demo1build'/>
      <model type='virtio'/>
    </interface>
    <interface type='bridge'>
      <source bridge='demo1prv'/>
      <model type='virtio'/>
    </interface>
    <serial type='pty'>
      <target port='0'/>
    </serial>
    <serial type='tcp'>
      <source mode='bind' host='127.0.0.1' service='60067'/>
      <protocol type='raw'/>
      <target port='1'/>
    </serial>
    <console type='pty'>
      <target type='serial' port='0'/>
    </console>
    <input type='mouse' bus='ps2'/>
    <graphics type='vnc' port='-1' autoport='yes'/>
    <video>
      <model type='cirrus' vram='9216' heads='1'/>
    </video>
    <memballoon model='virtio'>
    </memballoon>
  </devices>
</domain>
EOF
```

####symphony-controller

```bash
cat << EOF > /opt/vm/symphony-cluster/symphony-controller.xml
<domain type='kvm'>
  <name>demo1-symphony-controller</name>
  <memory unit='KiB'>4194304</memory>
  <vcpu placement='static'>2</vcpu>
  <os>
    <type arch='x86_64' machine='rhel6.4.0'>hvm</type>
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
      <source file='/opt/vm/symphony-cluster/symphony-controller-v1.1.0.qcow2'/>
      <target dev='vda' bus='virtio'/>
    </disk>
    <controller type='usb' index='0'>
    </controller>
    <interface type='bridge'>
      <source bridge='demo1build'/>
      <model type='virtio'/>
    </interface>
    <interface type='bridge'>
      <source bridge='demo1prv'/>
      <model type='virtio'/>
    </interface>
    <serial type='pty'>
      <target port='0'/>
    </serial>
    <serial type='tcp'>
      <source mode='bind' host='127.0.0.1' service='60068'/>
      <protocol type='raw'/>
      <target port='1'/>
    </serial>
    <console type='pty'>
      <target type='serial' port='0'/>
    </console>
    <input type='mouse' bus='ps2'/>
    <graphics type='vnc' port='-1' autoport='yes'/>
    <video>
      <model type='cirrus' vram='9216' heads='1'/>
    </video>
    <memballoon model='virtio'>
    </memballoon>
  </devices>
</domain>
EOF
```

####symphony-directory

```bash
cat << EOF > /opt/vm/symphony-cluster/symphony-directory.xml
<domain type='kvm'>
  <name>demo1-symphony-directory</name>
  <memory unit='KiB'>4194304</memory>
  <currentMemory unit='KiB'>4194304</currentMemory>
  <vcpu placement='static'>2</vcpu>
  <os>
    <type arch='x86_64' machine='rhel6.4.0'>hvm</type>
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
      <source file='/opt/vm/symphony-cluster/symphony-directory-v1.1.0.qcow2'/>
      <target dev='vda' bus='virtio'/>
    </disk>
    <controller type='usb' index='0'>
    </controller>
    <interface type='bridge'>
      <source bridge='demo1build'/>
      <model type='virtio'/>
    </interface>
    <interface type='bridge'>
      <source bridge='demo1prv'/>
      <model type='virtio'/>
    </interface>
    <serial type='pty'>
      <target port='0'/>
    </serial>
    <serial type='tcp'>
      <source mode='bind' host='127.0.0.1' service='4539'/>
      <protocol type='raw'/>
      <target port='1'/>
    </serial>
    <console type='pty'>
      <target type='serial' port='0'/>
    </console>
    <input type='mouse' bus='ps2'/>
    <graphics type='vnc' port='-1' autoport='yes'/>
    <video>
      <model type='cirrus' vram='9216' heads='1'/>
    </video>
    <memballoon model='virtio'>
    </memballoon>
  </devices>
</domain>
EOF
```

###symphony-gateway

```bash
cat << EOF > /opt/vm/symphony-cluster/symphony-gateway.xml
<domain type='kvm'>
  <name>demo1-symphony-gateway</name>
  <memory unit='KiB'>4194304</memory>
  <currentMemory unit='KiB'>4194304</currentMemory>
  <vcpu placement='static'>2</vcpu>
  <os>
    <type arch='x86_64' machine='rhel6.4.0'>hvm</type>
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
      <source file='/opt/vm/symphony-cluster/symphony-gateway-v1.1.0.qcow2'/>
      <target dev='vda' bus='virtio'/>
    </disk>
    <controller type='usb' index='0'>
    </controller>
    <interface type='bridge'>
      <source bridge='demo1build'/>
      <model type='virtio'/>
    </interface>
    <interface type='bridge'>
      <source bridge='demo1build'/>
      <model type='virtio'/>
    </interface>
    <interface type='bridge'>
      <source bridge='demo1prv'/>
      <model type='virtio'/>
    </interface>
    <interface type='bridge'>
      <source bridge='demo1dmz'/>
      <model type='virtio'/>
    </interface>
    <interface type='bridge'>
      <source bridge='dmz'/>
      <model type='virtio'/>
    </interface>
    <serial type='pty'>
      <target port='0'/>
    </serial>
    <serial type='tcp'>
      <source mode='bind' host='127.0.0.1' service='60069'/>
      <protocol type='raw'/>
      <target port='1'/>
    </serial>
    <console type='pty'>
      <target type='serial' port='0'/>
    </console>
    <input type='mouse' bus='ps2'/>
    <graphics type='vnc' port='-1' autoport='yes'/>
    <video>
      <model type='cirrus' vram='9216' heads='1'/>
    </video>
    <memballoon model='virtio'>
    </memballoon>
  </devices>
</domain>
EOF
```

####symphony-monitor

```bash
cat << EOF > /opt/vm/symphony-cluster/symphony-monitor.xml
<domain type='kvm'>
  <name>demo1-symphony-monitor</name>
  <memory unit='KiB'>4194304</memory>
  <currentMemory unit='KiB'>4194304</currentMemory>
  <vcpu placement='static'>2</vcpu>
  <os>
    <type arch='x86_64' machine='rhel6.4.0'>hvm</type>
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
      <source file='/opt/vm/symphony-cluster/symphony-monitor-v1.1.0.qcow2'/>
      <target dev='vda' bus='virtio'/>
    </disk>
    <controller type='usb' index='0'>
    </controller>
    <interface type='bridge'>
      <source bridge='demo1build'/>
      <model type='virtio'/>
    </interface>
    <interface type='bridge'>
      <source bridge='demo1mgt'/>
      <model type='virtio'/>
    </interface>
    <serial type='pty'>
      <target port='0'/>
    </serial>
    <console type='pty'>
      <target type='serial' port='0'/>
    </console>
    <input type='mouse' bus='ps2'/>
    <graphics type='vnc' port='-1' autoport='yes'/>
    <video>
      <model type='cirrus' vram='9216' heads='1'/>
    </video>
    <memballoon model='virtio'>
    </memballoon>
  </devices>
</domain>
EOF
```

####symphony-repo

```bash
cat << EOF > /opt/vm/symphony-cluster/symphony-repo.xml
<domain type='kvm'>
  <name>demo1-symphony-repo</name>
  <memory unit='KiB'>4194304</memory>
  <currentMemory unit='KiB'>4194304</currentMemory>
  <vcpu placement='static'>2</vcpu>
  <os>
    <type arch='x86_64' machine='rhel6.4.0'>hvm</type>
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
      <source file='/opt/vm/symphony-cluster/symphony-repo-v1.1.0.qcow2'/>
      <target dev='vda' bus='virtio'/>
    </disk>
    <disk type='file' device='disk'>
      <driver name='qemu' type='qcow2'/>
      <source file='/opt/vm/symphony-cluster/symphony-repo-v1.1.0-pulp.qcow2'/>
      <target dev='vdb' bus='virtio'/>
    </disk>
    <disk type='file' device='disk'>
      <driver name='qemu' type='qcow2'/>
      <source file='/opt/vm/symphony-cluster/symphony-repo-v1.1.0-mongo.qcow2'/>
      <target dev='vdc' bus='virtio'/>
    </disk>
    <controller type='usb' index='0'>
    </controller>
    <interface type='bridge'>
      <source bridge='demo1build'/>
      <model type='virtio'/>
    </interface>
    <serial type='pty'>
      <target port='0'/>
    </serial>
    <console type='pty'>
      <target type='serial' port='0'/>
    </console>
    <input type='mouse' bus='ps2'/>
    <graphics type='vnc' port='-1' autoport='yes'/>
    <video>
      <model type='cirrus' vram='9216' heads='1'/>
    </video>
    <memballoon model='virtio'>
    </memballoon>
  </devices>
</domain>
EOF
```

####symphony-storage

```bash
cat << EOF > /opt/vm/symphony-cluster/symphony-storage.xml
<domain type='kvm'>
  <name>demo1-symphony-storage</name>
  <memory unit='KiB'>4194304</memory>
  <currentMemory unit='KiB'>4194304</currentMemory>
  <vcpu placement='static'>2</vcpu>
  <os>
    <type arch='x86_64' machine='rhel6.4.0'>hvm</type>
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
      <source file='/opt/vm/symphony-cluster/symphony-storage-v1.1.0.qcow2'/>
      <target dev='vda' bus='virtio'/>
    </disk>
    <controller type='usb' index='0'>
    </controller>
    <interface type='bridge'>
      <source bridge='demo1build'/>
      <model type='virtio'/>
    </interface>
    <serial type='pty'>
      <target port='0'/>
    </serial>
    <serial type='tcp'>
      <source mode='bind' host='127.0.0.1' service='60070'/>
      <protocol type='raw'/>
      <target port='1'/>
    </serial>
    <console type='pty'>
      <target type='serial' port='0'/>
    </console>
    <input type='mouse' bus='ps2'/>
    <graphics type='vnc' port='-1' autoport='yes'/>
    <video>
      <model type='cirrus' vram='9216' heads='1'/>
    </video>
    <memballoon model='virtio'>
    </memballoon>
  </devices>
</domain>
EOF
```

###Symphony Libvirt Network XML

####Build network

```bash
cat << EOF > /opt/vm/symphony-cluster/demo1build.xml
<network>
  <name>demo1build</name>
    <bridge name='demo1build' stp='on' delay='0' />
</network>
EOF
```

####Management network

```bash
cat << EOF > /opt/vm/symphony-cluster/demo1mgt.xml
<network>
  <name>demo1dmz</name>
    <bridge name='demo1dmz' stp='on' delay='0' />
</network>
EOF
```

####Cluster DMZ network

```bash
cat << EOF > /opt/vm/symphony-cluster/demo1dmz.xml
<network>
  <name>demo1dmz</name>
    <bridge name='demo1dmz' stp='on' delay='0' />
</network>
EOF
```

####Cluster private network

```bash
cat << EOF > /opt/vm/symphony-cluster/demo1prv.xml
<network>
  <name>demo1prv</name>
    <bridge name='demo1prv' stp='on' delay='0' />
</network>
EOF
```