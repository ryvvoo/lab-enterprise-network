\# OSPF Dynamic Routing



\## 1. 실습 목적



\- Static Routing과 Dynamic Routing의 차이 이해

\- Single-Area OSPF를 이용한 본사 및 지사 간 동적 라우팅 구성

\- Administrative Distance, Metric, Longest Prefix Match에 따른 경로 선택 방식 이해

\- 링크 단절 및 복구에 따른 OSPF 경로 변화 검증



\## 2. 네트워크 구성



기존 본사 및 지사 네트워크에 OSPF를 적용하였다. 네트워크 규모를 고려하여 모든 OSPF 대상 인터페이스를 Area 0에 포함하는 Single-Area OSPF 방식으로 구성하였다.



| Network | Network Address | Wildcard Mask |

|---|---|---|

| DEV | 192.168.10.0/26 | 0.0.0.63 |

| SALES | 192.168.10.64/27 | 0.0.0.31 |

| ADMIN | 192.168.10.96/28 | 0.0.0.15 |

| SERVER | 192.168.10.112/28 | 0.0.0.15 |

| HQ-BR Link | 10.0.0.0/30 | 0.0.0.3 |

| Branch LAN | 192.168.20.0/24 | 0.0.0.255 |



\### OSPF 설정 정보



| Router | Process ID | Router ID | Area |

|---|---|---|---|

| HQ-R1 | 1 | 1.1.1.1 | 0 |

| BR-R1 | 1 | 2.2.2.2 | 0 |



\## 3. OSPF Configuration



\### HQ-R1



```cisco

router ospf 1

&#x20;router-id 1.1.1.1

&#x20;network 10.0.0.0 0.0.0.3 area 0

&#x20;network 192.168.10.0 0.0.0.63 area 0

&#x20;network 192.168.10.64 0.0.0.31 area 0

&#x20;network 192.168.10.96 0.0.0.15 area 0

&#x20;network 192.168.10.112 0.0.0.15 area 0

&#x20;passive-interface default

&#x20;no passive-interface GigabitEthernet0/1

```



\### BR-R1



```cisco

router ospf 1

&#x20;router-id 2.2.2.2

&#x20;network 10.0.0.0 0.0.0.3 area 0

&#x20;network 192.168.20.0 0.0.0.255 area 0

&#x20;passive-interface default

&#x20;no passive-interface GigabitEthernet0/1

```



\- 단말이 연결된 네트워크에서 불필요한 OSPF Hello 패킷이 전송되지 않도록 Passive Interface 설정

\- 본사와 지사 라우터가 연결된 GigabitEthernet0/1 인터페이스에서만 OSPF 이웃 관계를 형성하도록 구성



\## 4. OSPF Neighbor 확인



```cisco

show ip ospf neighbor

```



\### HQ-R1



```text

Neighbor ID     Pri   State       Dead Time   Address     Interface

2.2.2.2           1   FULL/BDR    00:00:32    10.0.0.2    GigabitEthernet0/1

```



\### BR-R1



```text

Neighbor ID     Pri   State       Dead Time   Address     Interface

1.1.1.1           1   FULL/DR     00:00:36    10.0.0.1    GigabitEthernet0/1

```



\- 두 라우터의 Neighbor 상태 FULL

\- OSPF 인접 관계 형성 및 링크 상태 데이터베이스 동기화 완료



\## 5. Routing Table 분석



기존 Static Route를 유지한 상태에서 OSPF를 설정하고, 각 라우터의 경로 선택 결과 비교



\### 5.1. Administrative Distance



HQ-R1에서 지사 네트워크에 대한 경로 조회



```cisco

show ip route 192.168.20.10

```



```text

Routing entry for 192.168.20.0/24

Known via "static", distance 1, metric 0

```



Static Route와 OSPF Route의 목적지 프리픽스가 동일하므로 Administrative Distance가 낮은 Static Route가 라우팅 테이블에 등록됨



| Routing Method | Destination | AD |

|---|---|---|

| Static | 192.168.20.0/24 | 1 |

| OSPF | 192.168.20.0/24 | 110 |



\### 5.2. Longest Prefix Match



BR-R1에서는 기존 정적 요약 경로와 OSPF로 학습한 세부 경로가 라우팅 테이블에 함께 등록됨



```text

S 192.168.10.0/25   \[1/0]   via 10.0.0.1

O 192.168.10.0/26   \[110/2] via 10.0.0.1

O 192.168.10.64/27  \[110/2] via 10.0.0.1

O 192.168.10.96/28  \[110/2] via 10.0.0.1

O 192.168.10.112/28 \[110/2] via 10.0.0.1

```



DEV 네트워크에 속하는 IP 주소에 대한 경로 조회



```cisco

show ip route 192.168.10.7

```



```text

Routing entry for 192.168.10.0/26

Known via "ospf 1", distance 110, metric 2, type intra area

```



Static Route의 AD가 더 낮지만, OSPF Route의 프리픽스 길이가 더 길기 때문에 실제 패킷 전달 시 OSPF 경로가 선택됨



\-> 동일한 목적지 프리픽스에 대한 경로 등록에는 AD가 적용되며, 실제 패킷 전달 시에는 Longest Prefix Match를 기반으로 경로를 선택



\## 6. Static Routing to OSPF



OSPF 동작을 확인한 후 기존 Static Route를 제거



\### HQ-R1



```cisco

no ip route 192.168.20.0 255.255.255.0 10.0.0.2

```



\### BR-R1



```cisco

no ip route 192.168.10.0 255.255.255.128 10.0.0.1

```



Static Route 제거 후 OSPF로 학습한 경로가 정상적으로 라우팅 테이블에 등록됨



| Router | OSPF Learned Network |

|---|---|

| HQ-R1 | 192.168.20.0/24 |

| BR-R1 | 192.168.10.0/26 |

| BR-R1 | 192.168.10.64/27 |

| BR-R1 | 192.168.10.96/28 |

| BR-R1 | 192.168.10.112/28 |



본사 및 지사 단말 간 Ping 테스트를 수행하여 Static Route 없이도 정상적으로 통신 가능



\## 7. 링크 단절 테스트



HQ-R1의 GigabitEthernet0/1 인터페이스를 비활성화하여 본사와 지사 간 링크 단절 상황 구성



```cisco

interface GigabitEthernet0/1

&#x20;shutdown

```



인터페이스, OSPF Neighbor 및 라우팅 테이블의 상태 변화 확인



```cisco

show ip interface brief

show ip ospf neighbor

show ip route

```



\### 검증 결과



\- HQ-R1과 BR-R1 간 OSPF 이웃 관계 해제

\- HQ-R1의 지사 네트워크에 대한 OSPF 경로 제거

\- BR-R1의 본사 네트워크에 대한 OSPF 경로 제거

\- 본사와 지사 간 통신 실패

\- 본사 내부 VLAN 간 통신 유지



링크 상태 변화에 따라 OSPF 경로가 동적으로 제거되며, 라우팅 테이블과 Ping 테스트로 링크 단절의 영향 범위 확인 가능



