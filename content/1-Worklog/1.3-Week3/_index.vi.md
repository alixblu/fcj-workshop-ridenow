---
title: "Worklog Tuần 3"
date: 2026-10-26
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Thiết kế phần code để năm người làm song song mà không giẫm chân nhau.
* Thống nhất API contract, sự kiện và quyền sở hữu database.
* Chạy được cả hệ thống trên một máy trước khi đụng tới cloud.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Dựng cấu trúc repository, quy tắc nhánh và thói quen tạo pull request. <br> - Viết hướng dẫn ngắn về cách tổ chức một service. | 26/10/2026 | 26/10/2026 | |
| 3 | - Viết API contract cho từng service để frontend và các service khác biết cần mong đợi gì. <br> - Định nghĩa tên sự kiện và dữ liệu mà mỗi sự kiện mang theo. | 27/10/2026 | 27/10/2026 | |
| 4 | - Vẽ schema database cho từng service và gom vào một file DBML. <br> - Rà soát schema cùng từng bạn. | 28/10/2026 | 28/10/2026 | [DBML](https://dbml.dbdiagram.io/docs/) |
| 5 | - Viết cấu hình Docker Compose: PostgreSQL cho từng service, Valkey và LocalStack để giả lập SNS, SQS. <br> - Giúp các bạn chạy được service của mình trong container. | 29/10/2026 | 29/10/2026 | [Docker Compose](https://docs.docker.com/compose/) <br> [LocalStack](https://docs.localstack.cloud/) |
| 6 | - Review các pull request đầu tiên. <br> - Chạy toàn bộ hệ thống ở máy local lần đầu và ghi lại những chỗ lỗi. | 30/10/2026 | 30/10/2026 | |

### Kết quả tuần 3:

&emsp;◉ Thứ Hai:
<br>&emsp;&emsp;○ Dựng cấu trúc repository, đặt quy tắc nhánh đơn giản và tập thói quen làm pull request nhỏ. Mình cũng viết một guide ngắn về cách tổ chức mỗi service. Nhờ vậy sau này đỡ đau đầu khi merge rất nhiều.

&emsp;◉ Thứ Ba:
<br>&emsp;&emsp;○ Viết API contract cho từng service, cùng tên sự kiện và dữ liệu mỗi sự kiện mang theo. Đây là tài liệu hữu ích nhất tuần, vì các bạn làm service mà không phải chờ nhau, còn frontend biết trước sẽ nhận gì.

&emsp;◉ Thứ Tư:
<br>&emsp;&emsp;○ Vẽ schema cho mọi database và gom hết vào một file DBML. Ngồi rà từng người mất cả ngày, nhưng bắt được hai service định đọc thẳng bảng của nhau.

&emsp;◉ Thứ Năm:
<br>&emsp;&emsp;○ Viết Docker Compose gồm một PostgreSQL cho mỗi service, Valkey và LocalStack để giả lập SNS, SQS. Nhờ nó cả nhóm thử được luồng sự kiện mà không tốn đồng nào trên AWS.
<br>&emsp;&emsp;○ Phần còn lại của ngày mình giúp các bạn chạy được service trong container.

&emsp;◉ Thứ Sáu:
<br>&emsp;&emsp;○ Review các pull request đầu tiên, rồi chạy toàn bộ hệ thống ở local lần đầu. Ba service không khởi động được do sai biến môi trường. Cả nhóm sửa xong trước giờ nghỉ trưa và ghi lại tên các biến để dùng cho các guide.