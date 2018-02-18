# iocage setup
On a system running freenas 11.1 and above, iocage is already setup and running by default. 

The standard root for iocage is:
`/mnt/iocage`

For more information have a look at the [iocage documentation](https://iocage.readthedocs.io/en/latest/index.html).

# Setup influxdb in iocage
Setup the jail:
`iocage create -n influxdb ip4_addr="em0|192.168.1.2/24" -r 11.1-RELEASE`

Autostart the jail:
`iocage set boot=on influxdb`

Install the required packages
`iocage pkg influxdb install influxdb-1.4.2`

Start influxdb at startup:
`iocage exec influxdb 'echo influxd_enable=\"YES\" >> /etc/rc.conf'`

Start the jail: 
`iocage start influxdb`

chroot into it:
`iocage chroot influxdb`


$> influx

> CREATE USER admin WITH PASSWORD [REDACTED] WITH ALL PRIVILEGES
> CREATE USER "home-assistant" WITH PASSWORD [REDACTED]
> CREATE DATABASE home_assistant

> USE home_assistant
> SELECT * FROM /.*/ LIMIT 1

# Setup iocage for home-assistant
`iocage create -n homeassistant ip4_addr="em0|192.168.1.3/24" -r 11.1-RELEASE`

`iocage set boot=on homeassistant`

`iocage pkg homeassistant install python36 py36-sqlite3 py36-pip nmap py36-setuptools bash vim`

`iocage exec hass pip-3.6 install homeassistant`
