# Introduction
> QUÉ ES TERRAFORM

## Adding Additional Images to OpenStack
By default, MicroStack only includes the CirrOS image. While it is useful for testing that OpenStack can provision resources, it does not provide the ability to install packages. Many Linux distributions create OpenStack-ready images, a list of which can be found in: https://docs.openstack.org/image-guide/obtain-images.html.

For this experiment, we use a Debian Buster image. The next steps shows how to download the OpenStack compatible image and add to the cloud platform.
```bash
# Download the image
wget https://cdimage.debian.org/cdimage/openstack/current/debian-10.6.0-openstack-amd64.qcow2
# Add the image to OpenStack
openstack image create --container-format bare --disk-format qcow2 --file debian-9-openstack-amd64.qcow2 debian-buster
```
Next, verify that the image is defined:
```bash
# Assume that you have alias openstack="microstack.openstack" configured
openstack image list
# In the same CLI you will see some like this
+--------------------------------------+---------------+--------+
| ID                                   | Name          | Status |
+--------------------------------------+---------------+--------+
| eb4ec0e3-4ca4-4f4e-8b2a-58a5c4a21bbc | cirros        | active |
| 8559ed3c-a9ba-43a0-8508-a637be6dedce | debian-buster | active |
+--------------------------------------+---------------+--------+
```
The advantage of this image (and many others) is that it allow the use of `cloud-init` file, allowing you to specify first-time boot configuration, package installation and remote access credentials like SSH passwords.

## Configure the Application Credential for Terraform
To generate an application credential, in this case, we use the user interface (UI). In UI go to the application credential tab and click there. In screen you must be show the next form.
> FORMULARIO QUE SALE CUANDO LE DA CLIC A LA PÁGINA DE APPLICATION CREDENTIAL.

You can assign an application credential role. In this case, for Terraform we choose the _**admin**_ role. Please consider several additional definition to take in account for Terraform configuration:
* **application_credential_secret:** As shown in the last image, a secret will be generated for you if you don't provide your own secret. Once application credential is created, the secret will be revealed once. Remember that if you lose the secret, you will have to generate a new application credential.
* **application_credential_id:** When you create an application credential, OpenStack assign an ID that can be shown in the UI or typing `openstack application credential list` in CLI.
* **user_name:** By default, in MicroStack installation the username is _**admin**_. If you created another user, be sure which user you are going to use in Terraform configuration.
* **user_id:** In the same way that application credential ID, OpenStack assign an ID for each user in platform. You can consult it in the UI or typing `openstack user list` in CLI.
* **tenant_id:** You can consult the tenant ID in the _OpenRC_ file that OpenStack provides or typing `openstack project list` in CLI.
* **region:** By default in MicroStack installation the region is _**microstack**_. You can consult it typing `openstack region list` or in the _OpenRC_ file.
* **auth_url:** The Identity service provided by Keystone OpenStack, provide an endpoint for authentication and authorization. This endpoint can be consulted in _OpenRC_ file. By default in MicroStack installation (_Stein_ version) is `http://<IP>:5000/v3/`.