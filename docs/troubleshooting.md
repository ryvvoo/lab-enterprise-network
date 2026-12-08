# Network Troubleshooting

## Case 01. Default Gateway 설정 누락으로 인한 VLAN 간 통신 장애

### 1. 장애 현상

- 각 단말에서 자신의 VLAN에 속한 게이트웨이로 ping 성공
- 서로 다른 VLAN의 게이트웨이 및 단말로 ping 실패

### 2. 원인 분석

| 점검 항목 | 사용 명령어 | 결과 |
|---|---|---|
| 물리적 연결 및 인터페이스 상태 | show ip interface brief | 정상 |
| Trunk 설정 | show interfaces trunk | 정상 |
| 라우팅 경로 | show ip route | 정상 |
| 단말 IP 설정 | 단말 IP Configuration 확인 | Default Gateway 설정 누락 |

라우터 및 스위치의 설정이 정상적으로 동작하는 것을 확인한 후 단말 설정으로 장애 범위를 좁혀 원인 파악

### 3. 장애 원인

단말의 Default Gateway 설정 누락으로 인해 다른 서브넷을 목적지로 하는 패킷을 라우터에 전달하지 못함.

동일 서브넷에 속한 게이트웨이 자체와의 통신은 가능했기 때문에 게이트웨이 ping 테스트만으로는 설정 누락 여부를 판단할 수 없었음.

### 4. 해결 방법

각 단말에 소속 VLAN의 Default Gateway 주소 설정

| VLAN | Default Gateway |
|---|---|
| 10 | 192.168.10.1 |
| 20 | 192.168.10.65 |
| 30 | 192.168.10.97 |
| 40 | 192.168.10.113 |

### 5. 조치 결과

- VLAN 간 ping 재검증 완료
- Inter-VLAN 통신 정상 확인

### 6. 개선 방향

- 단말 IP 설정 시 IP Address, Subnet Mask, Default Gateway를 함께 검증
- 동일 서브넷 및 외부 서브넷 통신 테스트를 구분하여 수행
- 향후 DHCP 도입을 통해 수동 주소 설정 과정에서 발생하는 오류 감소