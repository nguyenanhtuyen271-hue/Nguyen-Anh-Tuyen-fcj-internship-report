---
title: "Worklog Tuần 7"
date: 2026-11-02
publishDate: 2026-11-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

**Chủ đề:** CloudWatch và thiết kế Admin/Monitoring  
**Thời gian:** 02/11/2026 đến 08/11/2026

### Công việc đã làm

Mình chuẩn bị bố cục Admin/Monitoring và tìm hiểu các chỉ số cần hiển thị.

### Daily Worklog

| Thứ | Ngày | Nội dung công việc | Trích dẫn |
| --- | --- | --- | --- |
| Thứ Hai | 02/11/2026 | Tìm hiểu cách tổ chức giao diện React/TypeScript cho quản trị. Xác định nhóm chức năng tổng quan, sản phẩm và đơn hàng. | [Thinking in React](https://react.dev/learn/thinking-in-react) |
| Thứ Ba | 03/11/2026 | Phác thảo điều hướng Admin và danh sách dữ liệu cần hiển thị. Liên hệ dữ liệu giao diện với API dự án nhóm. | [Workshop FLASHRUSH của nhóm](../../5-workshop/) [Thinking in React](https://react.dev/learn/thinking-in-react) |
| Thứ Tư | 04/11/2026 | Xác định ý nghĩa tổng đơn, số đơn theo trạng thái và tồn kho. Phân biệt số yêu cầu được nhận với số đơn thành công. | [Workshop FLASHRUSH của nhóm](../../5-workshop/) |
| Thứ Năm | 05/11/2026 | Tìm hiểu CloudWatch và các chỉ số Lambda, SQS phục vụ Monitoring. Ghi nhận đơn vị đo, khoảng thời gian và ý nghĩa chỉ số. | [AmazonCloudWatch: AWS User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) [AWSSimpleQueueService: AWS User Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html) [lambda: AWS User Guide](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html); [Thực hành Amazon CloudWatch](https://000008.awsfcaj.com/vi/); [Serverless: Giám sát Lambda với CloudWatch và X-Ray](https://000085.awsfcaj.com/vi/) |
| Thứ Sáu | 06/11/2026 | Phân biệt dữ liệu mô phỏng và dữ liệu AWS. Xác định cách hiển thị khi đang tải, thiếu dữ liệu hoặc không lấy được chỉ số. | [AmazonCloudWatch: AWS User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) [Thinking in React](https://react.dev/learn/thinking-in-react); [Thực hành Amazon CloudWatch](https://000008.awsfcaj.com/vi/) |
| Thứ Bảy | 07/11/2026 | Tổng hợp công việc trong tuần, ghi Worklog và bổ sung tài liệu tham khảo. | [AmazonCloudWatch: AWS User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) [AWSSimpleQueueService: AWS User Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html) [lambda: AWS User Guide](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html) [Thinking in React](https://react.dev/learn/thinking-in-react); [Thực hành Amazon CloudWatch](https://000008.awsfcaj.com/vi/); [Serverless: Giám sát Lambda với CloudWatch và X-Ray](https://000085.awsfcaj.com/vi/) |

### Kết quả đạt được

Tuần này mình chuyển sang chuẩn bị giao diện Admin/Monitoring bằng React và TypeScript. Mình chia phần quản trị thành tổng quan, sản phẩm và đơn hàng, rồi phác thảo điều hướng và danh sách dữ liệu cần lấy từ API cho từng màn hình.

Ở trang Monitoring, mình tìm hiểu các chỉ số Lambda và SQS qua CloudWatch. Mình chú ý đến đơn vị và khoảng thời gian của chỉ số, vì số thông điệp trong hàng đợi và số đơn hàng là hai thông tin khác nhau. Với chỉ số chưa lấy được, giao diện cũng cần phân biệt tình huống đang tải, thiếu dữ liệu và lỗi.

Phần chuẩn bị của tuần đã có bố cục màn hình và ghi chép về ý nghĩa các chỉ số. Mình cũng xác định cách phân biệt dữ liệu mô phỏng với dữ liệu AWS trước khi bắt đầu đưa chúng lên giao diện.

### References

#### Bài thực hành FCAJ

- [Thực hành Amazon CloudWatch](https://000008.awsfcaj.com/vi/)
- [Serverless: Giám sát Lambda với CloudWatch và X-Ray](https://000085.awsfcaj.com/vi/)

#### Tài liệu AWS

- [Amazon CloudWatch User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [Amazon SQS: CloudWatch metrics](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html)
- [AWS Lambda: Metric types](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html)

#### Tài liệu dự án và giao diện

- [Workshop FLASHRUSH của nhóm](../../5-workshop/)
- [Thinking in React](https://react.dev/learn/thinking-in-react)
