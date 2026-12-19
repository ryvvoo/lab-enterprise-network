# Enterprise Network Infrastructure Lab

## 프로젝트 개요

Cisco Packet Tracer 기반 기업 네트워크 설계·구축 및 장애 대응 프로젝트입니다.

본사와 지사로 구성된 가상의 기업 네트워크 환경을 구축하고, 부서별 네트워크 분리, IP 주소 설계, 라우팅, 접근 제어 및 네트워크 장애 분석·복구를 실습합니다.

## Network Topology

![Network Topology](images/topology-1219.png)

## 프로젝트 목표

- VLSM 기반 IP 주소 설계 및 효율적인 주소 공간 할당
- 부서별 VLAN 분리 및 Inter-VLAN Routing 구성
- DHCP 기반 IP 주소 자동 할당
- 본사 및 지사 간 Static Routing 및 OSPF 기반 Dynamic Routing 구현
- NAT/PAT 기반 외부 네트워크 연결
- ACL 기반 네트워크 접근 제어
- DNS 및 서버 서비스 구성
- 네트워크 장애 재현, 원인 분석 및 복구

## 네트워크 구성

| 구분 | VLAN | 네트워크 주소 |
|---|---|---|
| HQ - Development | 10 | 192.168.10.0/26 |
| HQ - Sales | 20 | 192.168.10.64/27 |
| HQ - Administration | 30 | 192.168.10.96/28 |
| HQ - Server | 40 | 192.168.10.112/28 |
| Branch Office | - | 192.168.20.0/24 |
| Inter-Router Link | - | 10.0.0.0/30 |

## 프로젝트 진행 현황

- [x] IP Addressing & Subnetting
- [x] VLAN & Trunk Configuration
- [x] Inter-VLAN Routing
- [x] DHCP Configuration
- [x] Static Routing & Route Summarization
- [x] OSPF Dynamic Routing
- [x] ACL
- [x] NAT/PAT
- [ ] DNS & Server Configuration
- [ ] Integrated Network Troubleshooting

## 구축 및 실습 내용

### 1. IP Addressing & Subnetting

- 192.168.10.0/24 주소 공간 기반 본사 네트워크 설계
- 부서별 예상 단말 수를 고려한 VLSM 기반 서브넷 분할
- 본사·지사 및 라우터 간 연결 네트워크 주소 설계

상세 설계 내용: [docs/ip-addressing.md](docs/ip-addressing.md)

### 2. VLAN & Inter-VLAN Routing

- 부서별 VLAN 구성 및 Access Port 할당
- IEEE 802.1Q 기반 Trunk 설정
- Router-on-a-Stick 기반 Inter-VLAN Routing 구성
- 동일 VLAN 및 서로 다른 VLAN 간 통신 검증
- Default Gateway 설정 누락에 따른 통신 장애 분석 및 복구

상세 구축 과정: [docs/vlan-routing.md](docs/vlan-routing.md)

장애 분석 및 해결 과정: [docs/troubleshooting.md](docs/troubleshooting.md)

### 3. DHCP Configuration & Troubleshooting

- VLAN별 DHCP Pool 구성 및 IP 주소 자동 할당
- DHCP를 통한 Subnet Mask 및 Default Gateway 정보 할당
- DHCP Pool 누락 및 Default Gateway 설정 오류에 대한 장애 분석·복구

상세 실습 내용: [docs/dhcp.md](docs/dhcp.md)

장애 분석 및 해결 과정: [docs/dhcp-troubleshooting.md](docs/dhcp-troubleshooting.md)

### 4. Static Routing & Route Summarization

- 본사 및 지사 네트워크 간 정적 라우팅 구성
- 라우팅 테이블 분석 및 양방향 통신 검증
- Route Summarization을 통한 BR-R1의 정적 경로 수 감소 (4개 → 1개)
- Longest Prefix Match 기반 경로 선택 원리 확인
- 응답 경로 누락 및 Next Hop 오류에 대한 장애 분석·복구
- Simulation Mode를 활용한 패킷 전달 및 폐기 과정 분석

상세 실습 내용: [docs/static-routing.md](docs/static-routing.md)

### 5. OSPF Dynamic Routing

- Single-Area OSPF(Area 0)를 이용한 본사 및 지사 간 동적 라우팅 구성
- Router ID, Wildcard Mask 및 Passive Interface 설정
- OSPF Neighbor 상태 및 라우팅 테이블 분석
- Administrative Distance와 Longest Prefix Match에 따른 경로 선택 검증
- Static Routing에서 Dynamic Routing으로 전환
- 링크 단절 및 복구에 따른 OSPF 경로 변화 검증

상세 실습 내용: [docs/ospf-routing.md](docs/ospf-routing.md)

### 6. ACL (Access Control List)

- Extended ACL을 이용한 부서별 네트워크 접근 제어
- Sales 네트워크의 Server 네트워크 접근 차단
- 출발지 인터페이스에 Inbound ACL 적용
- Ping 테스트 및 ACL 매칭 횟수를 통한 정책 검증

상세 실습 내용: [`docs/acl.md`](docs/acl.md) 참고

### 7. NAT / PAT

- ISP 라우터 및 외부 서버를 활용한 외부 네트워크 구성
- Default Route 설정 및 OSPF 기반 경로 전파
- NAT Overload를 통한 본사/지사의 외부 IP 주소 공유
- 외부 통신 테스트 및 NAT 변환 상태 검증

상세 실습 내용: [`docs/nat-pat.md`](docs/nat-pat.md)


## 주요 실습 결과

- VLAN 기반 부서별 네트워크 분리 및 부서 간 통신 구현
- DHCP 기반 단말 IP 주소 자동 할당 구현
- Static Routing 기반 본사-지사 간 양방향 통신 구현
- OSPF를 이용한 본사-지사 간 동적 라우팅 구성
- Extended ACL을 활용한 부서별 네트워크 접근 제어
- Default Route 설정 및 OSPF를 통한 외부망 경로 전파
- NAT/PAT 기반 본사·지사 내부 단말의 외부 네트워크 통신 구현
- 네트워크 설정 오류 및 경로 누락에 대한 장애 재현·분석·복구