---
title: "Worklog Tuần 2"
date: 2026-10-19
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Biến ý tưởng RideNow thành bản yêu cầu bằng văn bản mà cả nhóm đồng ý.
* Quyết định ranh giới giữa các service và dữ liệu mà mỗi service sở hữu.
* Phác thảo kiến trúc đầu tiên trên AWS và chọn cách chạy các service.
* Chia việc cho năm người.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Viết danh sách đầu tiên về những gì hành khách, tài xế và admin cần làm được. <br> - Cắt gọn xuống phiên bản có thể làm kịp trong thời gian cho phép. | 19/10/2026 | 19/10/2026 | |
| 3 | - Tách hệ thống thành bảy service: user, driver, trip, payment, matching, notification và một realtime gateway. <br> - Quyết định mỗi service sở hữu một database riêng. | 20/10/2026 | 20/10/2026 | [Microservices on AWS](https://docs.aws.amazon.com/whitepapers/latest/microservices-on-aws/microservices-on-aws.html) |
| 4 | - Xác định cuộc gọi nào phải là HTTP đồng bộ, việc nào nên là sự kiện. <br> - Viết quy tắc đơn giản để áp dụng và danh sách các sự kiện. | 21/10/2026 | 21/10/2026 | [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) <br> [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) |
| 5 | - So sánh các cách chạy container (EC2, Fargate, EKS) và chọn EKS trên Fargate. <br> - Vẽ sơ đồ kiến trúc đầu tiên gồm VPC, private subnet, RDS, cache và load balancer. | 22/10/2026 | 22/10/2026 | [Amazon EKS on AWS Fargate](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html) |
| 6 | - Chia việc: các bạn viết service, mình phụ trách phần cloud và điều phối. <br> - Viết kế hoạch tám tuần và xem lại cùng mentor. | 23/10/2026 | 23/10/2026 | |

### Kết quả tuần 2:

&emsp;◉ Thứ Hai:
<br>&emsp;&emsp;○ Viết ra những gì rider, tài xế và admin cần làm được. Danh sách đầu tiên quá lớn cho tám tuần, và cắt tính năng khó hơn mình nghĩ nhiều so với việc viết ra chúng.
<br>&emsp;&emsp;○ Cuối ngày cả nhóm còn một bản nhỏ hơn mà thật sự làm được.

&emsp;◉ Thứ Ba:
<br>&emsp;&emsp;○ Tách hệ thống thành bảy service: user, driver, trip, payment, matching, notification và một realtime gateway. Mỗi service có database riêng.
<br>&emsp;&emsp;○ Nghe thì nhiều cho năm người, nhưng mỗi service đều nhỏ.

&emsp;◉ Thứ Tư:
<br>&emsp;&emsp;○ Phân loại cuộc gọi nào cần trả lời ngay qua HTTP, việc nào nên là sự kiện. Quy tắc ai cũng nhớ được: nếu bên gọi cần câu trả lời để đi tiếp thì gọi HTTP, còn nếu chỉ là một việc vừa xảy ra và bên khác có thể phản ứng sau thì phát sự kiện.
<br>&emsp;&emsp;○ Viết luôn danh sách sự kiện để không ai phải đoán.

&emsp;◉ Thứ Năm:
<br>&emsp;&emsp;○ So sánh EC2, Fargate và EKS rồi chọn EKS trên Fargate để không ai phải vá server. Mình vẽ sơ đồ kiến trúc đầu tiên gồm VPC, private subnet, RDS, cache và load balancer.
<br>&emsp;&emsp;○ Mình biết EKS sẽ là phần khó nhất với mình, nhưng cũng là phần học được nhiều nhất.

&emsp;◉ Thứ Sáu:
<br>&emsp;&emsp;○ Các bạn nhận service, mình nhận phần cloud và điều phối. Mình viết kế hoạch tám tuần rồi xem lại cùng mentor.
<br>&emsp;&emsp;○ Mentor nhắc cả nhóm nghĩ đến chi phí từ sớm nên mình thêm việc đó vào danh sách.