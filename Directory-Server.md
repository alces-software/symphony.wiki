## FreeIPA directory server using Symphony & Centos7 base image

* Configure clean build via symphony cobbler
 - eth0: symphony management network (dhcp)
 - eth1: ipa managed internal domain network (pref nodhcp)
 - important cobbler system values
    - dns and gateway to that of the internal domain network
    - hostname to FQDN on internal domain network 
* 