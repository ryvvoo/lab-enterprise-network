# DHCP Configuration

## 1. 실습 목적

- 부서별 단말의 IP 주소 자동 할당을 통한 네트워크 관리 효율성 향상
- VLAN별 DHCP Pool 구성
- DHCP 패킷 분석을 통한 주소 할당 원리 이해
- DHCP 적용 이후 네트워크 통신 정상 여부 검증

## 2. DHCP 주소 할당 설계

HQ-R1을 DHCP 서버로 구성하고 부서별 네트워크에 독립적인 DHCP Pool을 생성하였다.

| VLAN | Department | Network | Gateway | DHCP Range |
|---|---|---|---|---|
| 10 | Development | 192.168.10.0/26 | 192.168.10.1 | 192.168.10.6~62 |
| 20 | Sales | 192.168.10.64/27 | 192.168.10.65 | 192.168.10.70~94 |
| 30 | Administration | 192.168.10.96/28 | 192.168.10.97 | 192.168.10.102~110 |
| 40 | Server | 192.168.10.112/28 | 192.168.10.113 | Static IP |

각 직원용 네트워크의 첫 5개 호스트 주소는 Gateway 및 향후 고정 IP 할당을 위해 DHCP 할당 대상에서 제외하였다.

서버는 안정적인 서비스 접근을 위해 기존 Static IP를 유지하였다.

## 3. DHCP Configuration

### Excluded Address

```
ip dhcp excluded-address 192.168.10.1 192.168.10.5
ip dhcp excluded-address 192.168.10.65 192.168.10.69
ip dhcp excluded-address 192.168.10.97 192.168.10.101
```

### DHCP Pool

```
ip dhcp pool DEVELOPMENT
 network 192.168.10.0 255.255.255.192
 default-router 192.168.10.1

ip dhcp pool SALES
 network 192.168.10.64 255.255.255.224
 default-router 192.168.10.65

ip dhcp pool ADMIN
 network 192.168.10.96 255.255.255.240
 default-router 192.168.10.97
```

## 4. DHCP Verification

DHCP 설정 및 IP 임대 현황을 확인하였다.

```
show ip dhcp pool
show ip dhcp binding
```

| DHCP Pool | 할당 단말 수 | 자동 할당 가능 주소 수 |
|---|---:|---:|
| DEVELOPMENT | 2 | 57 |
| SALES | 2 | 25 |
| ADMIN | 1 | 9 |

직원용 PC 5대에 각 VLAN의 네트워크 범위에 해당하는 IP 주소, Subnet Mask 및 Default Gateway가 정상적으로 할당됨을 확인하였다.

### Connectivity Test

| 테스트 항목 | 결과 |
|---|---|
| PC → Default Gateway | PASS |
| 동일 VLAN 내 단말 간 통신 | PASS |
| 서로 다른 VLAN 간 통신 | PASS |
| 직원용 PC → Server | PASS |

## 5. DHCP Packet Analysis

Packet Tracer의 Simulation Mode에서 DEV-PC1의 IP 주소 반환 및 재할당 과정을 관찰하였다.

```
ipconfig /release
ipconfig /renew
```

DHCP의 기본 주소 할당 절차

- Discover: DHCP 서버 탐색
- Offer: 사용 가능한 IP 주소 제안
- Request: 제안받은 IP 주소 사용 요청
- ACK: IP 주소 임대 승인

### DHCP 서버 응답 패킷 분석

| Header | Field | Value |
|---|---|---|
| Ethernet II | Destination MAC | FFFF.FFFF.FFFF |
| IPv4 | Source IP | 192.168.10.1 |
| IPv4 | Destination IP | 255.255.255.255 |
| UDP | Source Port | 67 |
| UDP | Destination Port | 68 |
| DHCP | Client Address | 0.0.0.0 |
| DHCP | Your Client Address | 192.168.10.6 |
| DHCP | Client Hardware Address | 00E0.A32B.134D |

브로드캐스트 패킷이 동일 VLAN 내 단말에 전달되는 것을 확인하였다. DHCP 응답 내부에는 대상 클라이언트를 식별하기 위한 정보가 포함되어 있으며, 해당 요청과 관련 없는 단말은 응답을 처리하지 않는다.

이를 통해 VLAN의 브로드캐스트 도메인 분리와 DHCP 클라이언트 식별 원리를 확인하였다.

## 6. Result

- VLAN별 DHCP Pool 구성 완료
- 직원용 PC 5대의 IP 자동 할당 성공
- 기존 Inter-VLAN Routing 및 서버 통신 정상 동작 확인
- DHCP 응답 패킷의 Ethernet, IPv4, UDP 및 DHCP 헤더 분석 완료