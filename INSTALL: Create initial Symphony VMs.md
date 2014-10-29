# Creating the virtual machines for symphony

Configure VM Host to begin installation of Symphony Deployment Platform trio.

* Install OZ onto temporary host - ensure oz >= v0.13

`yum -y install oz `

* Clone alces-symphony (oztemplates for now) repository

`git clone https://github.com/alces-software/oztemplates.git`

_**TODO**: Wrap up all OZ templates/cfg into alces-symphony repo_

* Modify `oztemplates/config/oz.cfg` to suit requirements, mainly `bridge_name` and `output_dir`

* Switch to `oztemplates/centos/7.0/` and run vm creator script as root.

`sudo ./symphony_create.sh`

TODO: Wrap up adding Networks and Drives post creation in symphony_create.sh script.
* Define secondary Network for `symphony-director` in `alces-director.xml`:

`    <interface type="bridge">
      <source bridge="dmz"/>
      <model type="virtio"/>
    </interface>`

_NOTE: This step is not essential - it is possible to perform later if VMs are being moved at a later date before Repos are synced._
* Create and add data disk for `symphony-repo` and define in `alces-repo.xml`
* Define in `alces-repo.xml`:

`     <disk device="disk" type="file">
      <target bus="virtio" dev="vdb"/>
      <source file="/opt/vm2/symphony-repo-data.qcow2"/>
      <driver type="qcow2" name="qemu"/>
    </disk>`

* Create disk in your defined storage pool as set during the initial configuration (possibly `/var/lib/libvirt/images`)

`qemu-img create -f qcow2 -o preallocation=metadata /var/lib/libvirt/images/alces-repo-data.qcow2 80G`

* Define images in virsh from `.xml` files - run this for `alces-director.xml`, `alces-repo.xml`, `alces-monitor.xml`.

`virsh define alces-director.xml`
