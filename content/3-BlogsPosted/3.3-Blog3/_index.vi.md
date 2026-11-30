---
title: "Tìm hiểu AWS Lambda: Chạy ứng dụng mà không cần quản lý máy chủ"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

![Sơ đồ môi trường thực thi AWS Lambda](/images/3-BlogsPosted/3.3-Blog3/aws-lambda-execution-environment.png)

[Xem bài đăng trên Facebook](https://www.facebook.com/share/p/1E5T3GKh4Q/)

## 1. Giới thiệu

Khi phát triển một ứng dụng, thông thường mình cần có một máy chủ để chạy chương trình và xử lý các yêu cầu từ người dùng.

Tuy nhiên, không phải ứng dụng nào cũng có người sử dụng liên tục. Chẳng hạn, một hệ thống xử lý hình ảnh chỉ cần hoạt động khi có người tải ảnh lên. Nếu duy trì một máy chủ chạy 24/7 chỉ để chờ những yêu cầu như vậy thì có thể gây lãng phí tài nguyên.

Vậy liệu mình có thể chỉ chạy chương trình khi thực sự cần đến nó không?

Đây là lý do mình tìm hiểu về AWS Lambda và mô hình Serverless Computing.

## 2. AWS Lambda là gì?

AWS Lambda là dịch vụ tính toán cho phép thực thi mã nguồn mà không cần trực tiếp cấp phát hoặc quản lý máy chủ.

Với cách sử dụng phổ biến của Lambda, thay vì thiết lập một máy chủ, cài đặt môi trường và duy trì hoạt động của ứng dụng, mình có thể viết một Function và cấu hình điều kiện để Function đó được thực thi.

AWS sẽ đảm nhận phần quản lý hạ tầng và mở rộng tài nguyên tính toán trong phạm vi các giới hạn của dịch vụ.

Thuật ngữ **Serverless** không có nghĩa hệ thống không sử dụng máy chủ. Máy chủ vẫn tồn tại, nhưng phần lớn công việc quản lý hạ tầng được AWS đảm nhận.

Người phát triển có thể tập trung nhiều hơn vào mã nguồn và logic xử lý của ứng dụng.

## 3. AWS Lambda hoạt động như thế nào?

Một đặc điểm của AWS Lambda là khả năng thực thi chương trình dựa trên sự kiện (Event-driven).

Ví dụ, mình xây dựng một ứng dụng cho phép người dùng tải ảnh lên và cần tạo thêm ảnh thu nhỏ (Thumbnail) để hiển thị trên website.

Quá trình xử lý có thể diễn ra như sau:

1. Người dùng tải hình ảnh lên hệ thống.
2. Một sự kiện được tạo ra khi hình ảnh được lưu thành công.
3. Sự kiện kích hoạt Lambda Function.
4. Lambda thực thi đoạn mã xử lý hình ảnh.
5. Hình ảnh sau khi xử lý được lưu lại để sử dụng.

Trong trường hợp này, mình không cần xây dựng một chương trình chạy liên tục chỉ để kiểm tra xem có hình ảnh mới hay không.

Lambda có thể thực hiện công việc khi nhận được sự kiện phù hợp.

## 4. Các thành phần cơ bản của AWS Lambda

Khi tìm hiểu Lambda, mình gặp một số khái niệm cần phân biệt:

- **Function** là đơn vị chứa mã nguồn và các cấu hình cần thiết để Lambda thực thi một công việc.
- **Runtime** là môi trường thực thi chương trình. AWS Lambda hỗ trợ nhiều ngôn ngữ lập trình như Python, Java, Node.js và .NET.
- **Handler** là điểm bắt đầu mà Lambda gọi đến khi thực thi Function.
- **Event** là dữ liệu đầu vào được truyền vào Function trong một lần thực thi. Nội dung Event phụ thuộc vào nguồn kích hoạt.
- **Trigger** là nguồn hoặc cơ chế được cấu hình để kích hoạt Function, chẳng hạn như một yêu cầu API, sự kiện tải tệp tin hoặc lịch chạy định kỳ.

Hiểu được những thành phần này giúp mình dễ hình dung hơn cách một đoạn mã được thực thi trong môi trường Serverless.

## 5. Một ví dụ đơn giản với Python

Để hiểu rõ hơn cách Lambda nhận dữ liệu và trả về kết quả, mình có thể sử dụng một Function đơn giản như sau:

```python
def lambda_handler(event, context):
    name = event.get("name", "Guest")

    return {
        "message": f"Hello, {name}!"
    }
```

Giả sử dữ liệu đầu vào là:

```json
{
  "name": "AWS Student"
}
```

Kết quả mong đợi khi Function được thực thi là:

```json
{
  "message": "Hello, AWS Student!"
}
```

Ví dụ này không thực hiện công việc quá phức tạp, nhưng giúp mình hiểu được cách Lambda nhận Event, xử lý dữ liệu và trả về kết quả.

Từ đó, mình có thể mở rộng Function để thực hiện những công việc khác như kiểm tra dữ liệu, xử lý đơn hàng hoặc tương tác với cơ sở dữ liệu.

## 6. Cold Start trong AWS Lambda

Trong quá trình tìm hiểu Lambda, mình gặp một khái niệm khá thú vị là **Cold Start**.

Khi chưa có môi trường thực thi phù hợp để xử lý một yêu cầu, Lambda cần khởi tạo môi trường mới, tải mã nguồn và chuẩn bị những thành phần cần thiết trước khi chạy Function. Quá trình này có thể khiến thời gian phản hồi của yêu cầu lâu hơn.

Nếu môi trường thực thi vẫn còn khả dụng, Lambda có thể tái sử dụng nó cho những yêu cầu tiếp theo. Trường hợp này thường được gọi là **Warm Start**.

Cold Start là một vấn đề cần quan tâm đối với những ứng dụng yêu cầu thời gian phản hồi thấp.

Một số cách có thể giúp giảm ảnh hưởng của Cold Start là hạn chế các thư viện không cần thiết, tối ưu mã nguồn khởi tạo hoặc sử dụng Provisioned Concurrency khi phù hợp với nhu cầu và ngân sách.

## 7. Chi phí sử dụng AWS Lambda

Với Lambda Function sử dụng mô hình tính phí theo yêu cầu thông thường, chi phí chủ yếu phụ thuộc vào số lần Function được gọi, thời gian thực thi và lượng bộ nhớ được cấu hình.

Giả sử mình có một ứng dụng chỉ xử lý vài yêu cầu mỗi ngày. Thay vì duy trì một máy chủ hoạt động liên tục, mình có thể sử dụng Lambda để xử lý khi có yêu cầu phát sinh.

Tuy nhiên, điều đó không có nghĩa Lambda luôn rẻ hơn máy chủ truyền thống.

Nếu ứng dụng có lượng yêu cầu lớn, thời gian xử lý dài hoặc cần sử dụng thêm nhiều dịch vụ khác, tổng chi phí vẫn có thể tăng lên đáng kể.

Vì vậy, cần dựa vào đặc điểm của ứng dụng để lựa chọn giải pháp phù hợp.

## 8. Khi nào nên sử dụng AWS Lambda?

Theo những gì mình tìm hiểu, Lambda khá phù hợp với các công việc như xử lý hình ảnh, kiểm tra dữ liệu đầu vào, xây dựng API, xử lý sự kiện hoặc tự động hóa những tác vụ định kỳ.

Tuy nhiên, Lambda cũng có những giới hạn về tài nguyên, thời gian thực thi và khả năng xử lý đồng thời.

Ngoài ra, trong một số cơ chế kích hoạt, cùng một sự kiện có thể được gửi đến Function nhiều lần. Nếu Function xử lý những nghiệp vụ như thanh toán hoặc tạo đơn hàng, lập trình viên cần có cơ chế tránh thực hiện trùng lặp.

Đây là một vấn đề mình thấy khá quan trọng khi đưa Serverless vào các hệ thống thực tế.

## 9. Những điều mình rút ra

Trước đây, khi nghĩ đến việc triển khai một ứng dụng backend, mình thường hình dung đến một máy chủ chạy liên tục để tiếp nhận và xử lý yêu cầu.

AWS Lambda mang đến một cách tiếp cận khác. Với những công việc phù hợp, chương trình có thể được tổ chức thành các Function và thực thi khi có sự kiện phát sinh.

Dù không cần trực tiếp quản lý máy chủ, người phát triển vẫn phải quan tâm đến hiệu năng, bảo mật, chi phí và cách xử lý lỗi của ứng dụng.

Điều mình muốn tìm hiểu sâu hơn là cách kết hợp nhiều Lambda Function để xây dựng một hệ thống backend hoàn chỉnh, cũng như cách hệ thống xử lý khi có nhiều yêu cầu được gửi đến cùng một lúc.

## 10. Tài liệu tham khảo

- [First Cloud Journey](https://cloudjourney.awsfcaj.com/vi/)
- [AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [AWS Lambda Pricing](https://aws.amazon.com/lambda/pricing/)
- [Lambda Execution Environment](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html)

#AWS #AWSLambda #Serverless #ServerlessComputing #CloudComputing #EventDriven #AWSStudyGroup #FirstCloudJourney
