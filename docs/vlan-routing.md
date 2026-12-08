# VLAN 및 Inter-VLAN Routing 구축

## 1. 구축 목적

- VLAN을 통한 부서별 네트워크 분리
- Trunk를 이용한 복수 VLAN 트래픽 전달
- Router-on-a-Stick 방식의 VLAN 간 라우팅 구현

## 2. 네트워크 구성

### 장비 구성

| 장비명 | 모델 | 역할 |
|---|---|---|
| HQ-R1 | Cisco 2911 | VLAN 간 라우팅 |
| HQ-SW1 | Cisco 2960 | VLAN 분리 및 프레임 전달 |

### VLAN 및 포트 할당

| VLAN | 부서 | Access Port |
|---|---|---|
| 10 | Development | Fa0/1, Fa0/2 |
| 20 | Sales | Fa0/3, Fa0/4 |
| 30 | Administration | Fa0/5 |
| 40 | Server | Fa0/6 |

### Trunk 연결

HQ-R1(Gi0/0) — HQ-SW1(Gi0/1)

## 3. Trunk 설정

단일 물리적 링크를 통해 VLAN 10, 20, 30, 40의 트래픽을 전달하도록 구성

**HQ-SW1 설정**

```shell
interface gigabitEthernet 0/1
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40
```

## 4. Inter-VLAN Routing 설정

Router-on-a-Stick 방식을 적용하여 하나의 물리적 인터페이스에 VLAN별 Sub-interface 구성

**HQ-R1 설정**

```shell
interface gigabitEthernet 0/0
no shutdown
exit

interface gigabitEthernet 0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.192
exit

interface gigabitEthernet 0/0.20
encapsulation dot1Q 20
ip address 192.168.10.65 255.255.255.224
exit

interface gigabitEthernet 0/0.30
encapsulation dot1Q 30
ip address 192.168.10.97 255.255.255.240
exit

interface gigabitEthernet 0/0.40
encapsulation dot1Q 40
ip address 192.168.10.113 255.255.255.240
exit
```

## 5. 설정 검증

### 5.1 Trunk 상태 확인

```shell
show interfaces trunk
```

| 항목 | 결과 |
|---|---|
| Interface | Gig0/1 |
| Encapsulation | 802.1Q |
| Status | trunking |
| Allowed VLAN | 10,20,30,40 |
| Forwarding VLAN | 10,20,30,40 |

모든 대상 VLAN의 Trunk 전달 상태 정상 확인

### 5.2 라우터 인터페이스 확인

```shell
show ip interface brief
```

| Interface | IP Address | Status | Protocol |
|---|---|---|---|
| Gi0/0 | unassigned | up | up |
| Gi0/0.10 | 192.168.10.1 | up | up |
| Gi0/0.20 | 192.168.10.65 | up | up |
| Gi0/0.30 | 192.168.10.97 | up | up |
| Gi0/0.40 | 192.168.10.113 | up | up |

물리적 인터페이스 및 4개 Sub-interface의 정상 동작 확인

### 5.3 Routing Table 확인

```shell
show ip route
```

| Network | Type | Interface |
|---|---|---|
| 192.168.10.0/26 | Connected | Gi0/0.10 |
| 192.168.10.64/27 | Connected | Gi0/0.20 |
| 192.168.10.96/28 | Connected | Gi0/0.30 |
| 192.168.10.112/28 | Connected | Gi0/0.40 |

4개 서브넷의 Connected Route 및 각 인터페이스의 Local Route 등록 확인

### 5.4 ARP Table 확인

```shell
show ip arp
```

| IP Address | MAC Address | Interface |
|---|---|---|
| 192.168.10.10 | 00E0.A32B.134D | Gi0/0.10 |
| 192.168.10.70 | 0030.F274.5BE4 | Gi0/0.20 |

VLAN 간 통신 과정에서 라우터의 단말별 IP-MAC 매핑 정보 학습 확인

### 5.5 MAC Address Table 확인

```shell
show mac address-table
```

| VLAN | MAC Address | Port |
|---|---|---|
| 10 | 0001.4202.da01 | Gi0/1 |
| 10 | 00e0.a32b.134d | Fa0/1 |
| 20 | 0001.4202.da01 | Gi0/1 |
| 20 | 0030.f274.5be4 | Fa0/3 |

스위치의 VLAN별 MAC 주소 및 수신 포트 동적 학습 확인

## 6. 통신 테스트

| 테스트 항목 | Routing 적용 전 | Routing 적용 후 |
|---|---|---|
| 동일 VLAN 내 통신 | 성공 | 성공 |
| Development ↔ Sales | 실패 | 성공 |
| Development ↔ Administration | 실패 | 성공 |
| Development ↔ Server | 실패 | 성공 |
| Sales ↔ Server | 실패 | 성공 |
| Administration ↔ Server | 실패 | 성공 |

ICMP ping 테스트를 통해 VLAN 간 통신 가능 여부 검증

## 7. 구축 결과

- IEEE 802.1Q 기반 Trunk 구성 완료
- Router-on-a-Stick 기반 Inter-VLAN Routing 구현
- Routing Table, ARP Table, MAC Address Table을 활용한 네트워크 동작 검증
- Default Gateway 설정 누락에 따른 통신 장애 분석 및 해결