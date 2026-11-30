---
title: "Worklog Tuần 2"
date: 2026-09-28
publishDate: 2026-11-26
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

**Chủ đề:** Mạng VPC và kết nối VPN  
**Thời gian:** 28/09/2026 đến 04/10/2026

### Công việc đã làm

Tuần này mình thực hành VPC và kết nối Site-to-Site VPN.

### Daily Worklog

| Thứ | Ngày | Nội dung công việc | Trích dẫn |
| --- | --- | --- | --- |
| Thứ Hai | 28/09/2026 | Tìm hiểu VPC, CIDR, subnet public/private; phác thảo sơ đồ mạng. Phân biệt vai trò Security Group và Network ACL. | [vpc: AWS User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html); [Amazon VPC và AWS Site-to-Site VPN](https://000003.awsfcaj.com/vi/) |
| Thứ Ba | 29/09/2026 | Tạo VPC, subnet, Internet Gateway và route table theo bài lab. Kiểm tra liên kết subnet và tuyến truy cập Internet. | [vpc: AWS User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html); [Amazon VPC và AWS Site-to-Site VPN](https://000003.awsfcaj.com/vi/) |
| Thứ Tư | 30/09/2026 | Dùng EC2 để kiểm tra mạng; cấu hình Security Group và NAT Gateway theo hướng dẫn. Ghi nhận kết nối từ subnet public/private. | [vpc: AWS User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html); [Amazon VPC và AWS Site-to-Site VPN](https://000003.awsfcaj.com/vi/) |
| Thứ Năm | 01/10/2026 | Chuẩn bị mạng nội bộ giả lập; tìm hiểu và cấu hình các thành phần AWS Site-to-Site VPN theo bài thực hành. | [vpn: AWS User Guide](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html); [Amazon VPC và AWS Site-to-Site VPN](https://000003.awsfcaj.com/vi/) |
| Thứ Sáu | 02/10/2026 | Kiểm tra trạng thái tunnel và kết nối qua VPN; ghi lại vấn đề gặp phải. Dọn VPN Connection, NAT Gateway và tài nguyên lab không còn dùng. | [vpn: AWS User Guide](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html); [Amazon VPC và AWS Site-to-Site VPN](https://000003.awsfcaj.com/vi/) |
| Thứ Bảy | 03/10/2026 | Tổng hợp công việc trong tuần, ghi Worklog và bổ sung tài liệu tham khảo. | [vpc: AWS User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) [vpn: AWS User Guide](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html); [Amazon VPC và AWS Site-to-Site VPN](https://000003.awsfcaj.com/vi/) |

### Kết quả đạt được

Mình dành tuần này để thực hành mạng VPC. Từ sơ đồ public/private subnet, mình tạo các thành phần mạng rồi kiểm tra subnet đang dùng route table nào, lưu lượng đi qua Internet Gateway hay NAT Gateway. Việc dùng EC2 để thử kết nối giúp mình theo được đường đi của lưu lượng trong bài lab.

Sang phần VPN, mình chuẩn bị mạng nội bộ giả lập và cấu hình Site-to-Site VPN theo hướng dẫn. Mình ghi lại trạng thái tunnel, kết nối kiểm tra được và các vấn đề gặp phải. Cuối tuần, ghi chép đã có cả sơ đồ VPC lẫn các bước kiểm tra kết nối; phần dọn VPN Connection, NAT Gateway và tài nguyên không dùng nữa cũng được lưu lại để theo dõi chi phí.

### References

#### Bài thực hành FCAJ

- [Amazon VPC và AWS Site-to-Site VPN](https://000003.awsfcaj.com/vi/)

#### Tài liệu AWS

- [Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [AWS Site-to-Site VPN User Guide](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html)
