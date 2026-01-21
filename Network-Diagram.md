flowchart LR

%% =========================
%% Lab 01: Routing + DMZ
%% =========================

subgraph WAN["WAN 10.0.17.0/24"]
  RW01["rw01-suat.gungor\n(Road Warrior)\nGW: 10.0.17.2"]
end

subgraph FW["fw01-suat.gungor (VyOS Router/Firewall)"]
  ETH0["eth0 (WAN)\n10.0.17.115/24\nGW: 10.0.17.2\nDNS: 10.0.17.2"]
  ETH1["eth1 (DMZ)\n172.16.50.2/29\nDNS fwd listen: 172.16.50.2"]
  ETH2["eth2 (LAN)\n172.16.150.2/24"]
end

subgraph DMZ["DMZ 172.16.50.0/29"]
  WEB01["web01-suat.gungor\n172.16.50.3/29\nGW/DNS: 172.16.50.2\nhttpd enabled"]
  LOG01["log01-suat.gungor\n172.16.50.5/29\nGW/DNS: 172.16.50.2\nrsyslog server :514 UDP/TCP"]
end

subgraph LAN["LAN 172.16.150.0/24"]
  LAN_NOTE["(No LAN hosts used in Lab 01)\nReserved for later labs"]
end

%% Connections
RW01 --- ETH0
ETH1 --- WEB01
ETH1 --- LOG01
ETH2 --- LAN_NOTE

%% Key services/flows
WEB01 -. "Syslog UDP 514" .-> LOG01
WEB01 -. "NAT to Internet via eth0" .-> ETH0
RW01 -. "Static route: 172.16.50.0/29 via 10.0.17.115" .-> ETH0
