---
title: "Worklog Tuần 10"
date: 2026-11-23
publishDate: 2026-11-26
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**Chủ đề:** Tiếp tục dự án và đối chiếu giao diện với API/CloudWatch  
**Thời gian:** 23/11/2026 đến 29/11/2026

### Công việc đã làm

Mình tiếp tục rà giao diện và đối chiếu dữ liệu với API, CloudWatch.

### Daily Worklog

| Thứ | Ngày | Nội dung công việc | Trích dẫn |
| --- | --- | --- | --- |
| Thứ Hai | 23/11/2026 | Tiếp tục làm dự án FLASHRUSH; rà soát luồng quản trị sản phẩm, đơn hàng và giám sát, xác định dữ liệu cần đối chiếu với API. | [Workshop FLASHRUSH của nhóm](../../5-workshop/) |
| Thứ Ba | 24/11/2026 | Kiểm tra trạng thái đang tải, danh sách trống và lỗi kết nối trong phần giao diện dự án. Ghi nhận nội dung cần điều chỉnh. | [Workshop FLASHRUSH của nhóm](../../5-workshop/) |
| Thứ Tư | 25/11/2026 | Đối chiếu dữ liệu Monitoring với nguồn CloudWatch trong phiên bản dự án nhóm; phân biệt dữ liệu thật và dữ liệu thử khi kiểm tra. | [AmazonCloudWatch: AWS User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) |
| Thứ Năm | 26/11/2026 | Kiểm tra khoảng thời gian, đơn vị đo và lần cập nhật chỉ số Lambda/SQS. Xem cách hiển thị khi dự án không có dữ liệu. | [AWSSimpleQueueService: AWS User Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html) [lambda: AWS User Guide](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html) |
| Thứ Sáu | 27/11/2026 | Phối hợp kiểm tra luồng chức năng, lưu kết quả và hình minh họa phù hợp. Ghi rõ nguồn dữ liệu từ dự án nhóm. | [AmazonCloudWatch: AWS User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) [Workshop FLASHRUSH của nhóm](../../5-workshop/) |
| Thứ Bảy | 28/11/2026 | Tổng hợp công việc trong tuần, ghi Worklog và bổ sung tài liệu tham khảo. | [AmazonCloudWatch: AWS User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) [AWSSimpleQueueService: AWS User Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html) [lambda: AWS User Guide](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html) [Workshop FLASHRUSH của nhóm](../../5-workshop/) |

### Kết quả đạt được

Tuần này mình đã tiếp tục phần quản trị sản phẩm, đơn hàng và Monitoring của FLASHRUSH. Mình rà các trạng thái đang tải, danh sách trống và lỗi kết nối, sau đó đối chiếu dữ liệu hiển thị với API để sửa những chỗ chưa thống nhất.

Mình kiểm tra dữ liệu Monitoring với CloudWatch, chú ý nguồn dữ liệu, đơn vị đo, khoảng thời gian và lần cập nhật của các chỉ số Lambda/SQS. Các tình huống có dữ liệu thật, dữ liệu thử và trường hợp không có dữ liệu được ghi riêng để tránh nhầm khi xem giao diện.

Mình phối hợp kiểm tra các luồng chức năng, lưu lại kết quả và hình minh họa phù hợp từ dự án nhóm. Cuối tuần, mình hoàn tất bảng đối chiếu API/CloudWatch và cập nhật Worklog với các điểm đã sửa trong giao diện.

### References

#### Bài thực hành FCAJ

- [AWS CloudFormation](https://000037.awsfcaj.com/vi/)
- [Serverless: Xác thực với Amazon Cognito](https://000081.awsfcaj.com/vi/)

#### Tài liệu AWS

- [Amazon CloudWatch User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [Amazon SQS: CloudWatch metrics](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html)
- [AWS Lambda: Metric types](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html)

#### Tài liệu dự án và giao diện

- [Workshop FLASHRUSH của nhóm](../../5-workshop/)
