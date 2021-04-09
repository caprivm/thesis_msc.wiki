# Introduction
## Quick Introduction to Prometheus
Prometheus is an open-source systems monitoring and alerting toolkit originally built at SoundCloud. Since its inception in 2012, many companies and organizations have adopted Prometheus, and the project has a very active developer and user community. It is now a standalone open source project and maintained independently of any company. To emphasize this, and to clarify the project's governance structure, Prometheus joined the Cloud Native Computing Foundation in 2016 as the second hosted project, after Kubernetes.

#### Features
Prometheus's main features are:

* A multi-dimensional data model with time series data identified by metric name and key/value pairs
* PromQL, a flexible query language to leverage this dimensionality
* No reliance on distributed storage; single server nodes are autonomous
* Time series collection happens via a pull model over HTTP
* Pushing time series is supported via an intermediary gateway
* Targets are discovered via service discovery or static configuration
* Multiple modes of graphing and dashboarding support

For more depth information, please see the [official documentation of Prometheus](https://prometheus.io/docs/introduction/overview/).

## Quick Introduction to Grafana
Grafana is open source visualization and analytics software. It allows you to query, visualize, alert on, and explore your metrics no matter where they are stored. In plain English, it provides you with tools to turn your time-series database (TSDB) data into beautiful graphs and visualizations. For more depth information about Grafana, please see the [official documentation](https://grafana.com/docs/grafana/latest/getting-started/).

## Install Docker
In this section is important considerate that the OS used for deploy Docker is **Ubuntu 20.04 LTS** or later. The reason is that the key for add repository consider this OS in the `add-apt-repository` command. Change this line according to your OS.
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
Next, execute `sudo docker ps -a`. You must to see the container `hello-world` in the list.

_**Reference:**_ _https://docs.docker.com/engine/install/ubuntu/_

## Install Prometheus using Docker
All prometheus services are available as Docker images on [Docker Hub](https://hub.docker.com/r/prom/prometheus/). First, you need to pull the docker on your host.
```bash
sudo docker pull prom/prometheus
```
Wait the container pulling. Before run the Docker image, you must configure a `prometheus.yml` file in `/etc/prometheus/` directory (if the directory does not exist, run `mkdir -p /etc/prometheus/`). This file is useful to get metrics in Debian Buster instance. Remember that this instance publish virtual resource performance using `prometheus-node-exporter` endpoint (in `TCP9100` port). Now, we need to configure Prometheus for get this metrics through this endpoint. The `prometheus.yml` file has this configuration:
```yaml
global:
  scrape_interval:     15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'openstack'
    openstack_sd_configs:
      - role: 'instance'
        region: 'microstack'
        identity_endpoint: 'http://localhost:5000/v3/' # If localhost connections does not work, use VM IP.
        username: '<username>'  # For instance, <username> = admin
        domain_id: 'default'
        project_name: 'Default'
        password: '<password>'  # For instance, <password> = OAEHxLgCBz7Wz4usvolAAt61TrDUz6zz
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
```bash
sudo docker run -d --name=prometheus -p 9090:9090 -v /etc/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml prom/prometheus
# 3d099c92648d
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
```bash
sudo docker run -d --name=grafana -p 3000:3000 grafana/grafana
# 3e0fa3a4e318
```

_**Reference:**_ _https://hub.docker.com/r/grafana/grafana/_

When the docker runs you can access the Grafana UI in http://localhost:3000. Once accessed, you see a login interface whose user/password is `admin/admin`. Next, you must change the default password for something most secure. When you do this, you must see the next interface in screen.

![First Screen Grafana](https://github.com/caprivm/thesis_msc/blob/master/docs/images/grafana_first_screen.PNG)

Next, consider import [this dashboard](https://grafana.com/grafana/dashboards/1860) to Grafana. For this, download JSON file of dashboard template and import on Grafana. If the link is broke, use my repository for downloading the JSON file. You can find the file in [docs folder](https://github.com/caprivm/thesis_msc/blob/master/docs/Node%20Exporter%20Full.json). When you download the JSON, go to the import option and click on upload JSON file. 

![Import Dashboard](https://github.com/caprivm/thesis_msc/blob/master/docs/images/grafana_import_dashboard.png)

When finish this procedure, wait for data to load on Prometheus and update the dashboard. By default this dashboard is update each minute in Grafana. Some example of dashboard can be seen in the next figure.

![Dashboard Node Exporter](https://github.com/caprivm/thesis_msc/blob/master/docs/images/grafana_node_exporter_dashboard.png)

**Note:** It's important to say that you don't need to perform any configuration on Grafana node exporter dashboard. All needed configuration is upload by default in the JSON template.

_**Reference:**_ _https://yetiops.net/posts/prometheus-service-discovery-openstack/_