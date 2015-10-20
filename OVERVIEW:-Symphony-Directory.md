#Symphony Directory
The Symphony Directory machine is responsible for both user management and private network DNS using the FreeIPA software. The standard appliance build will complete the necessary basic configuration required. 

Symphony Directory should be used to both add users to the shared environment, as well as add new private network host entries. 

##Connected networks
The symphony-directory machine must reside on the following networks: 

* Build (eth0)
* Prv (eth1)

##Useful tips
A few useful tips for interacting with the symphony-directory machine: 

* Add a new user to the shared environment and add to group `ClusterUsers`

`$ ipa user-add barney --first Barney --last Flinstone --random`
`$ ipa group-add-member ClusterUsers --users barney`

* Add a new host - use the private network (10.110.X.X) IP address from `cobbler system report --name <nodename>`

`$ ipa host-add vnode1.prv.mycluster.compute.estate --ip-address 10.110.5.51`