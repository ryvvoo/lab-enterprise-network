# Enterprise Network Infrastructure Lab

## 프로젝트 개요
Cisco Packet Tracer 기반 기업 네트워크 설계 및 구축 프로젝트

## 프로젝트 목표
- 부서별 VLAN 분리 및 네트워크 구축
- IP 주소 할당 및 서브넷 설계
- OSPF 기반 동적 라우팅 구현
- ACL 기반 접근 제어
- 네트워크 장애 분석 및 트러블슈팅


[네트워크 구분]

- Development
- Sales
- Administration
- Server

[IP 주소 설계]

- 192.168.10.0/24 주소 공간 사용

- 네트워크별 예상 단말 수를 고려한 VLSM 기반 서브넷 설계

상세 IP 주소 할당 내역: docs/ip-addressing.md

자세한 구축 과정: docs/vlan-routing.md

장애 분석 및 해결 과정: docs/troubleshooting.md

###DHCP Configuration & Troubleshooting

- VLAN별 DHCP Pool 구성 및 IP 자동 할당

- DHCP Pool 누락 및 Default Gateway 설정 오류에 대한 장애 분석·복구

상세 실습 내용:

- [docs/dhcp.md](docs/dhcp.md)

- [docs/dhcp-troubleshooting.md](docs/dhcp-troubleshooting.md)

### Static Routing

- 본사 및 지사 네트워크 간 정적 라우팅 구성

- Route Summarization을 통한 정적 경로 수 감소

- 응답 경로 누락 및 Next Hop 오류에 대한 장애 분석과 복구

상세 실습 내용: [docs/static-routing.md](docs/static-routing.md)


## 사용기술

- VLAN/Trunk
- Inter-VLAN Routing
- DHCP
- Static Routing
- OSPF
- NAT/PAT
- ACL
- DNS and Server
- Network Troubleshooting

## Repository Structure

```text
lab-enterprise-network/
├── README.md
├── packet-tracer/
├── configs/
├── docs/
└── troubleshooting/
```

![Network Topology](images/hq-br-topology.png)
