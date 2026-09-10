\# IP Addressing Plan



\## Address Space



NexaTech 본사 내부 네트워크의 주소 공간으로 `192.168.10.0/24`를 사용한다.



부서별 요구 호스트 수에 따라 VLSM을 적용하여 Development, Sales, Administration, Server 네트워크로 분할하였다.



\## Subnet Allocation



| Network | Required Hosts | Subnet | Usable Host Range | Broadcast |

|---|---:|---|---|---|

| Development | 50 | 192.168.10.0/26 | 192.168.10.1 - 192.168.10.62 | 192.168.10.63 |

| Sales | 25 | 192.168.10.64/27 | 192.168.10.65 - 192.168.10.94 | 192.168.10.95 |

| Administration | 10 | 192.168.10.96/28 | 192.168.10.97 - 192.168.10.110 | 192.168.10.111 |

| Server | 10 | 192.168.10.112/28 | 192.168.10.113 - 192.168.10.126 | 192.168.10.127 |



`192.168.10.128 - 192.168.10.255` 영역은 향후 네트워크 확장을 위해 현재 할당하지 않는다.



\## Design Rationale



각 부서의 예상 단말 수를 수용할 수 있는 가장 작은 서브넷을 할당하였다.



\- Development: 50 hosts → `/26` (62 usable hosts)

\- Sales: 25 hosts → `/27` (30 usable hosts)

\- Administration: 10 hosts → `/28` (14 usable hosts)

\- Server: 10 hosts → `/28` (14 usable hosts)



부서별 네트워크를 분리하여 이후 VLAN, Inter-VLAN Routing 및 ACL을 적용할 수 있도록 설계하였다.

