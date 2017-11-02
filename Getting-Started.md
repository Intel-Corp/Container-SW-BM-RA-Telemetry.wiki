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

![grafana](https://avatars2.githubusercontent.com/u/424806?s=460&v=4)

Import snmp dashboard to the Grafana from the following JSON:

![grafana](https://avatars2.githubusercontent.com/u/424806?s=460&v=4)

**Reference grafana json file**

## A.2Deployment Guide for corrective action with Nagios

This setup assumes 2 machines, Machine(A) and Machine(B).

### Install mcelog (A)

     apt-get update && apt-get install mcelog

### Or build from source (A)

     git clone git://git.kernel.org/pub/scm/utils/cpu/mce/mcelog.git 
     cd mcelog
     make
     make install
     cp mcelog.service /etc/systemd/system/
     systemctl enable mcelog.service
     systemctl start mcelog.service

Verify you got a /dev/mcelog. You can verify the daemon is running completely by running

     mcelog --client

This should query the information in the running daemon. If it prints nothing that is fine (no errors logged yet)

### Install mce-inject (A)

A utility to inject corrected, uncorrected and fatal machine check exceptions

     git clone https://git.kernel.org/pub/scm/utils/cpu/mce/mce-inject.git
     cd mce-inject
     make
     modprobe mce-inject

### Install and configure collectd (A &amp; B)

     mkdir /opt && cd /opt
     apt-get install build-essential autoconf automake libtool libltdl-dev pkg-config
     git clone https://github.com/collectd/collectd.git
     cd /opt/collectd
     ./build.sh
     ./configure --enable-syslog --enable-logfile --enable-mcelog --disable-perl --without-libdpdk
     sudo make -j4 install

### Create collectd.conf file and put the configuration (A)

vim /opt/collectd/etc/collectd.conf

     Interval     30
     LoadPlugin mcelog
     <LoadPlugin network>
     Interval 5
     </LoadPlugin>

     <Plugin mcelog>
       <Memory>
          McelogClientSocket "/var/run/mcelog-client"
          PersistentNotification false
       </Memory>
     </Plugin>

     <Plugin network>
       Server "192.168.122.50" "25826"
     </Plugin>

### Create collectd.conf file and put the configuration (B)

vim /opt/collectd/etc/collectd.conf

       Interval     30
       LoadPlugin network
       LoadPlugin unixsock
       
       <Plugin network>
         Listen "0.0.0.0"
       </Plugin>

       <Plugin unixsock>
         SocketFile "/opt/collectd/var/run/collectd-unixsock"
         SocketGroup "root"
         SocketPerms "0770"
         DeleteSocket false
       </Plugin>

### Install and configure Nagios (B)

To install Nagios follow these instructions:
        [https://assets.nagios.com/downloads/nagioscore/docs/Installing\_Nagios\_Core\_From\_Source.pdf#\_ga=1.72810256.209015314.1478871735](https://assets.nagios.com/downloads/nagioscore/docs/Installing_Nagios_Core_From_Source.pdf#_ga=1.72810256.209015314.1478871735)

Configure Nagios commands by updating /usr/local/nagios/etc/objects/commands.cfg_ file with the content:

     define command {
        command_name    check_mce_corrected
        command_line    sudo /opt/collectd/bin/collectd-nagios -s /opt/collectd/var/run/collectd-unixsock -H $HOSTNAME$ -n $ARG1$ -w $ARG2$
     }

     define command {
        command_name    check_mce_uncorrected
        command_line    sudo /opt/collectd/bin/collectd-nagios -s /opt/collectd/var/run/collectd-unixsock -H $HOSTNAME$ -n $ARG1$ -c $ARG2$
     }

     define command{
        command_name    check_node
        command_line    sudo /opt/check_node.sh $HOSTNAME$ $SERVICESTATE$ $SERVICEATTEMPT$ $SERVICEOUTPUT$
     }

Configure Nagios host and services by updating /usr/local/nagios/etc/objects/localhost.cfg file with the content:

     define host{
        use                     linux-server
        host_name               B ; B hostname
        alias                   5B
        address                 192.168.122.202 ; B IP address
        check_command           check-host-alive
        max_check_attempts      5
        check_period            24x7
        notification_interval   10
        notification_period     24x7
        notification_options    d,u,r
     }

     define service{
        use                     local-service
        host_name               B
        service_description     MCE Corrected Error
        check_interval          0.2
        retry_interval          0.4
        check_command           check_mce_corrected!mcelog-SOCKET_0_CHANNEL_any_DIMM_any/errors-corrected_memory_errors_in_24h!0.001

        event_handler           check_node
     }

     define service{
        use                     local-service
        host_name               B
        service_description     MCE Uncorrected Error
        check_interval          0.2
        retry_interval          0.4
        check_command         check_mce_uncorrected!mcelog-SOCKET_0_CHANNEL_any_DIMM_any/errors-uncorrected_memory_errors_in_24h!0.001
        event_handler         check_node

     }

Add (B) hostname to hostgroup by updating /usr/local/nagios/etc/objects/localhost.cfg file with the highlighted content:

     define hostgroup{
        hostgroup_name  linux-servers
        alias           Linux Servers
        members         localhost,B
     }

### Create a script check_node.sh on (B)

vim /opt/check_node.sh

     #!/bin/sh
     # In case of ERROR retrieving data just skip it
     if echo $4 | grep -q "ERROR"; then
       return
     fi

     echo "Host: $1, state $2, attempt $3, output: $4" >> /opt/debug.log

     # if state is Warning just log it
     if ["$2" = "WARNING"] && ["$3" = "1"] ;then
       echo "Warning: Host $1 memory corrected errors occured" >> /opt/debug.log
     fi

     #if state is Critical perform action
     if ["$2" = "CRITICAL"] && ["$3" = "1"] ;then
       echo "Critical: Host $1 memory error cannot be corrected" >> /opt/debug.log
       echo "Running: kubectl drain $1 --force" >> /opt/debug.log
       kubectl drain $1 --force
     fi

### Run collectd and Nagios

Restart Nagios service on (B)

     service nagios restart

Run collectd on (B) first and then on (A) by executing the following:

     /opt/collectd/sbin/collectd -f -C /opt/collectd/etc/collectd.conf

Go to http://<B_IP>/nagios using web browser
example: [http://192.168.122.50/nagios](http://192.168.122.50/nagios)

### Run test scenario

Inject few DIMM corrected memory error on (A):

     echo "CPU 0 BANK 0 STATUS 0xcc00008000010090 ADDR 0x0010FFFFFFF" | /opt/mce-inject/mce-inject

Go to Host Groups -> Grid

Wait for 1 minute periodically updating the page to see that &quot;MCE Corrected Memory Errors&quot; Service becomes yellow (indicates WARNING message)

![grafana](https://avatars2.githubusercontent.com/u/424806?s=460&v=4)

Inject few DIMM uncorrected memory error on (A):

     echo "CPU 0 BANK 0 STATUS UNCORRECTED SRAO 0xc0 MCGSTATUS RIPV MCIP ADDR 0x1234 MISC 0x8c RIP 0x73:0x1eadbabe" | /opt/mce-inject/mce-inject

Go to [http://192.168.122.50/nagios](http://192.168.122.50/nagios)

Wait for 1 minute to see that "MCE Uncorrected Memory Errors" Service become read (indicates CRITICAL message)