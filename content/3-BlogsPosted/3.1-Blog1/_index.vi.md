---
title: "Tìm hiểu AWS IAM"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Tìm hiểu AWS IAM: Quản lý người dùng và phân quyền trên AWS

![Tổng quan AWS IAM gồm User, Group, Role, Policy và nguyên tắc Least Privilege](/images/3-BlogsPosted/3.1-Blog1/aws-iam-overview.png)

[Xem bài đăng trên Facebook](https://www.facebook.com/share/p/1DrhZLrTLU/)

## 1. Giới thiệu
Khi mới bắt đầu học AWS, mình thấy có khá nhiều dịch vụ cần tìm hiểu như EC2, S3 hay VPC. Trong lúc học, mình có một thắc mắc: nếu nhiều người cùng sử dụng một tài khoản AWS thì làm sao để mỗi người chỉ được truy cập những tài nguyên phục vụ công việc của mình?

Ví dụ, một nhóm phát triển phần mềm có người phụ trách máy chủ EC2, trong khi người khác chỉ cần truy cập S3 để quản lý dữ liệu. Nếu tất cả đều có quyền Administrator, một thao tác nhầm có thể ảnh hưởng đến những tài nguyên không thuộc phạm vi công việc của họ.

Đó là lý do mình bắt đầu tìm hiểu AWS Identity and Access Management (IAM).

## 2. AWS IAM là gì?
AWS IAM là dịch vụ giúp quản lý danh tính và quyền truy cập vào tài nguyên AWS.

Hiểu đơn giản, IAM cho phép xác định ai được truy cập, được thực hiện hành động gì và trên tài nguyên nào.

Ví dụ, mình có thể tạo một người dùng chỉ được phép xem danh sách S3 Bucket nhưng không được phép xóa dữ liệu bên trong.

IAM không tính phí riêng cho việc tạo User, Group, Role hoặc Policy. Tuy nhiên, những tài nguyên AWS được sử dụng vẫn có thể phát sinh chi phí.

## 3. Các thành phần cơ bản của IAM

### IAM User
IAM User là một danh tính được tạo trong tài khoản AWS. User có thể được cấp thông tin xác thực và quyền truy cập phù hợp với nhu cầu sử dụng.

Ví dụ, mình có thể tạo User `s3-student` và chỉ cấp quyền xem danh sách Bucket trên S3.

### IAM Group
IAM Group giúp quản lý quyền cho nhiều IAM User.

Giả sử một nhóm có năm thành viên cùng cần truy cập S3. Thay vì cấp Policy riêng cho từng người, mình có thể thêm họ vào một Group và gán Policy cho Group đó.

### IAM Role
IAM Role cho phép một người dùng, ứng dụng hoặc dịch vụ được phép đảm nhận một vai trò và sử dụng thông tin xác thực tạm thời.

Ví dụ, một ứng dụng chạy trên EC2 có thể sử dụng IAM Role để đọc dữ liệu từ S3 mà không cần lưu Access Key dài hạn trong mã nguồn.

Đây là phần mình muốn tìm hiểu kỹ hơn khi bắt đầu kết hợp các dịch vụ AWS.

### IAM Policy
IAM Policy là tài liệu JSON dùng để xác định quyền truy cập.

Ví dụ, Policy dưới đây cho phép xem danh sách S3 Bucket:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListAllMyBuckets",
      "Resource": "*"
    }
  ]
}
```
Trong đó, `Effect` xác định cho phép hoặc từ chối, `Action` là hành động được áp dụng và `Resource` xác định tài nguyên liên quan.

Policy này cho phép liệt kê Bucket nhưng không tự động cấp quyền xem các Object bên trong.

## 4. Nguyên tắc Least Privilege
Khi tìm hiểu IAM, mình gặp khái niệm Least Privilege, nghĩa là chỉ cấp những quyền cần thiết để thực hiện công việc.

Ví dụ, nếu một người chỉ cần tải file từ S3 xuống, việc cấp toàn bộ quyền `AmazonS3FullAccess` sẽ rộng hơn nhu cầu thực tế.

Thay vào đó, mình có thể giới hạn quyền đọc Object trong một Bucket cụ thể.

Nguyên tắc này giúp giảm nguy cơ xóa nhầm hoặc thay đổi những tài nguyên mà người dùng không cần quản lý.

## 5. Thực hành tạo IAM User và cấp quyền S3
Để hiểu rõ hơn cách IAM hoạt động, mình chọn bài thực hành tạo một IAM User chỉ có quyền xem danh sách S3 Bucket.

Các bước thực hiện:

1. Truy cập AWS Management Console và mở dịch vụ IAM.
2. Tạo IAM User có tên `s3-student`.
3. Tạo Policy `S3ListBucketsOnly` với quyền `s3:ListAllMyBuckets`.
4. Gán Policy cho User vừa tạo.
5. Kiểm tra quyền truy cập bằng IAM Policy Simulator hoặc đăng nhập bằng User thử nghiệm.
6. Thu hồi quyền và xóa tài nguyên thử nghiệm khi hoàn thành.
Nếu User chỉ có Policy này và không được cấp thêm quyền từ nguồn khác, User có thể liệt kê Bucket nhưng không có quyền liệt kê các Object bên trong Bucket.



## 6. Những điều mình rút ra
Qua việc tìm hiểu IAM, mình đã phân biệt rõ hơn cách sử dụng User, Group, Role và Policy.

Trong đó, mình thấy IAM Role khá thú vị vì có thể giúp ứng dụng truy cập các dịch vụ AWS bằng thông tin xác thực tạm thời.

Mình cũng hiểu thêm vì sao việc phân quyền cần được tính đến ngay từ khi bắt đầu xây dựng một hệ thống.

Ở những bài học tiếp theo, mình muốn thử sử dụng IAM Role cùng EC2 và S3 để tìm hiểu cách một ứng dụng truy cập dữ liệu trên AWS.

## 7. Tài liệu tham khảo

- AWS IAM Documentation: [https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- AWS IAM Security Best Practices: [https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- First Cloud Journey: [https://cloudjourney.awsfcaj.com/vi/](https://cloudjourney.awsfcaj.com/vi/)
#AWS #AWSIAM #CloudComputing #AWSStudyGroup #FirstCloudJourney
