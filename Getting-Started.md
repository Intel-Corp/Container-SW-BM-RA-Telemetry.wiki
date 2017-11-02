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

     tar –xzf collectd\_scripts.tgz
     mv –rf collectd\_scripts /opt/

**2.** Install SNMP dependencies first

     ./snmp\_deps.sh

**3.** Build and install collectd.

     ./build\_collectd.sh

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

     curl -s &quot;localhost:5000/api/v2.0/stats?type=docker&amp;recursive=true&amp;count=1&quot; | python -m json.tool

**6.** Run collectd

     /opt/collectd/sbin/collectd -f  -C /etc/collectd/collectd.conf

**7.** Metrics retrieved from cadvisor will be recorded in _/opt/collectd/csv/_ folder.

     ls -l /opt/collectd/csv/
       cadvisor
       reverent\_sammet

     ls -l /opt/collectd/csv/reverent\_sammet/
       cadvisor-blkio-8\_0
       cadvisor-cpu
       cadvisor-cpu-0
       cadvisor-cpu-1
       cadvisor-fs-dev\_sda1
       cadvisor-memory
       cadvisor-memory-container\_data
       cadvisor-memory-hierarchical\_data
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

     wget https://dl.influxdata.com/telegraf/releases/telegraf\_1.3.3-1\_amd64.deb
     dpkg -i telegraf\_1.3.3-1\_amd64.deb

Update the /etc/telegraf/telegraf.conf Telegraf configuration file by adding the following lines:

     [[inputs.snmp]]
       agents = [&quot;127.0.0.1:161&quot;]
       ## Timeout for each SNMP query.
       timeout = &quot;5s&quot;
       
       ## Number of retries to attempt within timeout.
       retries = 3

       ## SNMP version, values can be 1, 2, or 3
       version = 2

       ## SNMP community string.
       community = &quot;public&quot;

     [[inputs.snmp.table]]
       ## auto populate table&#39;s fields using the MIB
       name = &quot;cpuUsageTable&quot;
       oid = &quot;CONTAINER-CPU-MIB::cpuUsageTable&quot;

     [[inputs.snmp.table.field]]
       name = &quot;cpuContainerId&quot;
       oid = &quot;CONTAINER-CPU-MIB::cpuContainerId&quot;
       is\_tag = true

     [[inputs.snmp.table]]
       ## auto populate table&#39;s fields using the MIB
       name = &quot;cpuCoreUsageTable&quot;
       oid = &quot;CONTAINER-CPU-MIB::cpuCoreUsageTable&quot;

     [[inputs.snmp.table.field]]
       name = &quot;cpuCoreContainerId&quot;
       oid = &quot;CONTAINER-CPU-MIB::cpuCoreContainerId&quot;
       is\_tag = true

     [[inputs.snmp.table]]
       ## auto populate table&#39;s fields using the MIB
       name = &quot;memoryTable&quot;
       oid = &quot;CONTAINER-MEMORY-MIB::memoryTable&quot;

     [[inputs.snmp.table.field]]
       name = &quot;memoryContainerId&quot;
       oid = &quot;CONTAINER-MEMORY-MIB::memoryContainerId&quot;
       is\_tag = true

     [[inputs.snmp.table]]
       ## auto populate table&#39;s fields using the MIB
       name = &quot;memoryDataTable&quot;
       oid = &quot;CONTAINER-MEMORY-MIB::memoryDataTable&quot;

     [[inputs.snmp.table.field]]
       name = &quot;memoryDataContainerId&quot;
       oid = &quot;CONTAINER-MEMORY-MIB::memoryDataContainerId&quot;
       is\_tag = true

Restart Telegraf

     systemctl restart telegraf.service

1. **Install and configure InfluxDB.**

Install and start the InfluxDB service:

     wget https://dl.influxdata.com/influxdb/releases/influxdb\_1.2.4\_amd64.deb
     dpkg -i influxdb\_1.2.4\_amd64.deb 
     systemctl start influxdb

Enable web support by changing the admin section of the default InfluxDB configuration file (/etc/influxdb/influxdb.conf) as following:

     enabled=true
     bind-address =&quot;:8083&quot;

Change the collectd section of the default InfluxDB configuration file (/etc/influxdb/influxdb.conf) as following:

     [[collectd]]
       enabled=true
       bind-address =&quot;:25826&quot;
       database=&quot;collectd\_db&quot;
       typesdb=&quot;/opt/collectd/share/collectd/types.db&quot;

