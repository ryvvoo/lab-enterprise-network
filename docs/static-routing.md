# Static Routing

## 1. 실습 목적

- 본사 및 지사 네트워크 간 통신 환경 구축
- 정적 라우팅을 통한 원격 네트워크 경로 설정
- Route Summarization을 통한 라우팅 테이블 최적화
- 라우팅 장애 재현 및 원인 분석, 복구

## 2. 네트워크 구성

기존 본사 네트워크에 지사 라우터, 스위치 및 PC를 추가하여 서로 다른 네트워크 간 통신 환경 구성

| 구분 | 네트워크 |
|---|---|
| 본사 DEV | 192.168.10.0/26 |
| 본사 SALES | 192.168.10.64/27 |
| 본사 ADMIN | 192.168.10.96/28 |
| 본사 SERVER | 192.168.10.112/28 |
| 라우터 간 연결 | 10.0.0.0/30 |
| 지사 | 192.168.20.0/24 |

## 3. Static Routing 설정

### HQ-R1 (본사)

- Destination: 192.168.20.0/24
- Next Hop: 10.0.0.2

### BR-R1 (지사)

- 본사 VLAN별 정적 경로 4개 등록
- Next Hop: 10.0.0.1

양방향 정적 경로 설정 후 본사와 지사 단말 간 통신 정상 확인

## 4. Route Summarization

본사의 4개 서브넷이 192.168.10.0~192.168.10.127 범위에 연속적으로 위치하며 동일한 Next Hop을 사용한다는 점을 기반으로 요약 경로 적용

- Summary Route: 192.168.10.0/25
- Subnet Mask: 255.255.255.128
- Next Hop: 10.0.0.1

| 구분 | R2 Static Route 수 |
|---|---:|
| 적용 전 | 4 |
| 적용 후 | 1 |

정적 경로 수 75% 감소 및 요약 적용 후 정상 통신 확인

## 5. Troubleshooting

### Case 1. 응답 경로 누락

- 증상: HQ-R1에서 지사 단말로 ping은 가능하지만 본사 단말에서 지사 단말로 ping 실패
- 원인: BR-R1에 본사 네트워크로 향하는 응답 경로 미등록
- 분석: Simulation Mode를 통해 응답 패킷 폐기 위치 확인
- 해결: BR-R1에 본사 네트워크를 목적지로 하는 Static Route 등록
- 결과: 본사 및 지사 간 양방향 통신 정상화

### Case 2. 잘못된 Next Hop 설정

- 증상: 본사 및 지사 간 통신 실패
- 원인: HQ-R1의 Static Route에 도달 불가능한 Next Hop(10.0.0.5) 지정
- 분석: 인터페이스 상태, 인접 라우터 통신, 라우팅 테이블 및 설정 내용 확인
- 해결: 잘못된 정적 경로 삭제 후 정상 Next Hop(10.0.0.2) 설정
- 결과: 정적 경로 재등록 및 통신 복구 확인

## 6. 검증 명령어

- show ip interface brief
- show ip route
- show running-config
- ping

## 7. 학습 내용

- Directly Connected Network와 Remote Network의 차이
- Static Route 및 Next Hop의 동작 원리
- 요청 경로와 응답 경로 확보의 필요성
- Route Summarization 및 Longest Prefix Match
- 장비 설정과 실제 라우팅 테이블의 차이
- 단계적 네트워크 장애 원인 분석 및 복구

![HQ, BR Network Topology]("C:\Users\y0108\OneDrive\Pictures\hq-br-topology.png")