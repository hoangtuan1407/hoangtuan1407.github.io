---
title: "Worklog Tuần 11"
date: 2026-11-30
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Làm chủ các tính năng nâng cao của Amazon CloudFront (kết hợp EC2 & S3 Origin, Invalidations, Custom Error Pages, Origin Failover, Response Headers, Cache Behaviors) và điện toán biên với Lambda@Edge.
* Tìm hiểu và thực hành triển khai, kết nối máy trạm ảo trên đám mây cho môi trường làm việc hiện đại với Amazon WorkSpaces (Windows on AWS).

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu kiến trúc Amazon CloudFront (Edge Locations, Origin Access Control - OAC, Cache Policy, Metrics & Logs) <br> - Thực hành chuẩn bị: Tạo VPC, EC2 Origin, S3 Origin; khởi tạo CloudFront Distribution, thêm EC2 Origin và kiểm thử ứng dụng | 30/11/2026 | 30/11/2026 | [CloudFront Workshop](https://000130.awsfcaj.com) |
| 3 | - Thực hành CloudFront nâng cao: <br>&emsp; + Kiểm thử Distribution Invalidations và cấu hình Custom Error Pages <br>&emsp; + Tạo Origin Group (Origin Failover), cấu hình Response Headers Policies và tạo thêm Cache Behavior | 01/12/2026 | 01/12/2026 | [CloudFront Workshop](https://000130.awsfcaj.com) |
| 4 | - Thực hành Lambda@Edge: <br>&emsp; + Phân biệt Lambda@Edge và CloudFront Functions <br>&emsp; + Tạo hàm Lambda@Edge (tại Region us-east-1), triển khai gắn vào CloudFront Distribution và kiểm thử hoạt động | 02/12/2026 | 02/12/2026 | [CloudFront Workshop](https://000130.awsfcaj.com) |
| 5 | - Tìm hiểu giải pháp máy trạm ảo Amazon WorkSpaces (Windows on AWS) <br> - Thực hành triển khai: Hoàn tất các bước chuẩn bị và khởi tạo môi trường Amazon WorkSpaces | 03/12/2026 | 03/12/2026 | [Amazon WorkSpaces](https://000093.awsfcaj.com) |
| 6 | - Thực hành: Kiểm thử truy cập máy trạm ảo qua trình duyệt web (Browser) và ứng dụng WorkSpaces Client | 04/12/2026 | 04/12/2026 | [Amazon WorkSpaces](https://000093.awsfcaj.com) |

### Kết quả đạt được tuần 11:

* Làm chủ Amazon CloudFront và điện toán biên (Lambda@Edge):
  * Hiểu rõ cơ chế phân phối nội dung tĩnh/động qua hệ thống Edge Locations và cách bảo vệ S3 Origin an toàn bằng Origin Access Control (OAC).
  * Triển khai và cấu hình thành công một CloudFront Distribution hoàn chỉnh kết hợp cả EC2 và S3 Origin, thực hành xóa cache chủ động (Invalidations), tùy biến trang lỗi (Custom Error Pages), thêm Response Headers Policies và phân luồng đường dẫn với nhiều Cache Behaviors.
  * Thiết lập được cơ chế dự phòng tự động (Origin Group / Origin Failover) giúp tăng tính sẵn sàng cho ứng dụng khi Origin chính gặp sự cố.
  * Phân biệt được trường hợp sử dụng giữa Lambda@Edge và CloudFront Functions, đồng thời viết và triển khai thành công hàm Lambda@Edge gắn vào sự kiện của CloudFront.
  * Nắm được các loại log và chỉ số giám sát của CloudFront (Access Logs, Real-time Logs, Edge Function Logs và CloudTrail).
* Triển khai và vận hành máy trạm ảo với Amazon WorkSpaces:
  * Hiểu rõ vai trò của Amazon WorkSpaces trong việc cung cấp môi trường làm việc từ xa an toàn, linh hoạt trên hệ sinh thái Windows on AWS.
  * Thực hành chuẩn bị và triển khai thành công máy trạm ảo Amazon WorkSpaces, kiểm thử kết nối ổn định qua cả hai phương thức là trình duyệt (Browser) và phần mềm WorkSpaces Client.