Restart InfluxDB service

     systemctl restart influxdb

1. **Install and configure grafana**

Install and start the grafana service:

     wget https://s3-us-west-2.amazonaws.com/grafana-releases/release/grafana\_4.4.3\_amd64.deb
     dpkg -i grafana\_4.4.3\_amd64.deb
     systemctl restart grafana-server

Create new data source in grafana web.

![grafana](https://avatars2.githubusercontent.com/u/424806?s=460&v=4)


Import snmp dashboard to the Grafana from the following JSON:

![grafana](https://avatars2.githubusercontent.com/u/424806?s=460&v=4)

**Reference grafana json file**

## A.2Deployment Guide for corrective action with Nagios

This setup assumes 2 machines, Machine(A) and Machine(B).

### Install mcelog (A)

$ apt-get update &amp;&amp; apt-get install mcelog

### Or build from source (A)

$ git clone  [git://git.kernel.org/pub/scm/utils/cpu/mce/mcelog.git](git://git.kernel.org/pub/scm/utils/cpu/mce/mcelog.git)

$ cd mcelog

$ make

$ make install

$ cp mcelog.service /etc/systemd/system/

$ systemctl enable mcelog.service

$ systemctl start mcelog.service

Verify you got a /dev/mcelog. You can verify the daemon is running completely by running

$ mcelog --client

This should query the information in the running daemon. If it prints nothing that is fine (no errors logged yet)

### Install mce-inject (A)

A utility to inject corrected, uncorrected and fatal machine check exceptions

$ git clone [https://git.kernel.org/pub/scm/utils/cpu/mce/mce-inject.git](https://git.kernel.org/pub/scm/utils/cpu/mce/mce-inject.gitCloning)

$ cd mce-inject

$ make

$ modprobe mce-inject

### Install and configure collectd (A &amp; B)

$ mkdir /opt &amp; cd /opt

$ apt-get install build-essential autoconf automake libtool libltdl-dev pkg-config

$ git clone [https://github.com/collectd/collectd.git](https://github.com/collectd/collectd.git)

$ cd /opt/collectd

$ ./build.sh

$ ./configure --enable-syslog --enable-logfile --enable-mcelog --disable-perl --without-libdpdk

$ sudo make -j4 install

### Create collectd.conf file and put the configuration (A)

$ vim /opt/collectd/etc/collectd.conf

Interval     30

LoadPlugin mcelog

&lt;LoadPlugin network&gt;

  Interval 5

&lt;/LoadPlugin&gt;

&lt;Plugin mcelog&gt;

  &lt;Memory&gt;

    McelogClientSocket &quot;/var/run/mcelog-client&quot;

    PersistentNotification false

  &lt;/Memory&gt;

&lt;/Plugin&gt;

&lt;Plugin network&gt;

  Server &quot;192.168.122.50&quot; &quot;25826&quot;

&lt;/Plugin&gt;

### Create collectd.conf file and put the configuration (B)

$ vim /opt/collectd/etc/collectd.conf

Interval     30

LoadPlugin network

LoadPlugin unixsock

&lt;Plugin network&gt;

  Listen &quot;0.0.0.0&quot;

&lt;/Plugin&gt;

&lt;Plugin unixsock&gt;

  SocketFile &quot;/opt/collectd/var/run/collectd-unixsock&quot;

  SocketGroup &quot;root&quot;

  SocketPerms &quot;0770&quot;

  DeleteSocket false

&lt;/Plugin&gt;

### Install and configure Nagios (B)

To install Nagios follow these instructions:

        [https://assets.nagios.com/downloads/nagioscore/docs/Installing\_Nagios\_Core\_From\_Source.pdf#\_ga=1.72810256.209015314.1478871735](https://assets.nagios.com/downloads/nagioscore/docs/Installing_Nagios_Core_From_Source.pdf#_ga=1.72810256.209015314.1478871735)

Configure Nagios commands by updating _/usr/local/nagios/etc/objects/commands.cfg_ file with the content:

define command {

        command\_name    check\_mce\_corrected

        command\_line    sudo /opt/collectd/bin/collectd-nagios -s /opt/collectd/var/run/collectd-unixsock -H $HOSTNAME$ -n $ARG1$ -w $ARG2$

}

define command {

        command\_name    check\_mce\_uncorrected

        command\_line    sudo /opt/collectd/bin/collectd-nagios -s /opt/collectd/var/run/collectd-unixsock -H $HOSTNAME$ -n $ARG1$ -c $ARG2$

}

define command{

        command\_name    check\_node

        command\_line    sudo /opt/check\_node.sh $HOSTNAME$ $SERVICESTATE$ $SERVICEATTEMPT$ $SERVICEOUTPUT$

}

Configure Nagios host and services by updating _/usr/local/nagios/etc/objects/localhost.cfg_ file with the content:

define host{

        use                     linux-server

        host\_name               B ; B hostname

        alias                   5B

        address                 192.168.122.202 ; B IP address

        check\_command           check-host-alive

        max\_check\_attempts      5

        check\_period            24x7

        notification\_interval   10

        notification\_period     24x7

        notification\_options    d,u,r

}

define service{

        use                     local-service

        host\_name               B

        service\_description     MCE Corrected Error

        check\_interval          0.2

        retry\_interval          0.4

        check\_command           check\_mce\_corrected!mcelog-SOCKET\_0\_CHANNEL\_any\_DIMM\_any/errors-corrected\_memory\_errors\_in\_24h!0.001

        event\_handler           check\_node

}

define service{

        use                     local-service

        host\_name               B

        service\_description     MCE Uncorrected Error

        check\_interval          0.2

        retry\_interval          0.4

        check\_command         check\_mce\_uncorrected!mcelog-SOCKET\_0\_CHANNEL\_any\_DIMM\_any/errors-uncorrected\_memory\_errors\_in\_24h!0.001

        event\_handler         check\_node

}

Add (B) hostname to hostgroup by updating /usr/local/nagios/etc/objects/localhost.cfg file with the highlighted content:

define hostgroup{

        hostgroup\_name  linux-servers

        alias           Linux Servers

        members         localhost,B

        }

### Create a script check\_node.sh on (B)

$ vim /opt/check\_node.sh

#! /bin/sh

# In case of ERROR retrieving data just skip it

if echo $4 | grep -q &quot;ERROR&quot;; then

  return

fi

echo &quot;Host: $1, state $2, attempt $3, output: $4&quot; &gt;&gt; /opt/debug.log

# if state is Warning just log it

if [&quot;$2&quot; = &quot;WARNING&quot;] &amp;&amp; [&quot;$3&quot; = &quot;1&quot;] ;then

  echo &quot;Warning: Host $1 memory corrected errors occured&quot; &gt;&gt; /opt/debug.log

fi

#if state is Critical perform action

if [&quot;$2&quot; = &quot;CRITICAL&quot;] &amp;&amp; [&quot;$3&quot; = &quot;1&quot;] ;then

  echo &quot;Critical: Host $1 memory error cannot be corrected&quot; &gt;&gt; /opt/debug.log

  echo &quot;Running: kubectl drain $1 --force&quot; &gt;&gt; /opt/debug.log

  # kubectl drain $1 --force

fi

### Run collectd and Nagios

Restart Nagios service on (B)

$ service nagios restart

Run collectd on (B) first and then on (A) by executing the following:

$ /opt/collectd/sbin/collectd -f -C /opt/collectd/etc/collectd.conf

Go to http://&lt;B\_IP&gt;/nagios using web browser
example: [http://192.168.122.50/nagios](http://192.168.122.50/nagios)

### Run test scenario

Inject few DIMM corrected memory error on (A):
echo &quot;CPU 0 BANK 0 STATUS 0xcc00008000010090 ADDR 0x0010FFFFFFF&quot; | /opt/mce-inject/mce-inject

Go to Host Groups -&gt; Grid

Wait for 1 minute periodically updating the page to see that &quot;MCE Corrected Memory Errors&quot; Service becomes yellow (indicates WARNING message)

![grafana](https://avatars2.githubusercontent.com/u/424806?s=460&v=4)

Inject few DIMM uncorrected memory error on (A):

echo &quot;CPU 0 BANK 0 STATUS UNCORRECTED SRAO 0xc0 MCGSTATUS RIPV MCIP ADDR 0x1234 MISC 0x8c RIP 0x73:0x1eadbabe&quot; | /opt/mce-inject/mce-inject

Go to [http://192.168.122.50/nagios](http://192.168.122.50/nagios)

Wait for 1 minute to see that &quot;MCE Uncorrected Memory Errors&quot; Service become read (indicates CRITICAL message)