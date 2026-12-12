# Network Troubleshooting

## Default Gateway 설정 누락으로 인한 VLAN 간 통신 장애

### 1. 장애 현상

- 각 단말에서 소속 VLAN의 Default Gateway로 ping 성공
- 서로 다른 VLAN의 Default Gateway 및 단말로 ping 실패

### 2. 원인 분석

| 점검 항목 | 사용 명령어 및 확인 방법 | 결과 |
|---|---|---|
| 물리적 연결 및 인터페이스 상태 | show ip interface brief | 정상 |
| Trunk 설정 | show interfaces trunk | 정상 |
| 라우팅 경로 | show ip route | 정상 |
| 단말 IP 설정 | 단말 IP Configuration 확인 | Default Gateway 설정 누락 |

- 라우터 및 스위치 설정의 정상 동작 확인
- 네트워크 장비 설정 점검 후 단말 설정으로 장애 범위 축소
- 단말 IP Configuration 확인을 통한 Default Gateway 설정 누락 파악

### 3. 장애 원인

- 단말의 Default Gateway 설정 누락
- 다른 서브넷을 목적지로 하는 패킷의 라우터 전달 실패
- 동일 서브넷에 속한 Default Gateway와의 직접 통신 가능
- Default Gateway로의 ping 테스트만으로는 Gateway 설정 누락 여부를 판단하기 어려운 한계 확인

### 4. 장애 복구

각 단말에 소속 VLAN의 Default Gateway 주소 설정

| VLAN | Default Gateway |
|---|---|
| 10 | 192.168.10.1 |
| 20 | 192.168.10.65 |
| 30 | 192.168.10.97 |
| 40 | 192.168.10.113 |

### 5. 복구 결과

- VLAN 간 ping 테스트 재수행
- 서로 다른 VLAN의 Default Gateway 및 단말 간 통신 복구
- Inter-VLAN Routing 정상 동작 확인

### 6. Lessons Learned

- 단말 IP 설정 시 IP Address, Subnet Mask, Default Gateway를 함께 검증해야 한다.
- 동일 서브넷 내 통신과 다른 서브넷 간 통신을 구분하여 테스트해야 한다.
- 네트워크 장비와 단말의 설정을 단계적으로 점검하여 장애 범위를 좁힐 수 있다.
- Default Gateway로의 ping 성공만으로는 단말의 Gateway 설정이 정상인지 판단할 수 없다.
- DHCP를 도입하여 수동 IP 주소 설정 과정에서 발생할 수 있는 오류를 줄일 수 있다.