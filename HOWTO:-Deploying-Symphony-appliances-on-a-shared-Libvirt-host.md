#Deploying Symphony appliances on a shared Libvirt host
For development purposes etc, the appliances can be deployed using isolated libvirt networks on a shared Libvirt host. 

We will need to create several isolated libvirt networks to support the Symphony appliance environment: 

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

##Obtaining, configuring and installing Symphony appliances
Either download from S3 or copy a local copy of the Symphony appliance QCOW tar ball and Symphony appliance configuration file folder and place them in your working directory. 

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