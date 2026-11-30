---
title: "Worklog Tuần 11"
date: 2026-11-30
publishDate: 2026-11-26
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

**Chủ đề:** CloudFormation, Cognito và CloudWatch/SNS  
**Thời gian:** 30/11/2026 đến 06/12/2026

### Công việc đã làm

Mình đã xem lại phần triển khai, đăng nhập và cảnh báo của FLASHRUSH.

### Daily Worklog

| Thứ | Ngày | Nội dung công việc | Trích dẫn |
| --- | --- | --- | --- |
| Thứ Hai | 30/11/2026 | Hệ thống lại CloudFormation từ tài liệu nhóm đã đọc; đối chiếu template, trạng thái stack và các thành phần triển khai. | [AWSCloudFormation: AWS User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html); [AWS CloudFormation](https://000037.awsfcaj.com/vi/) |
| Thứ Ba | 01/12/2026 | Hệ thống lại luồng phân phối giao diện S3/CloudFront và cấu hình API. Tổng hợp sơ đồ triển khai từ tư liệu dự án. | [AWSCloudFormation: AWS User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) [Workshop FLASHRUSH của nhóm](../../5-workshop/); [AWS CloudFormation](https://000037.awsfcaj.com/vi/) |
| Thứ Tư | 02/12/2026 | Hệ thống lại Cognito từ tài liệu nhóm; đối chiếu đăng nhập, phiên hết hạn và quyền sở hữu dữ liệu với trạng thái giao diện. | [cognito: AWS User Guide](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html); [Serverless: Xác thực với Amazon Cognito](https://000081.awsfcaj.com/vi/) |
| Thứ Năm | 03/12/2026 | Tổng hợp CloudWatch alarm và SNS; phân biệt chỉ số, log và thông báo cảnh báo trong kiến trúc dự án. | [AmazonCloudWatch: AWS User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html); [Thực hành Amazon CloudWatch](https://000008.awsfcaj.com/vi/) |
| Thứ Sáu | 04/12/2026 | Phối hợp kiểm tra chức năng trong phạm vi được giao. Ghi rõ môi trường, kết quả quan sát và nội dung còn hạn chế. | [Workshop FLASHRUSH của nhóm](../../5-workshop/) |
| Thứ Bảy | 05/12/2026 | Tổng hợp tuần: sơ đồ triển khai, luồng đăng nhập và bảng kiểm tra có môi trường, kết quả, nội dung chưa đạt; bổ sung minh chứng AWS. | [AWSCloudFormation: AWS User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) [cognito: AWS User Guide](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html) [AmazonCloudWatch: AWS User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html) [Workshop FLASHRUSH của nhóm](../../5-workshop/); [AWS CloudFormation](https://000037.awsfcaj.com/vi/); [Serverless: Xác thực với Amazon Cognito](https://000081.awsfcaj.com/vi/); [Thực hành Amazon CloudWatch](https://000008.awsfcaj.com/vi/) |

### Kết quả đạt được

Tuần này mình đã xem lại cách nhóm triển khai FLASHRUSH bằng CloudFormation, đối chiếu template và trạng thái stack với sơ đồ hệ thống. Khi đọc lại luồng S3/CloudFront và cấu hình API, mình theo được cách giao diện được phân phối và kết nối với các chức năng phía sau.

Mình cũng rà lại phần Cognito, từ đăng nhập đến phiên hết hạn và quyền truy cập dữ liệu trên giao diện. Với CloudWatch/SNS, mình phân biệt được chỉ số theo dõi, bản ghi log và thông báo cảnh báo. Các bước kiểm tra cùng nhóm được ghi lại theo môi trường, kết quả quan sát và những chỗ còn hạn chế. Cuối tuần, mình tổng hợp sơ đồ triển khai, luồng đăng nhập và ghi chép kiểm tra để đưa vào Worklog.

### References

#### Bài thực hành FCAJ

- [AWS CloudFormation](https://000037.awsfcaj.com/vi/)
- [Serverless: Xác thực với Amazon Cognito](https://000081.awsfcaj.com/vi/)
- [Thực hành Amazon CloudWatch](https://000008.awsfcaj.com/vi/)

#### Tài liệu AWS

- [AWS CloudFormation User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)
- [Amazon Cognito Developer Guide](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html)
- [CloudWatch: Alarm notifications through Amazon SNS](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)

#### Tài liệu dự án và giao diện

- [Workshop FLASHRUSH của nhóm](../../5-workshop/)
