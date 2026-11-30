---
title: "Worklog Tuần 1"
date: 2026-09-21
publishDate: 2026-11-26
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

**Chủ đề:** IAM, AWS CLI, CloudShell và quản lý chi phí  
**Thời gian:** 21/09/2026 đến 27/09/2026

### Công việc đã làm

Mình bắt đầu với tài khoản AWS, IAM và các công cụ dùng để làm lab.

### Daily Worklog

| Thứ | Ngày | Nội dung công việc | Trích dẫn |
| --- | --- | --- | --- |
| Thứ Hai | 21/09/2026 | Làm quen chương trình FCAJ, tài khoản AWS và mục tiêu thực tập. Kiểm tra Billing, điều kiện sử dụng và chi phí của môi trường học tập. | [First Cloud Journey](https://cloudjourney.awsfcaj.com/) [cost-management: AWS User Guide](https://docs.aws.amazon.com/cost-management/latest/userguide/what-is-aws-cost-management.html); [Tạo tài khoản AWS](https://000001.awsfcaj.com/); [Bắt đầu với AWS Budget](https://000007.awsfcaj.com/vi/) |
| Thứ Ba | 22/09/2026 | Tạo IAM User và Group cho bài lab; gán quyền và kiểm tra bằng phiên đăng nhập riêng. Ghi nhận phạm vi truy cập của người dùng. | [IAM: AWS User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html); [Quản trị quyền truy cập với IAM](https://000002.awsfcaj.com/vi/) |
| Thứ Tư | 23/09/2026 | Tạo IAM Role, cấu hình quyền assume role và thực hành chuyển role. So sánh quyền truy cập trước và sau khi chuyển. | [IAM: AWS User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html); [Quản trị quyền truy cập với IAM](https://000002.awsfcaj.com/vi/) |
| Thứ Năm | 24/09/2026 | Cài AWS CLI v2; thiết lập profile và Region. Kiểm tra phiên bản, cấu hình và ghi lại thông tin môi trường làm việc. | [cli: AWS User Guide](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html); [Làm quen với AWS CLI](https://000011.awsfcaj.com/vi/) |
| Thứ Sáu | 25/09/2026 | Thực hành lệnh AWS CLI trong CloudShell; thao tác tệp và so sánh với CLI trên máy cá nhân. Tổng hợp các bước truy cập dịch vụ. | [cli: AWS User Guide](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html) [cloudshell: AWS User Guide](https://docs.aws.amazon.com/cloudshell/latest/userguide/welcome.html); [Làm quen với AWS CLI](https://000011.awsfcaj.com/vi/) |
| Thứ Bảy | 26/09/2026 | Tổng hợp công việc trong tuần, ghi Worklog và bổ sung tài liệu tham khảo. | [IAM: AWS User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) [cli: AWS User Guide](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html) [cloudshell: AWS User Guide](https://docs.aws.amazon.com/cloudshell/latest/userguide/welcome.html) [cost-management: AWS User Guide](https://docs.aws.amazon.com/cost-management/latest/userguide/what-is-aws-cost-management.html); [Quản trị quyền truy cập với IAM](https://000002.awsfcaj.com/vi/); [Làm quen với AWS CLI](https://000011.awsfcaj.com/vi/); [Bắt đầu với AWS Budget](https://000007.awsfcaj.com/vi/) |

### Kết quả đạt được

Tuần đầu mình bắt đầu từ tài khoản AWS và IAM. Mình tạo User, Group rồi đăng nhập bằng một phiên riêng để kiểm tra các quyền đã gán. Khi thực hành chuyển role, mình đối chiếu quyền truy cập trước và sau khi chuyển, nhờ vậy phân biệt rõ hơn cách dùng User và Role trong bài lab.

Phần còn lại là chuẩn bị công cụ làm việc. Mình cài AWS CLI v2, thiết lập profile, Region và thử các lệnh trên CloudShell để so sánh với máy cá nhân. Sau tuần này, mình đã có ghi chép về cách đăng nhập, cấu hình CLI và kiểm tra môi trường trước khi thao tác. Billing cũng nằm trong những mục mình cần xem lại thường xuyên khi làm lab.

### References

#### Bài thực hành FCAJ

- [Tạo tài khoản AWS](https://000001.awsfcaj.com/)
- [Quản trị quyền truy cập với IAM](https://000002.awsfcaj.com/vi/)
- [Làm quen với AWS CLI](https://000011.awsfcaj.com/vi/)
- [Bắt đầu với AWS Budget](https://000007.awsfcaj.com/vi/)

#### Tài liệu AWS

- [AWS Identity and Access Management User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- [AWS CLI: Configuring profiles and Regions](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html)
- [AWS CloudShell User Guide](https://docs.aws.amazon.com/cloudshell/latest/userguide/welcome.html)
- [AWS Cost Management User Guide](https://docs.aws.amazon.com/cost-management/latest/userguide/what-is-aws-cost-management.html)
