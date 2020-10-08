# Introduction
> QUÉ ES TERRAFORM
## Install Terraform
This procedure summarizes the Terraform installation. Go to [this link](https://www.terraform.io/downloads.html) and download the `.zip` file for your operating system (OS). In our case, the OS is Ubuntu 20.04 LTS. Next, unzip the file and copy the Terraform file in `bin` files. The steps (in our case) are next.

```shell
sudo apt update && sudo apt upgrade
sudo apt install -y zip
# At time of writing, Terraform latest stable version is 0.13.4
cd && wget https://releases.hashicorp.com/terraform/0.13.4/terraform_0.13.4_linux_amd64.zip
unzip terraform*.zip
sudo rm terraform*.zip
sudo mv terraform /usr/local/bin/
```
Next, for validating the installation. In CLI you should see Terraform version printed out.
```console
foo@bar:~$ terraform version
Terraform v0.13.4
```

Now, before initialize Terraform, create the the next folders.
```bash
mkdir ~/terraform && cd ~/terraform
mkdir openstack
```
These folders may be used for provide OpenStack to terraform.

## Adding Additional Images to OpenStack
By default, MicroStack only includes the CirrOS image. While it is useful for testing that OpenStack can provision resources, it does not provide the ability to install packages. Many Linux distributions create OpenStack-ready images, a list of which can be found in: https://docs.openstack.org/image-guide/obtain-images.html.

For this experiment, we use a Debian Buster image. The next steps shows how to download the OpenStack compatible image and add to the cloud platform.
```bash
# (i) Download the image
wget https://cdimage.debian.org/cdimage/openstack/current/debian-10.6.0-openstack-amd64.qcow2
# (ii) Add the image to OpenStack
openstack image create --container-format bare --disk-format qcow2 --file debian-9-openstack-amd64.qcow2 debian-buster
```
Next, verify that the image is defined:
```bash
# Assume that you have alias openstack="microstack.openstack" configured
foo@bar:~$ openstack image list
+--------------------------------------+---------------+--------+
| ID                                   | Name          | Status |
+--------------------------------------+---------------+--------+
| cf5aa2d9-1ed6-4292-975c-ff0d7ae121ec | cirros        | active |
| b4e47934-c000-467c-bced-bb7f17d31373 | debian-buster | active |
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
* **auth_url:** The identity service in Keystone OpenStack, provide an endpoint for authentication and authorization. This endpoint can be consulted in _OpenRC_ file. By default in MicroStack installation (_Stein_ version) is `http://<IP>:5000/v3/`.

An example for the _OpenRC_ file is:
```bash
```

## Initialize Terraform + OpenStack
In the `~/terraform/openstack` folder is necessary to create a main file. The content of this file match with the application credential fields discussed in the previous section. Create a `main.tf` file and put into them the next lines (replace the values with your current configuration).
```terraform
provider "openstack" {
  user_name                     = "admin"
  auth_url                      = "http://10.20.20.1:5000/v3"
  region                        = "microstack"
  user_id                       = "2ef25a15d1ae4d9b9f50e740da61ba6f"
  application_credential_id     = "13d10c3fab064589b375a8ef5373c7c4"
  application_credential_secret = "### SECRET ###"
  tenant_id                     = "d29ad3cbb72c41be867c95561fb6224d"
}
```
After the creation of the main file perform the next step.
```bash
terraform init
```
In CLI you should see a message like `Terraform has been successfully initialized!` in some part of log.

## Define the Infrastructure
In this point, you can now create the configuration files for your first compute instance. The below is from the file `instance.tf` in the `~/terraform/openstack` directory.
> ARCHIVO DE INSTANCE.TF PARA LA CONFIGURACIÓN DE LA INFRAESTRUCTURA EN OPENSTACK
To summarize the steps performed in this file, we:
* Use a data source to match the Debian Buster Openstack image that we define earlier.
* Define an OpenStack flavour, i.e., size of the instance (CPU, RAM and Disk).
* Create a SSH key for managing the instance.
* Create an OpenStack instance called `debian-buster` using the flavour, image and keypair previously defined. Also:
  * Associate a security group (i.e. firewall rules).
  * Use a `cloud-config` template to the instance. Note that OpenStack support `user_data`.
  * Add metadata (i.e. tags) for `prometheus` and `node_exporter`.
  * Associate the network _**test**_ which is predefined in MicroStack.
* Create a floating IP and associate it with this instance.
  * The instance can be destroyed and recreated, but retain the same floating IP.
* Create the security group and add rules for inbound SSH, ICMP (i.e. `ping` commands) and also allow the `node_exporter` port that is `TCP9100`.

The `user_data` file is defined as shown.
```terraform
data "template_file" "debian" {
  template = "${file("${path.module}/files/debian.tpl")}"
}

data "template_cloudinit_config" "debian" {
  gzip          = false
  base64_encode = false

  part {
    filename     = "init.cfg"
    content_type = "text/cloud-config"
    content      = data.template_file.debian.rendered
  }
}
```
Last, the contents of the template file (in this case, located in `$HOME/terraform/files/debian.tpl`) are:
```yaml
#cloud-config
packages:
 - prometheus-node-exporter
```
Note that in `cloud-config` file we add some lines that define a SSH password to access the instance. In our case, in addition to the keypair, we add this password to facilitate experiments. Also, note the initial configuration for the `prometheus-node-exporter` package. It package is necessary for the monitoring with `prometheus` and `grafana`.

>AÑADIR SECCIONES DE PROMETHEUS + GRAFANA COMO HIPERVÍNCULO

## Build the Infrastructure
We can now apply the configuration and see if it builds an OpenStack instance. For this, only perform the next lines.
```bash
terraform init
terraform apply
```
When finish, the CLI shown `Apply complete! Resources: 9 added, 0 changed, 0 destroyed`. For double check that Terraform is managing these resources, perform:
```bash
terraform state list
```
In CLI, you should see:
```
```
Moreover, we can see if the instance was created in the OpenStack UI.
> IMAGEN CON LA INSTANCIA CREADA EN OPENSTACK

Now, let's access via SSH to the instance using the password provided in the `cloud-config` file. Use the floating IP configured in OpenStack. In Our case `10.20.20.167`.
```bash
ssh debian@10.20.20.167
```
Finally, run the next command to see if the `prometheus-node-exporter` package is running into instance.
```bash
ps aux | grep -i prometh
```