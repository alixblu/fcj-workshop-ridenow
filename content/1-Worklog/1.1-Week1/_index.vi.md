---
title: "Worklog Tuần 1"
date: 2026-10-12
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1:

* Làm quen với team, các mentor và cách vận hành của kỳ thực tập.
* Có tài khoản AWS dùng được, bật MFA, tạo IAM user và cảnh báo ngân sách để không bị bất ngờ về hóa đơn.
* Nắm các khái niệm cốt lõi: Region, Availability Zone, VPC, IAM và việc chạy container trên AWS nghĩa là gì.
* Cùng team bàn ý tưởng và chốt một dự án để làm trong tám tuần.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Buổi gặp đầu tiên với mentor và bốn bạn trong nhóm (Thuận, Đào, Hào, Nhi). <br> - Nghe phổ biến quy định thực tập, lịch trình đến 05/12 và cách báo cáo tiến độ. <br> - Tạo nhóm chat và repository chung của team. | 12/10/2026 | 12/10/2026 | [FCJ - Explore AWS Services](https://cloudjourney.awsstudygroup.com/1-explore/) |
| 3 | - Tạo tài khoản AWS, bật MFA cho root user và tạo một IAM user admin để dùng hằng ngày. <br> - Thiết lập AWS Budgets và billing alarm. <br> - Đọc về Region và Availability Zone. | 13/10/2026 | 13/10/2026 | [Create Your First AWS Account](https://000001.awsstudygroup.com/) |
| 4 | - Học căn bản về VPC: subnet, route table, internet gateway, NAT gateway. <br> - Tự bấm tạo một VPC đầu tiên trên console để xem các phần ghép với nhau thế nào. | 14/10/2026 | 14/10/2026 | [Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) |
| 5 | - Học IAM cho đàng hoàng: user, role, policy và vì sao dùng role tốt hơn access key. <br> - Mỗi thành viên ghi ra hai, ba ý tưởng dự án. | 15/10/2026 | 15/10/2026 | [IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) |
| 6 | - Cả nhóm brainstorm: so sánh ý tưởng theo tiêu chí "có làm xong trong tám tuần không" và "có dùng đủ nhiều dịch vụ AWS không". <br> - Chốt làm nền tảng gọi xe và đặt tên là RideNow. <br> - Thống nhất mình làm trưởng nhóm và phụ trách phần cloud. | 16/10/2026 | 16/10/2026 | |

### Kết quả tuần 1:

&emsp;◉ Thứ Hai:
<br>&emsp;&emsp;○ Lần đầu gặp mentor và bốn bạn còn lại. Cả nhóm đọc qua nội quy, lịch đến ngày 05/12 và thống nhất cách báo cáo tiến độ mỗi tuần.
<br>&emsp;&emsp;○ Lập nhóm chat và repository chung, để ngay từ ngày đầu mọi thứ nằm cùng một chỗ.

&emsp;◉ Thứ Ba:
<br>&emsp;&emsp;○ Tạo tài khoản AWS, bật MFA cho root và làm một admin user để dùng hằng ngày, từ giờ khỏi đăng nhập bằng root nữa.
<br>&emsp;&emsp;○ Cài budget và cảnh báo hóa đơn trước khi đụng tới dịch vụ nào khác. Chiều đó đọc về Region và Availability Zone thấy dễ hơn hẳn vì tài khoản đã sẵn trước mặt.

&emsp;◉ Thứ Tư:
<br>&emsp;&emsp;○ VPC lúc đầu rối thật: subnet, route table, internet gateway, NAT gateway. Mình chỉ hiểu sau khi vẽ ra giấy rồi tự dựng một cái nhỏ bằng tay trên console.

&emsp;◉ Thứ Năm:
<br>&emsp;&emsp;○ Học IAM: user, role, policy. Điều rút ra là vì sao role an toàn hơn access key. Cả nhóm không để key trong code, và điều này về sau định hình cách cả dự án xử lý thông tin xác thực.
<br>&emsp;&emsp;○ Mỗi người cũng ghi ra hai, ba ý tưởng dự án cho ngày hôm sau.

&emsp;◉ Thứ Sáu:
<br>&emsp;&emsp;○ Cả nhóm so các ý tưởng theo hai câu hỏi: tám tuần có làm xong không, và có dùng đủ nhiều dịch vụ AWS không. Cuối cùng chọn nền tảng gọi xe, đặt tên RideNow, vì nó cần nhiều dịch vụ nói chuyện với nhau.
<br>&emsp;&emsp;○ Mình nhận làm trưởng nhóm và phụ trách phần cloud. Hơi run nên mình ghi sẵn những việc cần quyết định trong tuần sau.