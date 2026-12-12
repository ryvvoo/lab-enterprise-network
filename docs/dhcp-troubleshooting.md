# DHCP Troubleshooting

## 1. 실습 목적

의도적으로 DHCP 설정 장애를 발생시키고, 장애 증상 확인부터 원인 분석, 설정 복구 및 정상 동작 검증까지의 장애 대응 절차 실습

## 2. Case 1 — Missing DHCP Pool

### 장애 발생

DEVELOPMENT DHCP Pool을 삭제하여 VLAN 10의 IP 자동 할당 장애 발생

```
no ip dhcp pool DEVELOPMENT
```

### 장애 증상

DEV-PC1에서 기존 IP 주소를 반환 후 재할당 요청

```
ipconfig /release
ipconfig /renew
ipconfig
```

- DHCP request failed 메시지 발생
- DHCP 서버로부터 IP 주소 할당 실패
- APIPA 주소 자동 설정
- Default Gateway 미할당

| 항목 | 정상 상태 | 장애 상태 |
|---|---|---|
| IP Address | 192.168.10.6 | 169.254.19.77 |
| Subnet Mask | 255.255.255.192 | 255.255.0.0 |
| Default Gateway | 192.168.10.1 | 0.0.0.0 |

### 원인 분석

```
show ip interface brief
show ip route
show ip dhcp pool
show ip dhcp binding
```

- 라우터 인터페이스 상태 및 라우팅 테이블 점검

- 다른 VLAN의 DHCP 할당 여부 비교를 통한 장애 범위 파악

- DEVELOPMENT DHCP Pool 누락 확인

### 장애 복구

```
ip dhcp pool DEVELOPMENT
 network 192.168.10.0 255.255.255.192
 default-router 192.168.10.1
```

DHCP Pool 재생성 후 단말의 IP 재할당 및 Ping 테스트 수행

### 복구 결과

- DHCP IP 주소 재할당 성공
- 정상적인 Subnet Mask 및 Default Gateway 할당
- 네트워크 통신 복구

## 3. Case 2 — Incorrect Default Gateway

### 장애 발생

DEVELOPMENT DHCP Pool의 Default Gateway를 실제 라우터 인터페이스 주소가 아닌 미사용 IP 주소로 변경

```
ip dhcp pool DEVELOPMENT
 no default-router 192.168.10.1
 default-router 192.168.10.5
```

### 장애 증상

- DHCP IP 주소 할당 성공
- 잘못된 Default Gateway 할당
- 동일 VLAN 내 통신 가능
- 서로 다른 VLAN 간 통신 실패

| 테스트 항목 | 결과 |
|---|---|
| DHCP IP 할당 | PASS |
| DEV-PC1 → DEV-PC2 | PASS |
| DEV-PC1 → 실제 라우터 (192.168.10.1) | PASS |
| DEV-PC1 → 잘못된 Gateway (192.168.10.5) | FAIL |
| DEV-PC1 → SALES | FAIL |
| DEV-PC1 → ADMIN | FAIL |

### 원인 분석

- 동일 네트워크 내 통신은 Default Gateway를 거치지 않으므로 정상 동작

- 다른 네트워크로의 패킷 전달 시 Default Gateway 필요

- DHCP를 통해 할당된 Default Gateway(192.168.10.5)가 실제 라우터 인터페이스 주소와 불일치

- 잘못된 Default Gateway 설정으로 인한 다른 네트워크로의 패킷 전달 실패


### 장애 복구

```
ip dhcp pool DEVELOPMENT
 no default-router 192.168.10.5
 default-router 192.168.10.1
```

- DHCP Pool의 Default Gateway를 실제 라우터 인터페이스 주소로 수정

- 단말의 IP 주소 재할당을 통한 정상적인 Default Gateway 설정 적용

### 복구 결과

- 정상적인 Default Gateway 할당
- 동일 VLAN 내 통신 정상 확인
- Inter-VLAN Routing 정상 동작 확인

## 4. 장애 유형 비교

| 항목 | Case 1 | Case 2 |
|---|---|---|
| 장애 원인 | DHCP Pool 누락 | Gateway 설정 오류 |
| DHCP IP 할당 | 실패 | 성공 |
| IP 주소 | APIPA | 정상 범위 |
| 동일 VLAN 통신 | 기존 사내 단말과 통신 실패 | 성공 |
| Inter-VLAN 통신 | 실패 | 실패 |
| 해결 방법 | DHCP Pool 재생성 | Gateway 설정 수정 |

## 5. Lessons Learned

- APIPA 주소를 통해 DHCP 주소 할당 실패 가능성을 파악할 수 있다.
- DHCP 할당 성공 여부와 실제 네트워크 통신 가능 여부는 별도로 검증해야 한다.
- 동일 VLAN과 다른 VLAN 간 통신 결과를 비교하여 장애 범위를 좁힐 수 있다.
- 인터페이스 상태, 라우팅 테이블, DHCP Pool 및 Binding 정보를 활용하여 장애 원인을 분석할 수 있다.
- 장애 발생 후 설정 복구뿐만 아니라 IP 재할당 및 통신 검증까지 수행해야 한다.