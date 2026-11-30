---
title: "Tự đánh giá"
date: 2026-11-26
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Qua kỳ thực tập, mình thấy thay đổi rõ nhất nằm ở cách nhìn một ứng dụng. Trước đây mình thường chú ý màn hình có hiển thị đúng hay API có trả dữ liệu hay không. Khi làm FLASHRUSH, mình phải tìm hiểu thêm chuyện gì xảy ra sau một yêu cầu mua: yêu cầu được đưa vào hàng đợi thế nào, tồn kho được cập nhật ở đâu và giao diện lấy kết quả từ nguồn nào.

### Tự đánh giá theo tiêu chí

| STT | Tiêu chí | Mô tả | Tốt | Khá | Trung bình |
| --- | --- | --- | :---: | :---: | :---: |
| 1 | Kiến thức và kỹ năng chuyên môn | Hiểu biết về ngành, áp dụng kiến thức vào thực tế, sử dụng công cụ và chất lượng công việc | ✅ | ☐ | ☐ |
| 2 | Khả năng học hỏi | Tiếp thu kiến thức mới và học hỏi nhanh | ✅ | ☐ | ☐ |
| 3 | Chủ động | Tự tìm hiểu và nhận nhiệm vụ | ☐ | ✅ | ☐ |
| 4 | Tinh thần trách nhiệm | Hoàn thành công việc đúng hạn và đảm bảo chất lượng | ☐ | ✅ | ☐ |
| 5 | Kỷ luật | Tuân thủ giờ giấc, nội quy và quy trình | ☐ | ✅ | ☐ |
| 6 | Tính cầu tiến | Sẵn sàng nhận góp ý và cải thiện | ✅ | ☐ | ☐ |
| 7 | Giao tiếp | Trình bày ý tưởng và báo cáo rõ ràng | ☐ | ✅ | ☐ |
| 8 | Hợp tác nhóm | Làm việc và phối hợp với nhóm | ☐ | ✅ | ☐ |
| 9 | Ứng xử chuyên nghiệp | Tôn trọng đồng nghiệp và môi trường làm việc | ✅ | ☐ | ☐ |
| 10 | Tư duy giải quyết vấn đề | Nhận diện vấn đề và đề xuất giải pháp | ☐ | ✅ | ☐ |
| 11 | Đóng góp vào dự án/tổ chức | Hiệu quả công việc và đóng góp cho nhóm | ☐ | ✅ | ☐ |
| 12 | Tổng thể | Đánh giá chung về kỳ thực tập | ✅ | ☐ | ☐ |

### Phần mình làm được

Các bài lab đầu kỳ giúp mình có nền tảng để đọc kiến trúc của dự án. Mình thực hành quyền truy cập với IAM, làm quen CLI, kiểm tra kết nối trong VPC và sử dụng EC2, S3, RDS. Đến phần FLASHRUSH, những kiến thức đó giúp mình theo được luồng giữa API Gateway, Lambda, SQS và DynamoDB thay vì chỉ nhớ tên từng dịch vụ.

Ở phần Admin/Monitoring, mình tham gia chuẩn bị bố cục, điều hướng và cách trình bày dữ liệu sản phẩm, đơn hàng. Mình đối chiếu nhãn trạng thái với API, kiểm tra các màn hình khi danh sách trống hoặc lỗi kết nối và làm việc với dữ liệu mô phỏng trước khi đối chiếu nguồn CloudWatch. Đây là phần mình có thể liên hệ trực tiếp với hướng Software Engineer đang học.

Mình cũng hiểu rõ hơn trách nhiệm của giao diện khi hiển thị số liệu. Một con số cần có đơn vị, khoảng thời gian và nguồn lấy dữ liệu. Khi chưa lấy được dữ liệu, màn hình phải thể hiện đúng tình huống đó để người xem không hiểu nhầm thành hệ thống không có đơn hàng hoặc không phát sinh lỗi.

### Cách mình làm việc cùng nhóm

Phần giao diện phụ thuộc khá nhiều vào cách API trả dữ liệu và cách nhóm thống nhất trạng thái đơn. Vì vậy, mình cần đối chiếu trước khi sửa nhãn hoặc thay đổi cách hiển thị. Qua những trao đổi này, mình tập cách hỏi vào đúng thông tin còn thiếu, chẳng hạn trường dữ liệu nào được dùng, trạng thái nào có thể xuất hiện và kết quả sẽ được cập nhật lúc nào.

Khi tổng hợp báo cáo, mình tách phần tham gia thực hiện với kết quả chung của nhóm. Cách ghi này giúp mình nhìn rõ đóng góp của bản thân và những phần mới dừng ở mức đọc hiểu thiết kế.

### Những chỗ mình còn yếu

Mình vẫn cần luyện việc đi từ một biểu hiện lỗi trên giao diện đến nguyên nhân phía sau. Biết màn hình không lấy được dữ liệu mới là bước đầu; mình còn phải kiểm tra API, quyền truy cập và log để giải thích được lỗi nằm ở đâu. Với kiến trúc bất đồng bộ, mình cũng cần thực hành thêm các tình huống gửi lại yêu cầu và chờ kết quả xử lý.

Việc diễn đạt kết quả đôi lúc còn dài. Mình muốn báo cáo công việc rõ hơn bằng cách nêu việc đã kiểm tra, kết quả quan sát và câu hỏi còn cần giải quyết. Khi đọc tài liệu tiếng Anh, mình cũng cần giữ thói quen đối chiếu thuật ngữ để tránh hiểu gần đúng rồi áp dụng sai vào cấu hình.

### Tự nhìn lại mức độ tiến bộ

Mình tự đánh giá khá ở phần tiếp thu kiến thức nền tảng và phối hợp phần giao diện với thiết kế của nhóm. Điểm tiến bộ là đã biết lần theo dữ liệu và đặt câu hỏi cụ thể khi đọc một kiến trúc AWS. Phần vận hành và tự triển khai toàn bộ hệ thống vẫn cần thêm thời gian thực hành; mình chưa xem việc hiểu luồng dự án là đủ để tự xử lý mọi tình huống.

Sau kỳ thực tập, mình muốn tiếp tục hướng Software Engineer có kiến thức Cloud. Bài tập tiếp theo mình muốn làm là tự xây dựng một chức năng nhỏ có đăng nhập, API và lưu trữ dữ liệu, rồi bổ sung log và cách kiểm tra lỗi cho chính chức năng đó. Khi làm được trọn phần nhỏ này, mình sẽ mở rộng sang tự động hóa triển khai và CI/CD.
