#Using Object Storage with OpenStack
One of the [storage types](https://github.com/alces-software/symphony/wiki/OVERVIEW%3A-OpenStack-Storage) we can use with our OpenStack compute instances is *object storage*.

***Typical use cases for object storage include:***
* Unstructured data (large data sets, media, backups and archives)
* Backps of structured data (databases, logs)

***When object storage should be used:***
* Storing large data sets and reference data
* Storing job results and output data
* Backups and archive of important files

***Disadvantages of object storage:***
* Not a filesystem - no direct access to files, must be pulled to local disk then re-uploaded
* Typically lower performance than block storage volumes/local ephemeral disk

Object storage is accessed through the available APIs associated with the object storage solution of choice - typical deployments of object storage solutions for an OpenStack environment include [OpenStack Swift](http://docs.openstack.org/developer/swift/) and [Ceph](http://ceph.com). 

Unlike a filesystem, an object storage solution uses "containers" or "buckets" - many hundreds of containers can exists with objects in each container; each "container" or "bucket" is created from inside a non-user-facing "pool". 

The following guide will detail some of the methods and options available for using an object store in conjunction with your compute instance. 

##[[images/Prerequisites.png]]Prerequisites
1. [OpenStack Environment Access](https://github.com/alces-software/symphony/wiki/TUTORIAL%3A-OpenStack-Environment-Access)
2. [OpenStack User Networking Setup](https://github.com/alces-software/symphony/wiki/TUTORIAL%3A-OpenStack-User-Networking-Setup)
3. [Launching OpenStack Instances](https://github.com/alces-software/symphony/wiki/TUTORIAL%3A-Launching-OpenStack-Instances)

Object storage can typically be accessed from anywhere via API/HTTPS - as such, we do not always need an instance to access our data. 

#[[images/BuildingImages.png]] Command Line Tools
An Alces OpenStack environment is installed with the `swift` and `s3cmd` utilities by default, allowing users to access the object store via command-line. 

##Swift Client
Some useful commands for interacting with the object store using the Swift client include:

List
```
swift list #lists all available container names
swift list $CONTAINER #lists contents of specified container
```


