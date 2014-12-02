# Customizing the default cobbler kickstarts with ksmeta

The default cobbler kickstarts provided with symphony support multiple kickstart metadata, these are described below.

* alceshpcmachine
 - The machinetype to use when using the alces hpc stack puppet modules
 - Typical Values
    - alceshpcmachine=headnodemachine
    - alceshpcmachine=computemachine
    - alceshpcmachine=loginmachine
    - alceshpcmachine=storagemachine

* disklayout
 - Force the disklayout template, templates are installed in /var/lib/cobbler/snippers/symphony/disklayouts. NB When setting this you may also want to set 'disk1'
 - By default the 'auto' disklayout is used
 - Typical Values for 'disklayout'
    - disklayout=default
    - disklayout=headnode

* disk1
 - When using one of the builtin disklayouts, use 'disk1' to set the system disk.
 - By default this will be set to 'sda'
 - Typical Values for 'disk1'
    - disk1=sda
    - disk1=vda

* serial
 - When using one of the builtin disklayouts, setting 'serial' will add bootloader configure lines to allow boot messages to appear on the serial console. 
 - By default this will be left blank allowing the system to console to the primary console only
 - Typical Values for 'serial'
    - serial=ttyS0,115200n8 (com1 115200 8n1)

* skip_puppet
 - Setting this to any value will skip the automatic puppet run on the symphony environment (but will still configure puppet itself)

* skip_network
 - Don't make any attempts to configure networking (by default anaconda will always attempt to configure the primary build interface)
