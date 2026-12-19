\# NAT / PAT



\## 1. 실습 목적



\- ISP 라우터 및 외부 서버를 추가하고 NAT/PAT 구성

\- 기업 내부 네트워크와 외부 네트워크 간 통신 구현



\## 2. 네트워크 정보



\### 외부 네트워크



| Device | Interface | IP Address |

|---|---|---|

| HQ-R1 | Gi0/2 | 203.0.113.1/30 |

| ISP-R1 | Gi0/0 | 203.0.113.2/30 |

| ISP-R1 | Gi0/1 | 198.51.100.1/24 |

| EXT-SERVER | Fa0 | 198.51.100.10/24 |



\- EXT-SERVER Default Gateway: `198.51.100.1`

\- NAT Device: `HQ-R1`

\- Translation Address: `203.0.113.1`



외부 네트워크는 실제 인터넷이 아닌 시뮬레이션 환경으로 구성하며, 문서 및 예제용으로 예약된 IP 주소 대역 사용



\## 3. Default Routing



\### HQ-R1



외부 네트워크로 향하는 패킷을 ISP-R1으로 전달하기 위해 Default Route 설정



```cisco

ip route 0.0.0.0 0.0.0.0 203.0.113.2

```



\### Default Route 광고



기존 OSPF를 활용하여 HQ-R1의 Default Route를 BR-R1에 전파하도록 설정



```cisco

router ospf 1

&#x20;default-information originate

```



이를 통해 지사에서 발생한 외부 네트워크 트래픽도 별도의 Static Route 설정 없이 HQ-R1으로 전달되도록 구성



\## 4. PAT 구성



\### NAT Access List



본사와 지사 네트워크를 NAT 변환 대상으로 지정



```cisco

ip access-list standard NAT-SOURCES

&#x20;permit 192.168.10.0 0.0.0.255

&#x20;permit 192.168.20.0 0.0.0.255

```



\### NAT Interfaces



| Interface | Network | NAT Direction |

|---|---|---|

| Gi0/0.10 | Development | Inside |

| Gi0/0.20 | Sales | Inside |

| Gi0/0.30 | Administration | Inside |

| Gi0/0.40 | Server | Inside |

| Gi0/1 | Branch | Inside |

| Gi0/2 | ISP | Outside |



```cisco

interface GigabitEthernet0/0.10

&#x20;ip nat inside



interface GigabitEthernet0/0.20

&#x20;ip nat inside



interface GigabitEthernet0/0.30

&#x20;ip nat inside



interface GigabitEthernet0/0.40

&#x20;ip nat inside



interface GigabitEthernet0/1

&#x20;ip nat inside



interface GigabitEthernet0/2

&#x20;ip nat outside

```



\### NAT Overload



```cisco

ip nat inside source list NAT-SOURCES interface GigabitEthernet0/2 overload

```



NAT Overload를 적용하여 본사와 지사의 여러 사설 IP 주소가 HQ-R1의 외부 인터페이스 주소인 `203.0.113.1`을 공유하도록 구성



\## 5. 동작 검증



\### Routing 검증



```cisco

show ip route

```



HQ-R1에 설정한 Static Default Route와 BR-R1에서 OSPF를 통해 학습한 Default Route 확인



\### 연결 테스트



| Source | Destination | Before PAT | After PAT |

|---|---|---|---|

| Development | EXT-SERVER | Fail | Success |

| Sales | EXT-SERVER | Fail | Success |

| Administration | EXT-SERVER | Fail | Success |

| Branch | EXT-SERVER | Fail | Success |



PAT 설정 전후의 외부 서버 통신 결과를 비교하여 주소 변환 설정의 동작 여부 검증



\### NAT 검증



```cisco

show ip nat translations

show ip nat statistics

```



NAT 통계를 확인하여 Inside/Outside 인터페이스 설정 상태와 동적 주소 변환 항목 생성 여부 검증



```text

Total translations: 12 (0 static, 12 dynamic, 12 extended)

Hits: 20  Misses: 20

Expired translations: 8

```



통계 확인 시점에 12개의 동적 확장 변환 항목이 생성되어 유지되고 있음을 확인



\## 6. 실습 결과



\- Default Route를 사용하여 구체적인 경로가 등록되지 않은 목적지에 대한 패킷 전달 경로를 설정

\- OSPF를 통해 Default Route를 다른 라우터에 전파 성공

\- Standard ACL을 활용하여 NAT 변환 대상 네트워크 지정 완료

\- PAT를 통해 여러 내부 단말이 하나의 외부 IP 주소 공유하도록 설정 완료

