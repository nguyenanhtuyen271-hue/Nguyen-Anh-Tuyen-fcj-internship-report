---
title: "Worklog Tuần 5"
date: 2026-10-19
publishDate: 2026-11-26
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

**Chủ đề:** Bài toán FLASHRUSH và yêu cầu nghiệp vụ  
**Thời gian:** 19/10/2026 đến 25/10/2026

### Công việc đã làm

Mình đọc yêu cầu FLASHRUSH và tìm hiểu cách xử lý đơn khi tồn kho có hạn.

### Daily Worklog

| Thứ | Ngày | Nội dung công việc | Trích dẫn |
| --- | --- | --- | --- |
| Thứ Hai | 19/10/2026 | Tìm hiểu bài toán FLASHRUSH trên AWS: nhiều yêu cầu mua trong thời gian ngắn và tồn kho có giới hạn. | [Workshop FLASHRUSH của nhóm](../../5-workshop/) |
| Thứ Ba | 20/10/2026 | Phân tích nguy cơ bán vượt tồn kho khi nhiều người mua cùng lúc. Ghi nhận yêu cầu nhất quán của dữ liệu đơn hàng. | [amazondynamodb: AWS User Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html) |
| Thứ Tư | 21/10/2026 | Phác thảo luồng xem sản phẩm, gửi yêu cầu mua và tra cứu trạng thái. Xác định thông báo cần có trên giao diện. | [apigateway: AWS User Guide](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) [Workshop FLASHRUSH của nhóm](../../5-workshop/) |
| Thứ Năm | 22/10/2026 | Tìm hiểu vai trò API Gateway, Lambda, SQS và DynamoDB trong phương án xử lý đơn bất đồng bộ của nhóm. | [apigateway: AWS User Guide](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) [amazondynamodb: AWS User Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html); [Serverless: Tương tác Lambda với S3 và DynamoDB](https://000078.awsfcaj.com/vi/) |
| Thứ Sáu | 23/10/2026 | Tổng hợp phạm vi chức năng ban đầu và các trạng thái đơn. Trao đổi cách thể hiện yêu cầu đã nhận và đơn đã xác nhận. | [apigateway: AWS User Guide](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) [Workshop FLASHRUSH của nhóm](../../5-workshop/) |
| Thứ Bảy | 24/10/2026 | Tổng hợp công việc trong tuần, ghi Worklog và bổ sung tài liệu tham khảo. | [amazondynamodb: AWS User Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html) [Workshop FLASHRUSH của nhóm](../../5-workshop/); [Serverless: Tương tác Lambda với S3 và DynamoDB](https://000078.awsfcaj.com/vi/) |

### Kết quả đạt được

Sang tuần 5, mình bắt đầu đọc bài toán FLASHRUSH. Điều mình tập trung tìm hiểu là chuyện nhiều người cùng mua trong khi số lượng sản phẩm có hạn. Nếu chỉ nhìn vào thao tác bấm mua trên giao diện thì chưa thấy hết phần kiểm tra tồn kho và cập nhật đơn phía sau.

Mình phác thảo luồng xem sản phẩm, gửi yêu cầu mua và tra cứu đơn. Khi đối chiếu các trạng thái, mình hiểu rõ hơn rằng giao diện cần cho người dùng biết yêu cầu đang chờ xử lý hay đơn đã được xác nhận; trường hợp hết hàng cũng phải có cách thể hiện riêng.

Qua thiết kế của nhóm, mình bước đầu nắm được API Gateway, Lambda, SQS và DynamoDB tham gia vào luồng này như thế nào. Kết quả tuần chủ yếu là phần phân tích yêu cầu, phạm vi chức năng và cách diễn đạt trạng thái đơn, để chuẩn bị cho công việc giao diện sau đó.

### References

#### Bài thực hành FCAJ

- [Serverless: Tương tác Lambda với S3 và DynamoDB](https://000078.awsfcaj.com/vi/)

#### Tài liệu AWS

- [Amazon API Gateway Developer Guide](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html)
- [DynamoDB: Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html)

#### Tài liệu dự án và giao diện

- [Workshop FLASHRUSH của nhóm](../../5-workshop/)
