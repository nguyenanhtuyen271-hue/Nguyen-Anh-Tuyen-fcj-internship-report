---
title: "Week 2 Worklog"
date: 2026-09-28
publishDate: 2026-11-26
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

**Topic:** VPC networking and VPN connectivity  
**Period:** 28/09/2026 to 04/10/2026

### Work undertaken


### Daily Worklog

| Day | Date | Work entry | Citations |
| --- | --- | --- | --- |
| Monday | 28/09/2026 | Study VPCs, CIDR and public/private subnets; sketch the network and distinguish Security Groups from Network ACLs. | [vpc: AWS User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html); [Amazon VPC và AWS Site-to-Site VPN](https://000003.awsfcaj.com/vi/) |
| Tuesday | 29/09/2026 | Create a VPC, subnets, Internet Gateway and route tables; check subnet associations and Internet routes. | [vpc: AWS User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html); [Amazon VPC và AWS Site-to-Site VPN](https://000003.awsfcaj.com/vi/) |
| Wednesday | 30/09/2026 | Use EC2 to test networking; configure Security Groups and a NAT Gateway, recording public/private connectivity. | [vpc: AWS User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html); [Amazon VPC và AWS Site-to-Site VPN](https://000003.awsfcaj.com/vi/) |
| Thursday | 01/10/2026 | Prepare a simulated local network and configure AWS Site-to-Site VPN components following the lab. | [vpn: AWS User Guide](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html); [Amazon VPC và AWS Site-to-Site VPN](https://000003.awsfcaj.com/vi/) |
| Friday | 02/10/2026 | Check VPN tunnels and connectivity; record issues and remove unused VPN, NAT Gateway and lab resources. | [vpn: AWS User Guide](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html); [Amazon VPC và AWS Site-to-Site VPN](https://000003.awsfcaj.com/vi/) |
| Saturday | 03/10/2026 | Review the week’s work, write the Worklog and add references. | [vpc: AWS User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) [vpn: AWS User Guide](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html); [Amazon VPC và AWS Site-to-Site VPN](https://000003.awsfcaj.com/vi/) |

### Results achieved

I spent this week working through the VPC networking lab. Starting from a public/private subnet diagram, I created the network components and checked which route table each subnet used and whether traffic passed through the Internet Gateway or NAT Gateway. Testing with EC2 helped me follow the traffic path.

For Site-to-Site VPN, I prepared a simulated local network and configured the connection using the lab instructions. I recorded tunnel status, connectivity checks and issues encountered. The week's notes include the VPC diagram and cleanup steps for VPN connections, the NAT Gateway and other unused resources.

### References

#### FCAJ labs

- [Amazon VPC và AWS Site-to-Site VPN](https://000003.awsfcaj.com/vi/)

#### AWS documentation

- [Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [AWS Site-to-Site VPN User Guide](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html)
