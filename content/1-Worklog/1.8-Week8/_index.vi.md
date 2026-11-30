---
title: "Worklog Tuần 8"
date: 2026-11-09
publishDate: 2026-11-26
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

**Chủ đề:** Bắt đầu dự án FLASHRUSH và chuẩn bị giao diện quản trị  
**Thời gian:** 09/11/2026 đến 15/11/2026

### Công việc đã làm

Mình bắt đầu tham gia phần giao diện quản trị của FLASHRUSH.

### Daily Worklog

| Thứ | Ngày | Nội dung công việc | Trích dẫn |
| --- | --- | --- | --- |
| Thứ Hai | 09/11/2026 | Bắt đầu tham gia dự án FLASHRUSH; đọc yêu cầu quản trị và xác định thông tin sản phẩm, đơn hàng, tồn kho cần trình bày. | [Workshop FLASHRUSH của nhóm](../../5-workshop/) |
| Thứ Ba | 10/11/2026 | Đọc thiết kế dự án và trao đổi với nhóm về bố cục trang tổng quan, sản phẩm và đơn hàng. Xác định thành phần có thể dùng lại. | [Workshop FLASHRUSH của nhóm](../../5-workshop/) [Thinking in React](https://react.dev/learn/thinking-in-react); [Serverless: Front-end gọi API Gateway](https://000079.awsfcaj.com/vi/) |
| Thứ Tư | 11/11/2026 | Bắt đầu chuẩn bị điều hướng giữa tổng quan, sản phẩm, danh sách đơn và chi tiết đơn. Kiểm tra sự nhất quán của tên gọi. | [Thinking in React](https://react.dev/learn/thinking-in-react); [Serverless: Front-end gọi API Gateway](https://000079.awsfcaj.com/vi/) |
| Thứ Năm | 12/11/2026 | Đối chiếu trạng thái đơn trên giao diện với dữ liệu API và luồng xử lý nền. Ghi lại các nhãn trạng thái cần dùng trong dự án. | [apigateway: AWS User Guide](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) [amazondynamodb: AWS User Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html); [Serverless: Xử lý đơn hàng với SQS-SNS](https://000083.awsfcaj.com/vi/) |
| Thứ Sáu | 13/11/2026 | Rà soát cách trình bày bảng, chỉ số và trường hợp danh sách trống. Tổng hợp phần việc giao diện cần thực hiện cùng nhóm. | [Thinking in React](https://react.dev/learn/thinking-in-react); [Serverless: Front-end gọi API Gateway](https://000079.awsfcaj.com/vi/) |
| Thứ Bảy | 14/11/2026 | Tổng hợp công việc trong tuần, ghi Worklog và bổ sung tài liệu tham khảo. | [apigateway: AWS User Guide](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) [amazondynamodb: AWS User Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html) [Workshop FLASHRUSH của nhóm](../../5-workshop/) [Thinking in React](https://react.dev/learn/thinking-in-react); [Serverless: Front-end gọi API Gateway](https://000079.awsfcaj.com/vi/); [Serverless: Xử lý đơn hàng với SQS-SNS](https://000083.awsfcaj.com/vi/) |

### Kết quả đạt được

Mình bắt đầu tham gia FLASHRUSH ở phần giao diện quản trị. Công việc đầu tiên là đọc yêu cầu và trao đổi với nhóm về thông tin cần có trên trang tổng quan, trang sản phẩm và danh sách đơn hàng. Từ đó mình xác định các thành phần có thể dùng lại giữa các màn hình.

Mình bắt đầu chuẩn bị điều hướng đến danh sách, chi tiết đơn và kiểm tra tên gọi cho nhất quán. Các nhãn trạng thái được đối chiếu với API và luồng xử lý nền, còn bảng và chỉ số được xem lại ở cả trường hợp có dữ liệu lẫn danh sách trống. Cuối tuần, mình đã xác định rõ hơn phần giao diện cần thực hiện cùng nhóm và các trường dữ liệu cần dùng cho phần đó.

### References

#### Bài thực hành FCAJ

- [Serverless: Front-end gọi API Gateway](https://000079.awsfcaj.com/vi/)
- [Serverless: Xử lý đơn hàng với SQS-SNS](https://000083.awsfcaj.com/vi/)

#### Tài liệu AWS

- [Amazon API Gateway Developer Guide](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html)
- [DynamoDB: Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html)

#### Tài liệu dự án và giao diện

- [Workshop FLASHRUSH của nhóm](../../5-workshop/)
- [Thinking in React](https://react.dev/learn/thinking-in-react)
