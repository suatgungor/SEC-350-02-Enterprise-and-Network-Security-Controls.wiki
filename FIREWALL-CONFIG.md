# fw-mgmt
```
set firewall ipv4 name LAN-to-MGMT default-action 'drop'
set firewall ipv4 name LAN-to-MGMT default-log
set firewall ipv4 name LAN-to-MGMT rule 1 action 'accept'
set firewall ipv4 name LAN-to-MGMT rule 1 description 'Allow established back to MGMT'
set firewall ipv4 name LAN-to-MGMT rule 1 state 'established'
set firewall ipv4 name LAN-to-MGMT rule 1 state 'related'
set firewall ipv4 name LAN-to-MGMT rule 10 action 'accept'
set firewall ipv4 name LAN-to-MGMT rule 10 description 'LAN to Wazuh 1514'
set firewall ipv4 name LAN-to-MGMT rule 10 destination address '172.16.200.10'
set firewall ipv4 name LAN-to-MGMT rule 10 destination port '1514'
set firewall ipv4 name LAN-to-MGMT rule 10 protocol 'tcp'
set firewall ipv4 name LAN-to-MGMT rule 11 action 'accept'
set firewall ipv4 name LAN-to-MGMT rule 11 description 'LAN to Wazuh 1515'
set firewall ipv4 name LAN-to-MGMT rule 11 destination address '172.16.200.10'
set firewall ipv4 name LAN-to-MGMT rule 11 destination port '1515'
set firewall ipv4 name LAN-to-MGMT rule 11 protocol 'tcp'
set firewall ipv4 name LAN-to-MGMT rule 20 action 'accept'
set firewall ipv4 name LAN-to-MGMT rule 20 description 'mgmt01 to Wazuh 443'
set firewall ipv4 name LAN-to-MGMT rule 20 destination address '172.16.200.10'
set firewall ipv4 name LAN-to-MGMT rule 20 destination port '443'
set firewall ipv4 name LAN-to-MGMT rule 20 protocol 'tcp'
set firewall ipv4 name LAN-to-MGMT rule 20 source address '172.16.150.10'
set firewall ipv4 name LAN-to-MGMT rule 21 action 'accept'
set firewall ipv4 name LAN-to-MGMT rule 21 description 'mgmt01 to Wazuh SSH'
set firewall ipv4 name LAN-to-MGMT rule 21 destination address '172.16.200.10'
set firewall ipv4 name LAN-to-MGMT rule 21 destination port '22'
set firewall ipv4 name LAN-to-MGMT rule 21 protocol 'tcp'
set firewall ipv4 name LAN-to-MGMT rule 21 source address '172.16.150.10'
set firewall ipv4 name MGMT-to-LAN default-action 'drop'
set firewall ipv4 name MGMT-to-LAN default-log
set firewall ipv4 name MGMT-to-LAN rule 1 action 'accept'
set firewall ipv4 name MGMT-to-LAN rule 1 description 'Allow established back to MGMT'
set firewall ipv4 name MGMT-to-LAN rule 1 state 'established'
set firewall ipv4 name MGMT-to-LAN rule 1 state 'related'
set firewall ipv4 name MGMT-to-LAN rule 10 action 'accept'
set firewall ipv4 name MGMT-to-LAN rule 10 description 'MGMT to LAN any'
set firewall ipv4 name MGMT-to-LAN rule 10 source address '172.16.200.0/28'
set firewall ipv4 name MGMT-to-LAN rule 11 action 'accept'
set firewall ipv4 name MGMT-to-LAN rule 11 description 'MGMT to DMZ any'
set firewall ipv4 name MGMT-to-LAN rule 11 destination address '172.16.50.0/29'
set firewall zone LAN from MGMT firewall name 'MGMT-to-LAN'
set firewall zone LAN member interface 'eth0'
set firewall zone MGMT from LAN firewall name 'LAN-to-MGMT'
set firewall zone MGMT member interface 'eth1'
set interfaces ethernet eth0 address '172.16.150.3/24'
set interfaces ethernet eth0 description 'SEC350-LAN'
set interfaces ethernet eth0 offload gro
set interfaces ethernet eth0 offload gso
set interfaces ethernet eth0 offload sg
set interfaces ethernet eth0 offload tso
set interfaces ethernet eth1 address '172.16.200.2/28'
set interfaces ethernet eth1 description 'SEC350-MGMT'
set protocols rip interface eth0
set protocols rip network '172.16.200.0/28'
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
set service dns forwarding allow-from '172.16.200.0/28'
set service dns forwarding listen-address '172.16.200.2'
set service dns forwarding name-server 172.16.150.2
set service ssh
set system host-name 'vyos'
set system option reboot-on-upgrade-failure '5'
set system sysctl parameter net.ipv4.conf.all.rp_filter value '0'
set system sysctl parameter net.ipv4.conf.default.rp_filter value '0'
set system syslog local facility all level 'info'
set system syslog local facility local7 level 'debug'
```