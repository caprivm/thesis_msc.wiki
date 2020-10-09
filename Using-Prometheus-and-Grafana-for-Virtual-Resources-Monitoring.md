# Introduction
## Quick Introduction to Prometheus
> INTRODUCCIÓN A PROMETHEUS
## Quick Introduction to Grafana
> INTRODUCCIÓN A GRAFANA

## Install Docker
In this section is important considerate that the OS used for deploy the orc8r is **Ubuntu 20.04 LTS** or later. The reason is that the key for add repository consider this OS in the `add-apt-repositorycommand`. Change this line according to your OS.
```bash
# Install Docker essentials.
sudo apt-get remove docker docker-engine docker.io containerd runc
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gnupg-agent software-properties-common && sudo apt install net-tools
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
# sudo apt-key fingerprint 0EBFCD88 # Uncomment if you want validate the key
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io
```

Verify that Docker Engine is installed correctly by running the `hello-world` image.
```bash
sudo docker run hello-world
```

_**Reference:**_ _https://docs.docker.com/engine/install/ubuntu/_

## Install Prometheus using Docker
All prometheus services are available as Docker images on [Docker Hub](https://hub.docker.com/r/prom/prometheus/). First, you need to pull the docker on your host.
```bash
sudo docker pull prom/prometheus
```
Wait the container pulling. Before run the Docker image, you must configure a `prometheus.yml` file in `/etc/prometheus/` directory (if the directory does not exist, run `mkdir -p /etc/prometheus`). This file is useful to get metrics in Debian Buster instance. Remember that this instance publish virtual resource performance using `prometheus-node-exporter` endpoint (in `TCP9100` port). Now, we need to configure Prometheus for get this metrics through this endpoint. The `prometheus.yml` file has this configuration:
```yaml
global:
  scrape_interval:     15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'openstack'
    openstack_sd_configs:
      - role: 'instance'
        region: 'microstack'
        identity_endpoint: 'http://10.20.20.1:5000/v3/'
        domain_name: 'default'
        userid: '4dfe6f20436047159e21fc8ae0efbb9a'
        application_credential_id: '0c87aac399244f52800f2ffab484d3d4'
        application_credential_secret: 'sJbZXO0c3lxCvRwm8Udjq96vgUC0jATceyPQrA-1r_9K_Dtovgu4ueU-XZ4_aywCr8OGx2BPSK3kwwslwkIaNg'
    relabel_configs:
      - source_labels: [__meta_openstack_public_ip]
        target_label: __address__
        replacement: '$1:9100'
      - source_labels: [__meta_openstack_tag_prometheus]
        regex: true.*
        action: keep
      - source_labels: [__meta_openstack_tag_node_exporter]
        regex: true.*
        action: keep
      - action: labelmap
        regex: __meta_openstack_(.+)
```
Now, you can run Prometheus docker using the next command. In CLI must be appear the container ID assigned to Prometheus docker.
```console
capri@caprivm:~$ sudo docker run -d --name=prometheus -p 9090:9090 -v /etc/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml prom/prometheus
3d099c92648d
```
Wait a couple of minutes for the cotainer to start. You can run `sudo docker ps -a` to see the container status. Next, you can interact with the Prometheus UI in http://localhost:9090/graph. In this interface go to `Status -> Service Discovery` like show the next figure.

![Service Discovery](https://github.com/caprivm/thesis_msc/blob/master/docs/images/prometheus_service_discovery.png)

So click on show more for OpenStack details. You should see some like this. In this part Prometheus is collecting virtual resource metrics from instance. For visualization, we use Grafana. See the next section.

![Service Discovery OpenStack](https://github.com/caprivm/thesis_msc/blob/master/docs/images/prometheus_service_discovery_openstack.PNG)

_**Reference:**_ _https://prometheus.io/docs/prometheus/latest/installation/_

## Install Grafana using Docker
Grafana don't need some special configuration. You can execute `docker pull` and `docker run` without any additional details.
```bash
sudo docker pull grafana/grafana
```
Wait the container pulling. After that, run the container.
```console
capri@caprivm:~$ sudo docker run -d --name=grafana -p 3000:3000 grafana/grafana
3e0fa3a4e318
```

_**Reference:**_ _https://hub.docker.com/r/grafana/grafana/_

When the docker runs you can access the Grafana UI in http://localhost:3000. Once accessed, you see a login interface whose user/password is `admin/admin`. Next, you must change the default password for something most secure. When you do this, you must see the next interface in screen.

![First Screen Grafana](https://github.com/caprivm/thesis_msc/blob/master/docs/images/grafana_first_screen.PNG)

Next, consider import [this dashboard](https://grafana.com/grafana/dashboards/1860) to Grafana. For this, download JSON file of dashboard template and import on Grafana. When you download the JSON, go to the import option and click on upload JSON file. 

![Import Dashboard](https://github.com/caprivm/thesis_msc/blob/master/docs/images/grafana_import_dashboard.png)

When finish this procedure, wait for data to load on Prometheus and update the dashboard. By default this dashboard is update each minute in Grafana. Some example of dashboard can be seen in the next figure.

![Dashboard Node Exporter](https://github.com/caprivm/thesis_msc/blob/master/docs/images/grafana_node_exporter_dashboard.png)

**Note:** It's important to say that you don't need to perform any configuration on Grafana node exporter dashboard. All needed configuration is upload by default in the JSON template.

_**Reference:**_ _https://yetiops.net/posts/prometheus-service-discovery-openstack/#create-application-credentials_