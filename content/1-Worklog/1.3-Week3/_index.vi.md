---
title: "Worklog Tuần 3"
date: 2026-10-05
publishDate: 2026-11-26
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

**Chủ đề:** EC2, EBS, AMI và IAM Role  
**Thời gian:** 05/10/2026 đến 11/10/2026

### Công việc đã làm

Mình làm việc với EC2, thử sao lưu và dùng IAM Role để truy cập S3.

### Daily Worklog

| Thứ | Ngày | Nội dung công việc | Trích dẫn |
| --- | --- | --- | --- |
| Thứ Hai | 05/10/2026 | Tìm hiểu EC2, loại máy, AMI, EBS và key pair. Chuẩn bị VPC, Security Group cho máy Linux và Windows trong bài lab. | [AWSEC2: AWS User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html); [Giới thiệu Amazon EC2](https://000004.awsfcaj.com/vi/) |
| Thứ Ba | 06/10/2026 | Khởi tạo EC2 Linux/Windows; thực hành SSH/RDP và thao tác stop/start. Ghi nhận cách truy cập, trạng thái máy chủ. | [AWSEC2: AWS User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html); [Giới thiệu Amazon EC2](https://000004.awsfcaj.com/vi/) |
| Thứ Tư | 07/10/2026 | Tạo EBS snapshot và AMI; khởi chạy EC2 từ AMI để kiểm tra cấu hình đã lưu. Ghi lại các bước sao lưu và khôi phục. | [AWSEC2: AWS User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html); [Giới thiệu Amazon EC2](https://000004.awsfcaj.com/vi/) |
| Thứ Năm | 08/10/2026 | Chuẩn bị EC2 và S3 cho ứng dụng thử nghiệm. Tạo IAM Role với quyền S3 phù hợp; tìm hiểu cơ chế instance profile. | [AWSEC2: AWS User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html); [Cấp quyền cho ứng dụng với IAM Role](https://000048.awsfcaj.com/vi/) |
| Thứ Sáu | 09/10/2026 | Gán role cho EC2, chạy ứng dụng tải tệp lên S3 không nhúng access key. Kiểm tra object; dọn tài nguyên thực hành không còn dùng. | [AWSEC2: AWS User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html); [Cấp quyền cho ứng dụng với IAM Role](https://000048.awsfcaj.com/vi/) |
| Thứ Bảy | 10/10/2026 | Tổng hợp công việc trong tuần, ghi Worklog và bổ sung tài liệu tham khảo. | [AWSEC2: AWS User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html) [AWSEC2: AWS User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html); [Giới thiệu Amazon EC2](https://000004.awsfcaj.com/vi/); [Cấp quyền cho ứng dụng với IAM Role](https://000048.awsfcaj.com/vi/) |

### Kết quả đạt được

Tuần này mình thực hành với cả EC2 Linux và Windows, từ khởi tạo máy đến đăng nhập bằng SSH/RDP và thử stop/start. Mình ghi lại cách truy cập cùng trạng thái instance để có thể xem lại khi làm các bài sau.

Với EBS snapshot và AMI, mình đã thực hành tạo bản sao lưu, khởi chạy EC2 từ AMI và đối chiếu cấu hình được giữ lại. Bài EC2 tải tệp lên S3 giúp mình hiểu thêm cách ứng dụng dùng IAM Role: gán role cho instance rồi kiểm tra object trên S3, không cần nhúng access key vào ứng dụng. Các bước chuẩn bị role, instance profile và kiểm tra tệp tải lên là phần mình lưu khá kỹ trong ghi chép tuần này.

### References

#### Bài thực hành FCAJ

- [Giới thiệu Amazon EC2](https://000004.awsfcaj.com/vi/)
- [Cấp quyền cho ứng dụng với IAM Role](https://000048.awsfcaj.com/vi/)

#### Tài liệu AWS

- [Amazon EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
- [Amazon EC2: IAM roles for applications](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html)
