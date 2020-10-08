# Introduction
MicroStack is a full OpenStack in a single snap package. OpenStack is a collection of open source projects designed to work together to form a basis of a cloud computing platform. OpenStack can be used for both: private and public clouds. Itself, MicroStack provides a single or multi-node OpenStack deployment which can run directly on any workstation. Also, MicroStack is an OpenStack in a **snap** which means that all OpenStack services and supporting libraries are packaged together in a single package which can be easily installed, upgraded or removed. MicroStack includes all keys OpenStack Components:
* **Keystone:** Is an OpenStack service that provides API client authentication, service discovery, and distributed multi-tenant authorization by implementing OpenStack's Identity API. _**Reference:**_ _https://docs.openstack.org/keystone/latest/_
* **Cinder:** Cinder is the OpenStack Block Storage service for providing volumes to Nova virtual machines, Ironic bare metal hosts, containers and more. As an end user, Ciner can be used for creating and managing volumes using the Horizon user interface, command line tools such the OpenStack SDK or Python OpenStack client, or by directly using the REST API. _**Reference:**_ _https://docs.openstack.org/cinder/latest/_
* **Nova:** Is the core component of the OpenStack cloud computing platform, and is therefore used to provision and control cloud computing systems. OpenStack compute service relies on other services to achieve this functionality **(1)** Identity service for authentication and authorization to access all the required OpenStack services, **(2)** Image service to provision the images to be used by the compute instances, **(3)** Networking service to provide the physical and virtual networks that the compute instances connect to **(4)** Placement service for resource and resource-usage tracking.
* **Neutron:** Usted to create and manage network and/or sub-networks. during instance creation, the OpenStack networking service interacts with the compute service to create network interfaces and provide the required connectivity to the compute instances.
* **Glance:** Provides a RESTful API that enables an OpenStack user to register, discover, provision and store VM images, such as image metadata. This metadata may include such information as the image disk and container formats.

_**Reference:**_ _https://ieeexplore.ieee.org/document/9173665_

The official OpenStack map gives you an view of the landscape to see where those services fit and how they can work together.
![OpenStack_landscape](https://www.openstack.org/assets/openstack-map/openstack-map-v20190601.svg)

## Hardware Requirements
To get a single-node OpenStack cloud up and running with MicroStack, the minimum hardware requirements are:
* 4 vCPU
* 8 GB of RAM
* 50 GB of Disk Space
