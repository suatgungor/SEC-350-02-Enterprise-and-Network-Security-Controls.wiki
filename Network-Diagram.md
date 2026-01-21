```mermaid
flowchart LR

%% =========================
%% SEC350 - Lab 01 Network
%% =========================

%% ----- Classes / Colors (optional, some renderers may ignore) -----
classDef wan     fill:#e3f2fd,stroke:#1565c0,stroke-width:1px;
classDef fw      fill:#fff3e0,stroke:#ef6c00,stroke-width:1px;
classDef dmz     fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px;
classDef lan     fill:#f3e5f5,stroke:#6a1b9a,stroke-width:1px;
classDef service fill:#ffffff,stroke:#424242,stroke-dasharray: 3 3;

%% ----- WAN / Internet Segment -----
subgraph WAN["WAN / Internet<br/>10.0.17.0/24"]
  RW01["rw01-suat.gungor<br/>(Road Warrior)<br/>IP: 10.0.17.x<br/>GW: 10.0.17.2"]
  EDGEGW["SEC350 Edge Gateway<br/>IP: 10.0.17.2"]
end
class WAN,RW01,EDGEGW wan;

%% ----- Firewall / Router -----
subgraph FW["fw01-suat.gungor<br/>(VyOS Firewall / Router)"]
  ETH0["eth0 (WAN)<br/>10.0.17.115/24<br/>GW/DNS: 10.0.17.2"]
  ETH1["eth1 (DMZ)<br/>172.16.50.2/29<br/>DNS Fwd listen: 172.16.50.2"]
  ETH2["eth2 (LAN)<br/>172.16.150.2/24"]
end
class FW,ETH0,ETH1,ETH2 fw;

%% ----- DMZ Segment -----
subgraph DMZ["DMZ<br/>172.16.50.0/29"]
  WEB01["web01-suat.gungor<br/>IP: 172.16.50.3/29<br/>GW/DNS: 172.16.50.2<br/>Service: HTTP (80)"]
  LOG01["log01-suat.gungor<br/>IP: 172.16.50.5/29<br/>GW/DNS: 172.16.50.2<br/>Service: rsyslog (UDP/TCP 514)"]
end
class DMZ,WEB01,LOG01 dmz;

%% ----- LAN Segment -----
subgraph LAN["LAN<br/>172.16.150.0/24"]
  LANHOSTS["Future LAN hosts<br/>(Not used in Lab 01)"]
end
class LAN,LANHOSTS lan;

%% ----- Physical / Logical Connections -----
RW01 --> EDGEGW
EDGEGW --> ETH0

ETH1 --> WEB01
ETH1 --> LOG01

ETH2 --> LANHOSTS

%% ----- Key Flows / Services -----
WEB01 -. "Syslog<br/>UDP/TCP 514" .-> LOG01
WEB01 -. "HTTP to Internet<br/>via NAT on fw01 eth0" .-> ETH0
RW01 -. "Static route:<br/>172.16.50.0/29 via 10.0.17.115" .-> ETH0
```
