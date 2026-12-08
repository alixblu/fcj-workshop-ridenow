---
title: "Chia sẻ và đóng góp ý kiến"
date: 2026-11-30
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

### Đánh giá chung

**1. Môi trường làm việc**

Làm RideNow cho mình một mục tiêu cụ thể để học AWS. Nhóm năm người chọn làm hệ thống gọi xe; mình phụ trách phần cloud, còn các bạn làm các service. Có một dự án thật khiến mỗi service AWS trở nên cần thiết chứ không còn trừu tượng. Cả nhóm phải thống nhất cách bảy service giao tiếp với nhau trước khi triển khai, và những buổi bàn ở tuần 2, tuần 3 là một trong những phần hữu ích nhất của kỳ thực tập.

**2. Sự hỗ trợ của mentor / team admin**

Lộ trình học cho mình điểm bắt đầu, còn các buổi họp tiến độ hằng tuần với mentor giúp mình xem lại kế hoạch. Một ví dụ: ở tuần 2 mentor nhắc cả nhóm nghĩ đến chi phí từ sớm, và lời nhắc đó theo mình đến tận lần kiểm tra hóa đơn cuối. Mình vẫn phải tự đọc tài liệu AWS và tìm hiểu chi tiết, nhất là khi thiết lập những thứ chưa từng dùng như add-on của EKS hay IAM role cho service account.

**3. Mức độ phù hợp với ngành học**

RideNow kết nối kiến thức backend và cơ sở dữ liệu ở trường với việc triển khai trên AWS. Mình không chỉ nghĩ đến chuyện API chạy được trên máy: khi chạy trên EKS, các service còn cần image, mạng, secret và quyền phù hợp. Việc thiết kế mỗi service một database và chọn giữa gọi HTTP hay sự kiện cũng dùng lại kiến thức trên lớp, nhưng thực tế hơn nhiều.

**4. Cơ hội học hỏi và phát triển kỹ năng**

CloudFormation template đầu tiên của mình lỗi ba lần do thiếu dependency và sai policy ARN. Đọc stack events giúp mình tìm ra vấn đề, và mình giữ thói quen đó từ đó. Việc đưa cluster chạy trên Fargate cho mình thấy có nhiều cấu hình nằm giữa ứng dụng và một bản triển khai chạy được, chẳng hạn dịch vụ DNS cứ Pending cho tới khi mình patch. Mình cũng học được nhiều từ việc viết: biến template thành guide buộc mình hiểu từng bước đủ rõ để giải thích lại.

**5. Văn hóa và tinh thần làm việc nhóm**

Mỗi người làm một phần của RideNow nên cả nhóm cần những quy ước chung. Việc thống nhất quy tắc nhánh, tên tài nguyên và contract giữa các service giúp kết nối các phần lại và giải thích trong workshop dễ hơn. Những tuần cuối, các bạn tự viết trang workshop của mình và mình review, qua đó mình thấy làm nhóm dễ hơn nhiều khi ai cũng biết mình sở hữu phần nào. Tuy vậy, khi làm trưởng nhóm mình vẫn gặp khó khăn trong việc sắp xếp timeline thực tế.

**6. Chính sách và quyền lợi thực tập**

Tài liệu AWS và dự án cho mình cơ hội thực hành với các service thay vì chỉ đọc lý thuyết. Các sự kiện cả nhóm tham gia, như FCAJ Community Day và Student Community Day, cũng cho thêm nhiều thứ ngoài dự án. Mình học cách chú ý đến chi phí: ban đầu mình đánh giá thấp chi phí theo giờ của NAT gateway, nên mình viết ghi chú dọn dẹp từ sớm và xóa sạch mọi thứ vào cuối kỳ.

### Cảm nhận sau kỳ thực tập

Phần mình gặp khó khăn nhất là lập kế hoạch. Timeline của mình chưa phải lúc nào cũng thực tế nên tiến độ công việc chưa được suôn sẻ. Lần sau mình muốn chia việc nhỏ hơn, dành thời gian cho vấn đề phát sinh và trao đổi tiến độ với team thường xuyên hơn.

Mình cũng nhận ra làm trưởng nhóm phần lớn là làm cho việc của người khác dễ đi: contract, quy tắc đặt tên và các guide viết sẵn giúp các bạn làm mà không phải chờ mình. Mình không nghĩ mình sẽ luyện kỹ năng này nhiều đến vậy.

Mình nghĩ thêm các ví dụ về cách chia mốc dự án và theo dõi tiến độ sẽ hữu ích cho những bạn mới làm trưởng nhóm. Thảo luận thêm về lựa chọn kiến trúc và các lỗi thường gặp khi triển khai cũng sẽ giúp người học liên hệ bài học với dự án của mình.

Mình muốn tiếp tục tìm hiểu về DevOps và phát triển backend. Cụ thể, mình muốn làm quen hơn với việc triển khai, vận hành các service và cải thiện cách lập kế hoạch khi làm việc nhóm.

Cảm ơn các anh chị mentor, ban tổ chức và các bạn trong nhóm đã hỗ trợ mình trong suốt bootcamp.
