# IP Addressing Plan

## 주소 공간

본사 내부 네트워크의 주소 공간으로 `192.168.10.0/24`를 사용

부서별 요구 호스트 수에 따라 VLSM을 적용하여 Development, Sales, Administration, Server 네트워크로 분할

## 서브넷 할당

| Network | Required Hosts | Subnet | Usable Host Range | Broadcast |
|---|---:|---|---|---|
| Development | 50 | 192.168.10.0/26 | 192.168.10.1 - 192.168.10.62 | 192.168.10.63 |
| Sales | 25 | 192.168.10.64/27 | 192.168.10.65 - 192.168.10.94 | 192.168.10.95 |
| Administration | 10 | 192.168.10.96/28 | 192.168.10.97 - 192.168.10.110 | 192.168.10.111 |
| Server | 10 | 192.168.10.112/28 | 192.168.10.113 - 192.168.10.126 | 192.168.10.127 |

`192.168.10.128 - 192.168.10.255` 영역은 향후 네트워크 확장을 위해 현재 할당하지 않음

## 설계 근거

각 부서의 예상 단말 수를 수용할 수 있는 가장 작은 서브넷 할당

| Network | Required Hosts | Prefix | Usable Hosts |
|---|---:|---|---:|
| Development | 50 | /26 | 62 |
| Sales | 25 | /27 | 30 |
| Administration | 10 | /28 | 14 |
| Server | 10 | /28 | 14 |

부서별 네트워크를 분리하여 이후 VLAN, Inter-VLAN Routing 및 ACL을 적용할 수 있도록 설계함


## Default Gateway 할당

각 서브넷의 첫 번째 사용 가능한 IP 주소를 Default Gateway로 지정하여 주소 관리의 일관성 확보

| VLAN | Network | Subnet Mask | Default Gateway |
|---|---|---|---|
| 10 (Development) | 192.168.10.0/26 | 255.255.255.192 | 192.168.10.1 |
| 20 (Sales) | 192.168.10.64/27 | 255.255.255.224 | 192.168.10.65 |
| 30 (Administration) | 192.168.10.96/28 | 255.255.255.240 | 192.168.10.97 |
| 40 (Server) | 192.168.10.112/28 | 255.255.255.240 | 192.168.10.113 |


HQ-R1의 VLAN별 Sub-interface에 해당 IP 주소를 할당하고, 각 단말의 Default Gateway로 지정

## 외부망

| Network | Network Address | Subnet Mask |
|---|---|---|
| HQ-ISP Link | 203.0.113.0/30 | 255.255.255.252 |
| External Server Network | 198.51.100.0/24 | 255.255.255.0 |

| Device | Interface | IP Address |
|---|---|---|
| HQ-R1 | Gi0/2 | 203.0.113.1/30 |
| ISP-R1 | Gi0/0 | 203.0.113.2/30 |
| ISP-R1 | Gi0/1 | 198.51.100.1/24 |
| EXT-SERVER | Fa0 | 198.51.100.10/24 |

(외부 네트워크 모의 구성을 위해 문서용 IP 주소 대역 사용)
