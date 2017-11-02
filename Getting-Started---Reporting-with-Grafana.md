## A.1         Deployment Guide for reporting with Grafana

### Overview of automated scripts (collectd\_scripts.tgz). (Ubuntu 16.04)

**collectd\_script folder container following files/folders:**

- _snmp\_deps.sh – installs snmp dependencies and moves necessary snmp\_agent plugin mibs to the proper folders and prepares the snmp\_agent plugin configuration.
- _build\_collectd.sh – installs collectd and cadvisor-collectd dependencies. Clones, builds and installs collectd and cadvisor-collectd repositories and prepares the configuration.
- conf/ folder – contains configuration for cadvisor-collectd, collectd and write\_csv plugins:
_cadvisor.conf
  * cadvisor.yaml
  * collectd.conf
  * write\_csv.conf
- patch/ folder – contains multi index support patch for snmp\_agent and patch for cadvisor-collectd plugins:
  * snmp\_agent.patch
cadvisor-collectd.patch
- snmp/ folder – contains MIBs and configuration files for snmp\_agent plugin.
  * collectd\_snmp\_agent\_containers.conf
  * snmpd.conf
  * Intel-Common-MIB.mib.txt
  * Intel-SA.txt
  * Container-Cpu.txt
  * Container-FS.txt
  * Container-IOStats.txt
  * Container-LoadStats.txt
  * Container-Memory.txt
  * Container-Network.txt

### Installation steps

**1.** Decompress archive and move it to base directory.

     tar –xzf collectd_scripts.tgz
     mv –rf collectd_scripts /opt/

**2.** Install SNMP dependencies first

     ./snmp_deps.sh

**3.** Build and install collectd.

     ./build_collectd.sh

**4.** Running cadvisor and Prometheus images in docker container:

     docker run --name=cadvisor \
       -v /:/rootfs:ro \
       -v /var/run:/var/run:rw \
       -v /sys:/sys:ro \
       -v /var/lib/docker/:/var/lib/docker:ro \
       -p 5000:8080 \
       -d google/cadvisor:latest

     docker run -d -p 9090:9090 prom/prometheus

**5.** Verify cadvisor metrics can be accessible

     curl -s "localhost:5000/api/v2.0/stats?type=docker&recursive=true&count=1" | python -m json.tool

**6.** Run collectd

     /opt/collectd/sbin/collectd -f  -C /etc/collectd/collectd.conf

**7.** Metrics retrieved from cadvisor will be recorded in _/opt/collectd/csv/_ folder.

     ls -l /opt/collectd/csv/
       cadvisor
       reverent_sammet

     ls -l /opt/collectd/csv/reverent_sammet/
       cadvisor-blkio-8_0
       cadvisor-cpu
       cadvisor-cpu-0
       cadvisor-cpu-1
       cadvisor-fs-dev_sda1
       cadvisor-memory
       cadvisor-memory-container_data
       cadvisor-memory-hierarchical_data
       cadvisor-net-if0

**8.** Metrics retrieved from cadvisor can also be viewed using SNMP.

     snmpwalk -v2c -c public localhost CONTAINER-CPU-MIB::containerCpu
     snmpwalk -v2c -c public localhost CONTAINER-MEMORY-MIB::containerMemory
     snmpwalk -v2c -c public localhost CONTAINER-FS-MIB::containerFs
     snmpwalk -v2c -c public localhost CONTAINER-LOADSTATS-MIB::containerLoadStats
     snmpwalk -v2c -c public localhost CONTAINER-NETWORK-MIB::containerNetwork

### Telegraf / InfluxDB / grafana configuration.

1. **Install and configure Telegraf**

Install Telegraf and configure it to get collectd metrics and send them into InfluxDB.

     wget https://dl.influxdata.com/telegraf/releases/telegraf_1.3.3-1_amd64.deb
     dpkg -i telegraf_1.3.3-1_amd64.deb

Update the /etc/telegraf/telegraf.conf Telegraf configuration file by adding the following lines:

     [[inputs.snmp]]
       agents = ["127.0.0.1:161"]
       ## Timeout for each SNMP query.
       timeout = "5s"
       
       ## Number of retries to attempt within timeout.
       retries = 3

       ## SNMP version, values can be 1, 2, or 3
       version = 2

       ## SNMP community string.
       community = &quot;public&quot;

     [[inputs.snmp.table]]
       ## auto populate table&#39;s fields using the MIB
       name = "cpuUsageTable"
       oid = "CONTAINER-CPU-MIB::cpuUsageTable"

     [[inputs.snmp.table.field]]
       name = "cpuContainerId"
       oid = "CONTAINER-CPU-MIB::cpuContainerId"
       is_tag = true

     [[inputs.snmp.table]]
       ## auto populate table&#39;s fields using the MIB
       name = "cpuCoreUsageTable"
       oid = "CONTAINER-CPU-MIB::cpuCoreUsageTable"

     [[inputs.snmp.table.field]]
       name = "cpuCoreContainerId"
       oid = "CONTAINER-CPU-MIB::cpuCoreContainerId"
       is_tag = true

     [[inputs.snmp.table]]
       ## auto populate table&#39;s fields using the MIB
       name = "memoryTable"
       oid = "CONTAINER-MEMORY-MIB::memoryTable"

     [[inputs.snmp.table.field]]
       name = "memoryContainerId"
       oid = "CONTAINER-MEMORY-MIB::memoryContainerId"
       is_tag = true

     [[inputs.snmp.table]]
       ## auto populate table&#39;s fields using the MIB
       name = "memoryDataTable"
       oid = "CONTAINER-MEMORY-MIB::memoryDataTable"

     [[inputs.snmp.table.field]]
       name = "memoryDataContainerId"
       oid = "CONTAINER-MEMORY-MIB::memoryDataContainerId"
       is_tag = true

Restart Telegraf

     systemctl restart telegraf.service

1. **Install and configure InfluxDB.**

Install and start the InfluxDB service:

     wget https://dl.influxdata.com/influxdb/releases/influxdb_1.2.4_amd64.deb
     dpkg -i influxdb_1.2.4_amd64.deb 
     systemctl start influxdb

Enable web support by changing the admin section of the default InfluxDB configuration file (/etc/influxdb/influxdb.conf) as following:

     enabled=true
     bind-address =":8083"

Change the collectd section of the default InfluxDB configuration file (/etc/influxdb/influxdb.conf) as following:

     [[collectd]]
       enabled=true
       bind-address =":25826"
       database="collectd_db"
       typesdb="/opt/collectd/share/collectd/types.db"

Restart InfluxDB service

     systemctl restart influxdb

1. **Install and configure grafana**

Install and start the grafana service:

     wget https://s3-us-west-2.amazonaws.com/grafana-releases/release/grafana_4.4.3_amd64.deb
     dpkg -i grafana_4.4.3_amd64.deb
     systemctl restart grafana-server

Create new data source in grafana web.

![grafana](https://raw.githubusercontent.com/Intel-Corp/Container-SW-BM-RA-Telemetry/master/images/grafana-create-data-source.png)

Import snmp dashboard to the Grafana from the following JSON:

![grafana](https://raw.githubusercontent.com/Intel-Corp/Container-SW-BM-RA-Telemetry/master/images/grafana-import-snmp.png)

[https://raw.githubusercontent.com/Intel-Corp/Container-SW-BM-RA-Telemetry/master/images/grafana-import-snmp.png](https://raw.githubusercontent.com/Intel-Corp/Container-SW-BM-RA-Telemetry/master/images/grafana-import-snmp.png)
