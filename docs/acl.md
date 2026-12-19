\# Access Control List (ACL)



\## 1. 실습 목적



\- 부서별 네트워크 접근 권한을 제어하기 위해 Extended ACL 구성

\- Sales 네트워크에서 Server 네트워크로의 접근 차단 후 패킷의 통과 여부 검증



\## 2. 접근 제한 정책



| Source | Destination | Action |

|---|---|---|

| Sales | Server | Deny |

| Sales | Other Networks | Permit |

| Development | Server | Permit |

| Administration | Server | Permit |

| Branch | Server | Permit |



출발지와 목적지 IP 주소를 함께 검사해야 하므로 Standard ACL이 아닌 Extended ACL을 사용



\## 3. 네트워크 정보



| Network | Network Address | Wildcard Mask |

|---|---|---|

| Sales | 192.168.10.64/27 | 0.0.0.31 |

| Server | 192.168.10.112/28 | 0.0.0.15 |



\- Server IP: `192.168.10.120/28`

\- ACL Name: `SALES-FILTER`

\- Device: `HQ-R1`

\- Interface: `GigabitEthernet0/0.20`

\- Direction: Inbound



\## 4. ACL 구성



\### Extended ACL



```cisco

ip access-list extended SALES-FILTER

&#x20;deny ip 192.168.10.64 0.0.0.31 192.168.10.112 0.0.0.15

&#x20;permit ip any any

```



\- `deny ip`: Sales에서 Server 네트워크로 향하는 모든 IP 패킷 차단

\- `permit ip any any`: 나머지 IP 패킷 허용



\### Interface 구성



```cisco

interface GigabitEthernet0/0.20

&#x20;ip access-group SALES-FILTER in

```



Sales 네트워크에서 발생한 불필요한 트래픽을 출발지 가까이에서 차단하기 위해 HQ-R1의 Sales VLAN 서브인터페이스에 Inbound 방향으로 적용



\## 5. 동작 검증



\### 연결 테스트



| Source | Destination | Expected Result |

|---|---|---|

| Sales | Server | Blocked |

| Sales | Development | Success |

| Sales | Administration | Success |

| Sales | Branch | Success |

| Development | Server | Success |

| Administration | Server | Success |

| Branch | Server | Success |



\### ACL 검증



```cisco

show access-lists

show ip interface GigabitEthernet0/0.20

```



ACL 적용 후 `show access-lists` 명령어를 통해 각 규칙에 매칭된 패킷 수 확인



```text

Extended IP access list SALES-FILTER

&#x20;   10 deny ip 192.168.10.64 0.0.0.31 192.168.10.112 0.0.0.15 (4 match(es))

&#x20;   20 permit ip any any (12 match(es))

```



차단 및 허용 규칙에 패킷이 매칭된 것을 확인하여 ACL이 동작하고 있음을 검증



\## 6. 실습 결과



\- Sales 네트워크의 Server 네트워크 접근 차단 성공

\- Ping 테스트 및 ACL 매칭 횟수를 통한 정책 검증

