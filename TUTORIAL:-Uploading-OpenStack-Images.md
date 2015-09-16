#Uploading images to OpenStack Glance
Now that our image has been prepared for use with the private Cloud - we can upload it to the OpenStack Glance image registry via *either* CLI or GUI upload. 

This guide assumes appropriate access has been granted to either the OpenStack Horizon dashboard or a suitable host via SSH. 

##[[images/BuildingImages.png]] Upload via command line
SSH to the login node of the OpenStack environment using the provided credentials, and source the appropriate OpenStack RC file to begin using OpenStack services (e.g. `. OpenStackRC.sh`. 
If no RC file is available, please contact your system administrator for assistance with obtaining the appropraite OpenStack RC file. 

Using the `scp` function, we have uploaded our previously created image to our home directory, located at `/users/<username>/centos7.1.qcow2`

To upload the image to the Glance image registry, run the following: 
```
glance image-create \
--name centos7.1 \
--file /users/<username>/centos7.1.qcow2 \
--container-format bare \
--disk-format qcow2 \
--min-disk 8 \
--min-ram 1024 \
--property architecture=x86_64 \
--property os_distro=centos \
--property os_version=7.1 \
--progress
```

The `glance image-create` tool allows us to set many different variables when creating or modifying an image: 

| Option | Purpose |
| :---: | --- |
| `--name` | The image name stored in the Glance registry |
| `--file` | The location of the image file. Use `--location URL` to create an image from a web URL |
| `--container-format` | Specify a container format, used for specialist container types e.g. EC2 `ami` |
| `--disk-format` | The disk format of the image file, our demo uses the `QCOW2` disk format |
| `--min-disk` | The minimum disk space required to boot the image. We recommend setting at least 8GB, although some distributions can use boot with considerably less. |
| `--min-ram` | The minimum memory required to boot and run the image. We recommend at least 512MB. |
| `--property` | The property option is used to provide metadata stored in the Glance image registry and helps to provide users with additional information about the image. |

Once the image upload has completed, we can check the status and verify successful upload, ready for use via the `glance image-list` command. 

##[[images/CreatingInstance.png]] Upload via Horizon
Once logged into the OpenStack Horizon interface, navigate to the `Compute->Images` page - a list of currently available images will be shown. To begin uploading the new image, press the Create Image button. 
To upload our previously made image, use the following options: 

| Option | Reccomended setting |
| :---: | --- |
| Name | User preference |
| Description | Enter a brief description of the image along with any customizations made to the image |
| Image source | `Image location` can be used to upload from a web URL, `Image file` can be used to upload from local machine |
| Image file/location | Choose the location of the QCOW2 file |
| Format | `QCOW2 - QEMU Emulator` |
| Architecture | `X86_64` |
| Minimum Disk (GB) | `8` |
| Minimum RAM (MB) | `1024` |

The image will appear in the Glance image list once successfully uploaded. 
