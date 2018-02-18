
# Setup influxdb in IO-cage
`iocage create -n influxdb ip4_addr="em0|192.168.1.2/24" -r 11.1-RELEASE`

`iocage pkg timedb install influxdb-1.4.2`

# Setup IO-cage for home-assistant
`iocage create -n homeassistant ip4_addr="em0|192.168.1.3/24" -r 11.1-RELEASE`

`iocage set boot=on homeassistant`

`iocage pkg homeassistant install python36 py36-sqlite3 py36-pip nmap py36-setuptools bash vim`
