---
title: "Worklog Tuần 9"
date: 2026-11-16
publishDate: 2026-11-26
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

**Chủ đề:** Làm dự án FLASHRUSH với giao diện Admin/Monitoring  
**Thời gian:** 16/11/2026 đến 22/11/2026

### Công việc đã làm

Mình tiếp tục làm Admin/Monitoring với dữ liệu mô phỏng.

### Daily Worklog

| Thứ | Ngày | Nội dung công việc | Trích dẫn |
| --- | --- | --- | --- |
| Thứ Hai | 16/11/2026 | Tiếp tục làm dự án FLASHRUSH; xác định bố cục Monitoring, số thông điệp SQS, hàng đợi lỗi và các chỉ số Lambda cần hiển thị. | [AWSSimpleQueueService: AWS User Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html) [lambda: AWS User Guide](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html); [Serverless: Giám sát Lambda với CloudWatch và X-Ray](https://000085.awsfcaj.com/vi/) |
| Thứ Ba | 17/11/2026 | Chuẩn bị nhóm chỉ số, tiêu đề và cách hiển thị cảnh báo cho giao diện dự án. Đối chiếu đơn vị đo để tránh nhầm số thông điệp với số đơn. | [AWSSimpleQueueService: AWS User Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html) [lambda: AWS User Guide](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html); [Serverless: Giám sát Lambda với CloudWatch và X-Ray](https://000085.awsfcaj.com/vi/) |
| Thứ Tư | 18/11/2026 | Tham gia xây dựng giao diện Admin/Monitoring bằng dữ liệu mô phỏng. Đọc kết quả kiểm tra của nhóm và ghi rõ phần việc đã thực hiện. | [Workshop FLASHRUSH của nhóm](../../5-workshop/) [Thinking in React](https://react.dev/learn/thinking-in-react) |
| Thứ Năm | 19/11/2026 | Tạo các tình huống dữ liệu bình thường, cảnh báo, danh sách trống và lỗi để kiểm tra giao diện dự án. Điều chỉnh cách hiển thị cho từng tình huống. | [Thinking in React](https://react.dev/learn/thinking-in-react) |
| Thứ Sáu | 20/11/2026 | Rà soát luồng lấy dữ liệu và tính thống nhất giữa các màn hình. Điều chỉnh phần giao diện theo nội dung đã trao đổi với nhóm. | [Workshop FLASHRUSH của nhóm](../../5-workshop/) [Thinking in React](https://react.dev/learn/thinking-in-react) |
| Thứ Bảy | 21/11/2026 | Tổng hợp công việc trong tuần, ghi Worklog và bổ sung tài liệu tham khảo. | [AWSSimpleQueueService: AWS User Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html) [lambda: AWS User Guide](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html) [Workshop FLASHRUSH của nhóm](../../5-workshop/) [Thinking in React](https://react.dev/learn/thinking-in-react); [Serverless: Giám sát Lambda với CloudWatch và X-Ray](https://000085.awsfcaj.com/vi/) |

### Kết quả đạt được

Tuần 9 mình tiếp tục làm Admin/Monitoring, tập trung vào cách trình bày số thông điệp SQS, hàng đợi lỗi và các chỉ số Lambda. Mình rà lại tiêu đề, nhóm chỉ số và đơn vị đo để người xem hiểu số đang hiển thị là thông tin gì.

Mình tham gia xây dựng giao diện với dữ liệu mô phỏng, rồi chuẩn bị các tình huống bình thường, cảnh báo, danh sách trống và lỗi để kiểm tra cách hiển thị. Qua từng tình huống, mình điều chỉnh giao diện và rà lại sự thống nhất giữa các màn hình theo trao đổi với nhóm.

Phần việc tuần này vẫn dùng dữ liệu mô phỏng, nên mình ghi rõ nguồn dữ liệu khi tổng hợp kết quả. Những kết quả kiểm tra đọc từ dự án nhóm được ghi riêng với phần giao diện mình tham gia thực hiện.

### References

#### Bài thực hành FCAJ

- [Serverless: Giám sát Lambda với CloudWatch và X-Ray](https://000085.awsfcaj.com/vi/)

#### Tài liệu AWS

- [Amazon SQS: CloudWatch metrics](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html)
- [AWS Lambda: Metric types](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html)

#### Tài liệu dự án và giao diện

- [Workshop FLASHRUSH của nhóm](../../5-workshop/)
- [Thinking in React](https://react.dev/learn/thinking-in-react)
