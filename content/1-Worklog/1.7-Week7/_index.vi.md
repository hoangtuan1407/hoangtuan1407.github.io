---
title: "Worklog Tuần 7"
date: 2026-11-02
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Hiểu và triển khai kiến trúc ứng dụng có khả năng tự động mở rộng linh hoạt, chịu tải cao bằng Amazon EC2 Auto Scaling Group kết hợp Elastic Load Balancing.
* Nắm vững dịch vụ giám sát tập trung Amazon CloudWatch (Metrics, Logs, Logs Insights, Alarms kết hợp SNS và Dashboards) để theo dõi sức khỏe hệ thống và ứng dụng.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu EC2 Auto Scaling Group và Elastic Load Balancing <br> - Thực hành chuẩn bị: Thiết lập hạ tầng mạng, khởi tạo EC2, RDS database, nạp dữ liệu và triển khai ứng dụng FCAJ Management | 02/11/2026 | 02/11/2026 | [EC2 Auto Scaling](https://000006.awsfcaj.com) |
| 3 | - Thực hành Auto Scaling & ELB: <br>&emsp; + Tạo Launch Template, Target Group và Load Balancer, sau đó kiểm thử hoạt động <br>&emsp; + Khởi tạo Auto Scaling Group gắn với Load Balancer | 03/11/2026 | 03/11/2026 | [EC2 Auto Scaling](https://000006.awsfcaj.com) |
| 4 | - Thực hành kiểm thử các giải pháp Scaling: <br>&emsp; + Kiểm thử Manual Scaling, Scheduled Scaling, Dynamic Scaling và đọc metrics của Predictive Scaling | 04/11/2026 | 04/11/2026 | [EC2 Auto Scaling](https://000006.awsfcaj.com) |
| 5 | - Tìm hiểu Amazon CloudWatch và triển khai 3 EC2 instance (Amazon Linux 2023) chạy workload mẫu + CloudWatch Agent qua CloudFormation <br> - Thực hành Metrics: Khám phá metrics, kết hợp Search expressions, Math expressions và Dynamic labels | 05/11/2026 | 05/11/2026 | [Amazon CloudWatch](https://000008.awsfcaj.com) |
| 6 | - Thực hành Logs, Alarms & Dashboards: <br>&emsp; + Đọc CloudWatch Logs, truy vấn bằng Logs Insights và chuyển dòng lỗi thành metric với Metric Filters <br>&emsp; + Tạo CloudWatch Alarm gửi email qua Amazon SNS, dựng CloudWatch Dashboard | 06/11/2026 | 06/11/2026 | [Amazon CloudWatch](https://000008.awsfcaj.com) |

### Kết quả đạt được tuần 7:

* Tự động mở rộng và cân bằng tải với EC2 Auto Scaling Group & ELB:
  * Hiểu rõ lợi ích cốt lõi của Auto Scaling Group (ASG) kết hợp Elastic Load Balancer: đảm bảo tính sẵn sàng cao (tự động thay thế instance lỗi), phân phối tải đồng đều và tối ưu chi phí theo lưu lượng thực tế.
  * Triển khai hoàn chỉnh kiến trúc ứng dụng FCAJ Management gồm Launch Template, Target Group, Load Balancer và Auto Scaling Group.
  * Thực hành và phân biệt thành công 4 cơ chế mở rộng: Manual Scaling (thủ công), Scheduled Scaling (theo lịch định sẵn), Dynamic Scaling (tự động theo ngưỡng tải) và cách đọc chỉ số của Predictive Scaling (dự báo).
* Giám sát hệ thống và cảnh báo tập trung với Amazon CloudWatch:
  * Biết cách triển khai CloudWatch Agent trên EC2 với IAM Role tuân thủ quyền tối thiểu.
  * Thành thạo làm việc với CloudWatch Metrics (sử dụng Search expressions, Math expressions và Dynamic labels để tổng hợp, trực quan hóa dữ liệu).
  * Khai thác hiệu quả CloudWatch Logs: quản lý Log Groups/Log Streams, truy vấn log nhanh bằng CloudWatch Logs Insights và tạo Metric Filters để trích xuất số lượng lỗi thành chỉ số theo dõi.
  * Cấu hình thành công CloudWatch Alarms gửi thông báo email tự động qua Amazon SNS khi lỗi tăng đột biến, đồng thời xây dựng CloudWatch Dashboard tổng quan.
