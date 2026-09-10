<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=venom&color=B2DAF7&height=300&section=header&text=BeakJi&fontSize=90&fontColor=303030" />
</div>

# Enterprise Network Infrastructure Lab

> Cisco Packet Tracer를 활용하여 가상의 기업 네트워크를 설계하고 구축하는 개인 프로젝트입니다.

> 요구사항을 기반으로 IP 주소를 설계하고, 네트워크를 단계적으로 구축한 뒤 장애 상황을 직접 진단하고 해결하는 것을 목표로 합니다.

## Project Scenario

가상 기업의 본사 및 지사 네트워크를 구축합니다.

본사에는 다음 네트워크가 존재합니다.

- Development
- Sales
- Administration
- Server

각 네트워크의 예상 단말 수를 기반으로 `192.168.10.0/24` 주소 공간에 VLSM을 적용하여 서브넷을 설계했습니다.

자세한 주소 설계는 [`docs/ip-addressing.md`](docs/ip-addressing.md)를 참고합니다.

## Planned Implementation

프로젝트를 단계적으로 확장하여 다음 내용을 구현할 예정입니다.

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