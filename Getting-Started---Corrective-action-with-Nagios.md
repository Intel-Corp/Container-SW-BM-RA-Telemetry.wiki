## Deployment Guide for Kubernetes corrective action with Nagios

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

![nagios](https://raw.githubusercontent.com/Intel-Corp/Container-SW-BM-RA-Telemetry/master/images/nagios.png)

Inject few DIMM uncorrected memory error on (A):

     echo "CPU 0 BANK 0 STATUS UNCORRECTED SRAO 0xc0 MCGSTATUS RIPV MCIP ADDR 0x1234 MISC 0x8c RIP 0x73:0x1eadbabe" | /opt/mce-inject/mce-inject

Go to [http://192.168.122.50/nagios](http://192.168.122.50/nagios)

Wait for 1 minute to see that "MCE Uncorrected Memory Errors" Service become read (indicates CRITICAL message)