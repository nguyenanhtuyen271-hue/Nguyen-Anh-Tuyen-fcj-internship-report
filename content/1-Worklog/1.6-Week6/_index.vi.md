---
title: "Worklog Tuần 6"
date: 2026-10-26
publishDate: 2026-11-26
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

**Chủ đề:** API Gateway, Lambda, SQS và DynamoDB  
**Thời gian:** 26/10/2026 đến 01/11/2026

### Công việc đã làm

Mình đi theo luồng API và xử lý nền của FLASHRUSH để chuẩn bị phần giao diện.

### Daily Worklog

| Thứ | Ngày | Nội dung công việc | Trích dẫn |
| --- | --- | --- | --- |
| Thứ Hai | 26/10/2026 | Đọc thiết kế FLASHRUSH; xác định thành phần giao diện, API, hàng đợi và dữ liệu. Ghi lại vai trò từng dịch vụ AWS. | [apigateway: AWS User Guide](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) [Workshop FLASHRUSH của nhóm](../../5-workshop/); [Serverless: Front-end gọi API Gateway](https://000079.awsfcaj.com/vi/); [Serverless: Tương tác Lambda với S3 và DynamoDB](https://000078.awsfcaj.com/vi/); [Serverless: Xử lý đơn hàng với SQS-SNS](https://000083.awsfcaj.com/vi/) |
| Thứ Ba | 27/10/2026 | Tìm hiểu API tra cứu sản phẩm, tiếp nhận và tra cứu đơn. Xác định dữ liệu đầu vào, đầu ra cần cho giao diện. | [apigateway: AWS User Guide](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html); [Serverless: Front-end gọi API Gateway](https://000079.awsfcaj.com/vi/) |
| Thứ Tư | 28/10/2026 | Phân tích dữ liệu sản phẩm, đơn hàng trên DynamoDB và các trạng thái PENDING, CONFIRMED, OUT_OF_STOCK. | [amazondynamodb: AWS User Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html); [Serverless: Tương tác Lambda với S3 và DynamoDB](https://000078.awsfcaj.com/vi/) |
| Thứ Năm | 29/10/2026 | Tìm hiểu luồng API Gateway, Lambda, SQS và Lambda xử lý nền. Phân biệt việc tiếp nhận yêu cầu với kết quả xử lý đơn. | [lambda: AWS User Guide](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html); [Serverless: Xử lý đơn hàng với SQS-SNS](https://000083.awsfcaj.com/vi/) |
| Thứ Sáu | 30/10/2026 | Đọc cách xử lý yêu cầu gửi lại và điều kiện cập nhật tồn kho trong thiết kế nhóm. Ghi nhận ý nghĩa đối với giao diện. | [lambda: AWS User Guide](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html) [amazondynamodb: AWS User Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html); [Serverless: Tương tác Lambda với S3 và DynamoDB](https://000078.awsfcaj.com/vi/); [Serverless: Xử lý đơn hàng với SQS-SNS](https://000083.awsfcaj.com/vi/) |
| Thứ Bảy | 31/10/2026 | Tổng hợp công việc trong tuần, ghi Worklog và bổ sung tài liệu tham khảo. | [apigateway: AWS User Guide](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) [lambda: AWS User Guide](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html) [amazondynamodb: AWS User Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html); [Serverless: Front-end gọi API Gateway](https://000079.awsfcaj.com/vi/); [Serverless: Tương tác Lambda với S3 và DynamoDB](https://000078.awsfcaj.com/vi/); [Serverless: Xử lý đơn hàng với SQS-SNS](https://000083.awsfcaj.com/vi/) |

### Kết quả đạt được

Mình tiếp tục đọc thiết kế FLASHRUSH, lần này đi theo từng API mà giao diện sẽ dùng: lấy sản phẩm, gửi yêu cầu mua và tra cứu đơn. Với mỗi API, mình ghi lại dữ liệu cần gửi và dữ liệu nhận về để đối chiếu với màn hình tương ứng.

Luồng API Gateway, Lambda, SQS rồi đến Lambda xử lý nền giúp mình hiểu vì sao có khoảng chờ giữa lúc gửi yêu cầu và lúc biết kết quả đơn. Mình cũng đối chiếu các trạng thái PENDING, CONFIRMED, OUT_OF_STOCK với dữ liệu trên DynamoDB.

Phần xử lý yêu cầu gửi lại và cập nhật tồn kho có điều kiện vẫn là nội dung mình đọc từ thiết kế nhóm. Sau tuần này, mình đã nối được các phần API, hàng đợi và dữ liệu thành một luồng để theo dõi, đồng thời xác định rõ hơn những thông tin giao diện cần hiển thị khi đơn còn đang xử lý.

### References

#### Bài thực hành FCAJ

- [Serverless: Front-end gọi API Gateway](https://000079.awsfcaj.com/vi/)
- [Serverless: Tương tác Lambda với S3 và DynamoDB](https://000078.awsfcaj.com/vi/)
- [Serverless: Xử lý đơn hàng với SQS-SNS](https://000083.awsfcaj.com/vi/)

#### Tài liệu AWS

- [Amazon API Gateway Developer Guide](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html)
- [AWS Lambda: Using Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
- [DynamoDB: Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html)

#### Tài liệu dự án và giao diện

- [Workshop FLASHRUSH của nhóm](../../5-workshop/)
