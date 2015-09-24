#Customising images at boot with Cloudinit
The cloudinit utility allows us to provide instructions to the machine upon first boot, enabling us to perform automated customizations and installations on cloudinit enabled hosts using standard YAML format. 

Most cloud-ready distribution images come with the cloudinit utility pre-installed, or optionally if you are [creating your own image](#https://github.com/symphony/wiki/TUTORIAL%3A-Build-OpenStack-Ready-Images) - the `cloud-init` package can be installed via the appropriate package installation tool.

Cloudinit config files are distribution agnostic, the same cloudinit script will work across any cloud-init enabled distribution. 

##Cloudinit and OpenStack
We can provide cloudinit config files to OpenStack instances through both CLI and GUI methods to customize our instances. 

###[[images/Prerequisites.png]]Prerequisites
1. [OpenStack Environment Access](https://github.com/alces-software/symphony/wiki/TUTORIAL%3A-OpenStack-Environment-Access)
2. [OpenStack User Networking Setup](https://github.com/alces-software/symphony/wiki/TUTORIAL%3A-OpenStack-User-Networking-Setup)
3. [Launching OpenStack Instances](https://github.com/alces-software/symphony/wiki/TUTORIAL%3A-Launching-OpenStack-Instances)

###[[images/CreatingInstance.png]] Cloudinit via Horizon
When [launching an instance via Horizon](https://github.com/alces-software/symphony/wiki/TUTORIAL%3A-Launching-OpenStack-Instances#-creating-an-instance-via-horizon), the `Post Creation -> Customization Source` option allows us to either upload a cloud-init config file saved locally on our workstation, or enter cloud-init config YAML into the text entry box: 
[[images/Horizon-Cloudinit.png]]

###[[images/BuildingImages.png]] Cloudinit via CLI
If we are [creating an instance via CLI](https://github.com/alces-software/symphony/wiki/TUTORIAL%3A-Launching-OpenStack-Instances#-creating-an-instance-via-cli), we can also provide a cloud-init config file. In the case of the example we have saved our cloud-init config file in `/users/alces-user/cloud-init`. We can then user the `--user-data` option in our `nova boot` command to provide the cloud-init config file, e.g.: 

```
nova boot --image centos7 \
--flavor 2 \
--user-data /users/alces-user/cloud-init \
mytestvm
```


##Example 1 - Users and groups
We can users and groups on first boot of any cloud-init enabled host with a number of options. 
The following cloudinit file will create two users; `fred`, and `wilma`. 

`fred` will be nominated the default user for the instance - allowing login via the nominated OpenStack keystone keypair, together with passwordless sudo rights. The `wilma` user will be created, with an optional SSH key - `wilma` has no sudo or admin rights. If SSH key insertion is not possible, plain text passwords can be provided to users. 

```
#cloud-config
users:
  - name: fred #UNIX username
    sudo: ['ALL=(ALL) NOPASSWD:ALL'] #setup sudo privileges if required
  - name: wilma
    ssh-authorized-keys: #insert SSH keys to enable passwordless access
      - [insert key]
    plain_text_password: 'bedrock' #provide a password, very insecure, use SSH keys where possible
```

We can also create groups, and optionally add members to the created groups. The following will create two groups; `admins` and `research` - and place the designated users into the created groups. 

```
groups:
  - admins: [fred]
  - research: [fred,wilma]
```

##Example 2 - Installing packages
The cloudinit utility can be used to perform package installations through the distributions package manager, e.g `yum` or `apt-get` - providing the package exists for the particular distribution. 

Most Cloud-ready images are bare minimal installs with very few packages installed. We can install packages such as the `vim` text editor. We can also optionally instruct cloud-init to update the packages and repositories currently installed. 

```
#cloud-config
package_upgrade: true #optionally update packages and repos prior to installation
packages:
  - vim
  - package2 #provide additional packages required
```

###RHEL epel-release
The cloudinit utility allows us to run bash commands, allowing additional user commands to run - to install the RHEL epel-release repository: 

```
#cloud-config
runcmd: [yum install -y epel-release]
```

###Install packages with an Alces Clusterware image
An image with the [Alces clusterware](https://github.com/alces-software/clusterware) set of tools pre-loaded can be used in conjunction with cloud-init to install applications on first boot, for example we can install the `memtester` application with: 

```
#cloud-config
runcmd: [alces, pa, inst, apps/memtester/4.3.0]
```

###Installing applications with Cloudinit (no Alces Clusterware)
In the scenario the Alces Clusterware toolkit is not required, or a piece of software does not exist in the application repository etc, an OpenStack image can quickly be deployed and customised with the chosen application using Cloudinit to create a one-time use image. 

There are several ways of performing application installations depending on the complexity of the install. To download, compile and install the `memtester` application from source, we could do it in either of the following ways: 

```
#cloud-config
packages: 
  - wget
  - tar
  - gcc
runcmd:
  - wget -P /tmp/ http://pyropus.ca/software/memtester/old-versions/memtester-4.3.0.tar.gz
  - sudo tar -zxvf /tmp/memtester-4.3.0.tar.gz
  - make
  - make install
```

```
#cloud-config
packages:
  - wget
  - tar 
  - gcc
write_files: 
  - content: |
	#!/bin/bash
	wget -P /tmp/ http://pyropus.ca/software/memtester/old-versions/memtester-4.3.0.tar.gz
	tar -zxvf /tmp/memtester-4.3.0.tar.gz
	cd memtester-4.3.0
	make
	make install
    path: /home/centos/memtester.sh
    permissions: 0755
runcmd:
  - su -l centos ./memtester.sh
```

##Example 3 - Writing files
We can also write files such as scripts or configuration files using cloud-init. We can write a README file to the `fred` home directory with: 

```
#cloud-config
write_files:
  - path: /home/users/fred/README.md
    content: |
      ==== Fred instructions ====
      1. Write some instructions!
      ===========================
```

##Further reading
The above examples are a demonstration of the many customisations available via the cloud-init utility, for additional features - refer to the available cloud-init documentation

* [Cloud-init documentation](https://cloudinit.readthedocs.org/en/latest/)
* [OpenStack user data](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux_OpenStack_Platform/4/html/End_User_Guide/user-data.html)

