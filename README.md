# Enterprise Network Infrastructure Lab

> Cisco Packet Tracer를 활용하여 가상의 기업 네트워크를 설계하고 구축하는 개인 프로젝트

> 목표: 요구사항을 기반으로 IP 주소를 설계하고, 네트워크를 단계적으로 구축한 뒤 장애 상황을 직접 진단하고 해결

## Project Scenario

가상 기업의 본사 및 지사 네트워크 구축

[네트워크]

- Development
- Sales
- Administration
- Server

각 네트워크의 예상 단말 수를 기반으로 `192.168.10.0/24` 주소 공간에 VLSM을 적용하여 서브넷 설계

(자세한 주소 설계는 [`docs/ip-addressing.md`](docs/ip-addressing.md)참고합니다)

## Implementation

- VLAN and Trunking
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
