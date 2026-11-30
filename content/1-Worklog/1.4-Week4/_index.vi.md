---
title: "Worklog Tuần 4"
date: 2026-10-12
publishDate: 2026-11-26
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

**Chủ đề:** S3, CloudFront và RDS  
**Thời gian:** 12/10/2026 đến 18/10/2026

### Công việc đã làm

Mình thực hành S3, CloudFront và kết nối ứng dụng EC2 với RDS.

### Daily Worklog

| Thứ | Ngày | Nội dung công việc | Trích dẫn |
| --- | --- | --- | --- |
| Thứ Hai | 12/10/2026 | Tạo S3 bucket, tải và sao chép object; thực hành Versioning. Kiểm tra phiên bản của tệp mẫu và quyền truy cập lưu trữ. | [AmazonS3: AWS User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html); [Khởi đầu với Amazon S3](https://000057.awsfcaj.com/vi/) |
| Thứ Ba | 13/10/2026 | Thực hành website tĩnh trên S3, phân phối qua CloudFront. Kiểm tra truy cập qua CloudFront với nguồn S3 chặn truy cập công cộng. | [AmazonS3: AWS User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) [AmazonCloudFront: AWS User Guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html); [Khởi đầu với Amazon S3](https://000057.awsfcaj.com/vi/) |
| Thứ Tư | 14/10/2026 | Chuẩn bị VPC, Security Group và DB Subnet Group; khởi tạo RDS theo bài lab. Ghi lại thông tin kết nối cần thiết. | [AmazonRDS: AWS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html); [Bắt đầu với Amazon RDS](https://000005.awsfcaj.com/vi/) |
| Thứ Năm | 15/10/2026 | Kết nối ứng dụng trên EC2 với RDS; kiểm tra endpoint, cổng và quyền mạng. Thực hiện tạo, đọc dữ liệu qua ứng dụng. | [AmazonRDS: AWS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html); [Bắt đầu với Amazon RDS](https://000005.awsfcaj.com/vi/) |
| Thứ Sáu | 16/10/2026 | Tạo snapshot RDS, phục hồi sang DB instance mới và kiểm tra dữ liệu. Dọn các tài nguyên lab đã hoàn tất sử dụng. | [AmazonRDS: AWS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html); [Bắt đầu với Amazon RDS](https://000005.awsfcaj.com/vi/) |
| Thứ Bảy | 17/10/2026 | Tổng hợp công việc trong tuần, ghi Worklog và bổ sung tài liệu tham khảo. | [AmazonS3: AWS User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) [AmazonCloudFront: AWS User Guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) [AmazonRDS: AWS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html); [Khởi đầu với Amazon S3](https://000057.awsfcaj.com/vi/); [Bắt đầu với Amazon RDS](https://000005.awsfcaj.com/vi/) |

### Kết quả đạt được

Mình bắt đầu với S3, thử tải và sao chép object rồi kiểm tra các phiên bản tệp khi bật Versioning. Sau đó là phần website tĩnh và CloudFront, trong đó mình kiểm tra truy cập qua CloudFront khi nguồn S3 đã chặn truy cập công cộng.

Phần RDS có nhiều cấu hình cần đối chiếu với nhau hơn: VPC, Security Group, DB Subnet Group, endpoint và cổng kết nối từ EC2. Mình thực hành tạo, đọc dữ liệu qua ứng dụng, sau đó tạo snapshot và kiểm tra dữ liệu khi phục hồi sang DB instance mới.

Kết thúc tuần, mình có ghi chép cho cả luồng truy cập nội dung S3/CloudFront và luồng ứng dụng kết nối RDS. Phần sao lưu đã có thêm bước kiểm tra dữ liệu sau phục hồi. Những tài nguyên lab dùng xong được rà soát và dọn lại.

### References

#### Bài thực hành FCAJ

- [Khởi đầu với Amazon S3](https://000057.awsfcaj.com/vi/)
- [Bắt đầu với Amazon RDS](https://000005.awsfcaj.com/vi/)

#### Tài liệu AWS

- [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [CloudFront: Restricting access to an S3 origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [Amazon RDS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)
