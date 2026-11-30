---
title: "Tìm hiểu AWS Region và Availability Zone"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Tìm hiểu AWS Region và Availability Zone: Cách AWS tổ chức hạ tầng Cloud

![Một AWS Region gồm ba Availability Zone độc lập kết nối qua mạng độ trễ thấp](/images/3-BlogsPosted/3.2-Blog2/aws-region-availability-zones.png)

[Xem bài đăng trên Facebook](https://www.facebook.com/share/p/1EXnXmQhYR/)

## 1. Giới thiệu
Khi bắt đầu tìm hiểu AWS, mình thường thấy một mục lựa chọn Region ở góc trên của AWS Management Console.

Có những tên như Asia Pacific (Singapore), US East (N. Virginia) hoặc Asia Pacific (Tokyo). Lúc đầu, mình nghĩ đây chỉ là cách chọn vị trí máy chủ. Nhưng khi đọc thêm tài liệu về hạ tầng AWS, mình nhận ra việc lựa chọn Region còn ảnh hưởng đến độ trễ, chi phí và cách thiết kế hệ thống.

Bên cạnh Region, AWS còn sử dụng khái niệm Availability Zone (AZ). Hai khái niệm này có mối liên hệ với nhau nhưng đảm nhận những vai trò khác nhau.

Trong bài viết này, mình sẽ tìm hiểu cách AWS tổ chức hạ tầng theo Region và Availability Zone, cũng như lý do cần quan tâm đến chúng khi triển khai ứng dụng.

## 2. AWS Region là gì?
AWS Region là một khu vực địa lý riêng biệt, nơi AWS triển khai và vận hành hạ tầng Cloud.

Mỗi Region có mã định danh riêng.

Ví dụ:
- `ap-southeast-1`: Asia Pacific (Singapore)
- `ap-northeast-1`: Asia Pacific (Tokyo)
- `us-east-1`: US East (N. Virginia)

Khi tạo tài nguyên AWS có phạm vi theo Region, mình cần lựa chọn Region để triển khai tài nguyên đó.

Việc lựa chọn Region có thể ảnh hưởng đến thời gian phản hồi của ứng dụng. Nếu người dùng chủ yếu ở Việt Nam, mình có thể cân nhắc những Region ở khu vực châu Á và kiểm tra độ trễ thực tế trước khi quyết định.

Ngoài ra, giá dịch vụ và mức độ hỗ trợ của từng dịch vụ AWS có thể khác nhau giữa các Region.

## 3. Availability Zone là gì?
Availability Zone, thường được viết tắt là AZ, là một vị trí hạ tầng được cách ly trong một AWS Region.

Một Region có nhiều Availability Zone. Mỗi AZ gồm một hoặc nhiều trung tâm dữ liệu với hệ thống điện, mạng và kết nối dự phòng.

Các AZ trong cùng một Region được kết nối với nhau bằng mạng có băng thông cao và độ trễ thấp.

Ví dụ, trong Region ap-southeast-1, mình có thể gặp các AZ như:
- `ap-southeast-1a`
- `ap-southeast-1b`
- `ap-southeast-1c`

Các tên trên minh họa cách đặt tên AZ. AWS có thể ánh xạ tên AZ đến vị trí vật lý khác nhau giữa một số tài khoản cũ.

Việc tách hạ tầng thành nhiều AZ giúp giảm nguy cơ một sự cố tại một vị trí làm gián đoạn toàn bộ ứng dụng, nếu hệ thống được triển khai để sử dụng nhiều AZ.

## 4. Region và Availability Zone khác nhau như thế nào?
Để dễ hình dung, mình xem một Region như một khu vực địa lý lớn. Bên trong Region đó có nhiều Availability Zone độc lập.

Ví dụ, một ứng dụng được triển khai trong Region Singapore và sử dụng hai AZ khác nhau.

Nếu hạ tầng tại một AZ gặp sự cố, phần ứng dụng ở AZ còn lại vẫn có khả năng tiếp tục phục vụ người dùng, với điều kiện hệ thống có cơ chế chuyển hướng lưu lượng và các thành phần phụ thuộc được thiết kế phù hợp.

Mình có thể tóm tắt sự khác biệt như sau:

| Region | Availability Zone |
| --- | --- |
| Là khu vực địa lý của AWS | Là vị trí hạ tầng bên trong Region |
| Chứa nhiều AZ | Gồm một hoặc nhiều trung tâm dữ liệu |
| Có thể ảnh hưởng đến chi phí, độ trễ và vị trí dữ liệu | Giúp thiết kế hệ thống chịu được sự cố tại một vị trí |
| Được xác định bằng mã như `ap-southeast-1` | Được xác định bằng mã như `ap-southeast-1a` |

## 5. Tại sao nên triển khai ứng dụng trên nhiều AZ?
Giả sử mình có một website bán hàng đang hoạt động trên một máy chủ duy nhất tại một Availability Zone.

Nếu máy chủ hoặc hạ tầng tại AZ đó gặp sự cố, người dùng có thể không truy cập được website.

Để giảm rủi ro, mình có thể thiết kế hệ thống chạy trên hai AZ. Khi một AZ gặp vấn đề, lưu lượng truy cập được chuyển đến các tài nguyên còn hoạt động ở AZ còn lại.

Tuy nhiên, việc triển khai ở nhiều AZ cũng cần quan tâm đến chi phí và đồng bộ dữ liệu. Chẳng hạn, lưu lượng truyền giữa các AZ có thể phát sinh phí tùy dịch vụ và cách sử dụng.

Ngoài ra, Multi-AZ không tự động giải quyết mọi sự cố. Ứng dụng vẫn cần có cơ chế kiểm tra tình trạng hoạt động, chuyển đổi dự phòng và xử lý những thành phần phụ thuộc.

## 6. Những yếu tố cần xem xét khi chọn Region
Qua phần tìm hiểu này, mình thấy có một số vấn đề cần kiểm tra trước khi chọn Region.

Đầu tiên là vị trí người dùng. Mình nên cân nhắc Region có độ trễ mạng phù hợp với nhóm người sử dụng chính.

Tiếp theo là chi phí. Cùng một loại tài nguyên nhưng giá có thể khác nhau giữa các Region.

Một vấn đề khác là tính sẵn có của dịch vụ. AWS không nhất thiết cung cấp mọi dịch vụ hoặc tính năng mới tại tất cả Region cùng thời điểm.

Cuối cùng là yêu cầu lưu trữ dữ liệu. Với những ứng dụng có quy định về vị trí dữ liệu, cần kiểm tra phạm vi lưu trữ và xử lý dữ liệu của từng dịch vụ.

## 7. Những điều mình rút ra
Sau khi tìm hiểu về Region và Availability Zone, mình hiểu rằng vị trí triển khai tài nguyên có ảnh hưởng trực tiếp đến cách vận hành hệ thống Cloud.

Region giúp mình lựa chọn khu vực địa lý phù hợp với ứng dụng. Trong khi đó, Availability Zone cho phép thiết kế hạ tầng theo nhiều vị trí cách ly để tăng khả năng chịu lỗi.

Điều mình muốn tìm hiểu kỹ hơn là cách một ứng dụng phát hiện sự cố tại một AZ và tự động chuyển lưu lượng sang AZ khác.

Đây là kiến thức mình nghĩ khá hữu ích khi bắt đầu học về High Availability trên AWS.

## 8. Tài liệu tham khảo
- [AWS Regions and Availability Zones](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions-availability-zones.html)
- [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)
- [AWS Regions](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions.html)

#AWS #AWSRegion #AvailabilityZone #CloudComputing #AWSStudyGroup #FirstCloudJourney
