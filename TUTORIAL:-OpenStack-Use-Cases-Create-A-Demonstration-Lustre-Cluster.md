#OpenStack Use Cases - Create a demonstration Lustre cluster
* Shared filesystem required for multiple virtual machines running in the Cloud environment

##Prerequisites
1. [OpenStack Environment Access](https://github.com/alces-software/symphony/wiki/TUTORIAL%3A-OpenStack-Environment-Access)
2. [OpenStack User Networking Setup](https://github.com/alces-software/symphony/wiki/TUTORIAL%3A-OpenStack-User-Networking-Setup)
3. [Launching OpenStack Instances](https://github.com/alces-software/symphony/wiki/TUTORIAL:-Launching-OpenStack-Instances)

##Notes
* As of OpenStack Kilo, there is no method to share a Cinder volume between two virtual machines - as such, a HA configuration is not possible at present

Once the above prerequisites have been met, to create a basic Lustre filesystem we will need to create the following instances. The following tutorial uses the standard [CentOS 6 Cloud image](http://cloud.centos.org/centos/6/images/CentOS-6-x86_64-GenericCloud-1508.qcow2)

* 1 x Lustre Object Storage Server: `oss1`
  * User preference on VM size
  * Attach 1 x 10GB volume to instance [OST]
  * Floating IP assigned to access and configure
  * Assigned to user network e.g. `10.12.0.20`
* 1 x Lustre Metadata Server: `mds1`
  * User preference on VM size
  * Attach 1 x 10GB volume to instance [MDT]
  * Floating IP assigned to access and configure
  * Assigned to user network e.g. `10.12.0.10` 
* 1 x Lustre client: `node1`
  * User preference on VM size. Can be existing compute instance
  * Floating IP assigned to access and configure
  * Assigned to user network e.g. `10.12.0.30`

##On all hosts
Ensure hostnames are resolvable, either using a DNS server or adding entries into each hosts `/etc/hosts` file.

##Lustre Metadata Server
###Prepare MDS
To prepare the Lustre MDS node, perform the following actions with a privileged user on the MDS node: 

**Update packages and restart**

`$ yum update -y`

`$ yum install -y yum-plugin-priorities`

`$ shutdown -r now`

**Verify release**

```
$ cat /etc/issue
CentOS release 6.7 (Final)
```

**Create the Lustre repo**
```
cat << EOF > /etc/yum.repos.d/intel-lustre.repo
[lustre-server]
name=Lustre latest maintenance release (server)
baseurl=https://s3-eu-west-1.amazonaws.com/repos.alces-software.com/lustre/intel/2.3.0.0/server/el6/
enabled=1
priority=2
gpgcheck=0
skip_if_unavailable=1

[lustre-e2fsprogs]
name=Lustre latest e2fsprogs spin
baseurl=https://downloads.hpdd.intel.com/public/e2fsprogs/latest/el6/
enabled=1
priority=2
gpgcheck=0
skip_if_unavailable=1
EOF
```

**Update e2fsprogs**

`$ yum update -y`

**Install Lustre kernel**

`$ yum install -y kernel`

**Install Lustre**

`$ yum install -y lustre`

**Disable iptables**

`$ chkconfig iptables off`

**Restart the MDS node ready for Lustre formatting**

`$ shutdown -r now`
 
###Formatting MDS node
With our 10GB volume attached to `/dev/vdX`, we can begin formatting the Lustre Metadata Server

**Add the Lustre configuration file and some base options**
```
cat << EOF > /etc/modprobe.d/lustre.conf
options lnet networks=tcp0(eth0)
options ost oss_num_threads=96
options mdt mds_num_threads=96
EOF
```

**Format the metadata target volume**

`$ mkfs.lustre --index=0 --mgs --mdt --fsname=lustre --reformat /dev/vdb`

**Create a directory to mount the MDT volume to**

`$ mkdir -p /mnt/lustre/mdt`

**Mount the MDT volume**

`$ mount -t lustre /dev/vdb`

##Lustre Object Storage Server
###Prepare OSS
To prepare the Lustre OST node, perform the following actions as a privileged user on the OSS node: 

**Update packages and restart**

`$ yum update -y`

`$ yum install -y yum-plugin-priorities`

`$ shutdown -r now`

**Verify release**

```
$ cat /etc/issue
CentOS release 6.7 (Final)
```

**Create the Lustre repo**
```
cat << EOF > /etc/yum.repos.d/intel-lustre.repo
[lustre-server]
name=Lustre latest maintenance release (server)
baseurl=https://s3-eu-west-1.amazonaws.com/repos.alces-software.com/lustre/intel/2.3.0.0/server/el6/
enabled=1
priority=2
gpgcheck=0
skip_if_unavailable=1

[lustre-e2fsprogs]
name=Lustre latest e2fsprogs spin
baseurl=https://downloads.hpdd.intel.com/public/e2fsprogs/latest/el6/
enabled=1
priority=2
gpgcheck=0
skip_if_unavailable=1
EOF
```

**Update e2fsprogs**

`$ yum update -y`

**Install Lustre kernel**

`$ yum install -y kernel`

**Install Lustre**

`$ yum install -y lustre`

**Disable iptables**

`$ chkconfig iptables off`

**Restart the OSS node ready for Lustre formatting**

`$ shutdown -r now`
 
###Formatting OSS node
With our 10GB volume attached to `/dev/vdX`, we can begin formatting the Lustre Object Storage Server

**Add the Lustre configuration file and some base options**
```
cat << EOF > /etc/modprobe.d/lustre.conf
options lnet networks=tcp0(eth0)
options ost oss_num_threads=96
options mdt mds_num_threads=96
EOF
```

**Format the initial Object Storage Target volume**

`$ mkfs.lustre --index=0 --mgsnode=<MDSIP>@tcp0 --fsname=lustre --ost --reformat /dev/vdb`

**Create a directory to mount the OST volume to**

`$ mkdir -p /mnt/lustre/ost1`

**Mount the OST volume**

`$ mount -t lustre /dev/vdb /mnt/lustre/ost1`

***Note:*** The OSS steps can be repeated to add additional OSS nodes if required

###Adding additional OSTs
To add an additional OST, attach a new volume to the instance and note down the device ID e.g. `/dev/vdc`. 

From the OSS node, format and bring the new OST into service

**Format the volume**

`$ mkfs.lustre --index=1 --mgsnode=<MGSIP>@tcp0 --fsname=lustre --ost --reformat /dev/vdc`

**Create directory to mount new OST to**

`$ mkdir -p /mnt/lustre/ost2`

**Mount OST to newly created directory**

`$ mount -t lustre /dev/vdc /mnt/lustre/ost2`

**Verify additional space available from our Lustre client node**

`$ lfs df -h`

##Lustre Client
###Prepare client
This example will set up a Lustre client using a RHEL6-base node - other distributions e.g. CentOS7 can be configured as Lustre clients if required. 

**Update packages and restart**

`$ yum update -y`

`$ shutdown -r now`

**Verify release**

```
$ cat /etc/issue
CentOS release 6.7 (Final)
```

**Create the Lustre repo**
```
cat << EOF > /etc/yum.repos.d/intel-lustre.repo
[lustre-client]
name=Lustre latest maintenance release (client)
baseurl=https://s3-eu-west-1.amazonaws.com/repos.alces-software.com/lustre/intel/2.3.0.0/client/el6/
enabled=1
priority=2
gpgcheck=0
skip_if_unavailable=1

[lustre-extra]
name=Alces Lustre extras
baseurl=https://s3-eu-west-1.amazonaws.com/repos.alces-software.com/lustre/intel/2.3.0.0/extra/el6
enabled=1
priority=1
gpgcheck=0
skip_if_unavailable=1
```

**Install Lustre kernel**

`$ yum install -y kernel`

**Install Lustre client**

`$ yum install -y lustre-client`

**Restart the Lustre client**

`$ shutdown -r now`
 
###Mounting Lustre
To mount the Lustre filesystem from our client node, perform the following: 

**Create a directory to mount Lustre to**

`$ mkdir -p /mnt/lustre`

**Mount Lustre using the MDS IP address**

`$ mount -t lustre <MDSIP>@tcp0:/lustre /mnt/lustre`

We can now see our Lustre filesystem from the Lustre client

```
$ df -h
Filesystem            Size  Used Avail Use% Mounted on
/dev/vda1             7.8G  1.1G  6.3G  15% /
tmpfs                 939M     0  939M   0% /dev/shm
mds1@tcp0:/lustre
                       40G   91M   37G   1% /mnt/lustre
```

##Basic Lustre usage
###Create striped directories 
Creating striped directories allows us to maximise performance depending on the output. For larger writes, use the largest stripe-count possible. Most of the default striping settings are recommended - but we can adjust the `stripe-count` setting - which decides the number of OSTs (disks) a file will exist on. 

Using the Lustre client node, navigate to the Lustre filesystem directory, and create a new folder

`$ cd /mnt/lustre`

`$ mkdir largefiles`

We are optimizing for large file outputs, so we want to gain maximum bandwidth using all of the available OSTs. To view the available OSTs, use the `lfs` function

```
$ lfs df -h
UUID                       bytes        Used   Available Use% Mounted on
lustre-MDT0000_UUID         7.1G       45.6M        6.6G   1% /mnt/lustre[MDT:0]
lustre-OST0000_UUID        19.5G       45.0M       18.5G   0% /mnt/lustre[OST:0]
lustre-OST0001_UUID        19.5G       45.1M       18.5G   0% /mnt/lustre[OST:1]

filesystem summary:        39.1G       90.1M       37.0G   0% /mnt/lustre
```

Our filesystem is configured with 2 OSTs (disks), so we want to ensure our file is writen across all available OSTs for maximum performance. 

To set the `stripe-count` of our `largefiles` directory, run the following: 

`$ lfs setstripe largefiles --count 2`

Verify the stripe count using `lfs getstripe <dir>`

Create a file in the new directory, and verify Lustre is correctly distributing the file across the available OSTs

`$ dd if=/dev/zero of=/mnt/lustre/largefiles/mybigfile bs=500M count=1`

```
$ lfs df -h
UUID                       bytes        Used   Available Use% Mounted on
lustre-MDT0000_UUID         7.1G       45.6M        6.6G   1% /mnt/lustre[MDT:0]
lustre-OST0000_UUID        19.5G      295.0M       18.2G   2% /mnt/lustre[OST:0]
lustre-OST0001_UUID        19.5G      295.1M       18.2G   2% /mnt/lustre[OST:1]

filesystem summary:        39.1G      590.1M       36.5G   2% /mnt/lustre
```

We can see our file has been split across the 2 available Lustre Object Storage Targets. 
