---
title: "Worklog Tuần 12"
date: 2026-12-07
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12:

* Tìm hiểu và thực hành triển khai, quản trị dịch vụ thư mục doanh nghiệp trên nền tảng đám mây với AWS Managed Directory Service (AWS Managed AD) cho hệ sinh thái Windows on AWS.
* Làm chủ công cụ AWS Service Screener để rà soát tự động cấu hình tài khoản AWS theo 5 trụ cột của AWS Well-Architected Framework và tích hợp kết quả lên AWS Well-Architected Tool.
* Hoàn thiện toàn bộ nhật ký thực tập 12 tuần và tổng kết quá trình học tập các dịch vụ cốt lõi của AWS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu dịch vụ AWS Managed Directory Service (AWS Managed AD) và bài toán chuyển đổi Windows Server Active Directory lên AWS <br> - Thực hành chuẩn bị: Triển khai AWS Managed Directory Service và khởi tạo các máy chủ Windows EC2 | 07/12/2026 | 07/12/2026 | [AWS Managed AD](https://000095.awsfcaj.com) |
| 3 | - Thực hành cấu hình & kiểm thử Managed AD: <br>&emsp; + Cấu hình máy chủ EC2 (đổi tên máy tính, join domain AWS Managed AD) <br>&emsp; + Kiểm thử khả năng giao tiếp và xác thực giữa các máy chủ (Testing Servers Communication) | 08/12/2026 | 08/12/2026 | [AWS Managed AD](https://000095.awsfcaj.com) |
| 4 | - Tìm hiểu AWS Service Screener (service-screener-v2) và 5 trụ cột của AWS Well-Architected Framework (Security, Reliability, Operational Excellence, Performance Efficiency, Cost Optimization) <br> - Thực hành: Cài đặt Service Screener trên AWS CloudShell (Region Singapore ap-southeast-1), tạo tài nguyên demo và chạy quét (Run a scan) | 09/12/2026 | 09/12/2026 | [AWS Service Screener](https://000101.awsfcaj.com) |
| 5 | - Thực hành phân tích báo cáo & tích hợp: <br>&emsp; + Tải về và đọc báo cáo HTML chi tiết từ Service Screener <br>&emsp; + Đẩy và tích hợp kết quả đánh giá trực tiếp vào AWS Well-Architected Tool <br>&emsp; + Tìm hiểu xử lý lỗi (Troubleshooting & Best Practices) | 10/12/2026 | 10/12/2026 | [AWS Service Screener](https://000101.awsfcaj.com) |
| 6 | - Rà soát lại toàn bộ tài nguyên trên tài khoản AWS để đảm bảo không còn tài nguyên phát sinh chi phí | 11/12/2026 | 11/12/2026 | |

### Kết quả đạt được tuần 12:

* Triển khai và quản trị AWS Managed Directory Service (Managed AD):
  * Hiểu rõ cách AWS Directory Service thay thế và đơn giản hóa việc vận hành Windows Server Active Directory truyền thống khi doanh nghiệp chuyển dịch hạ tầng lên AWS.
  * Triển khai thành công AWS Managed AD cùng các máy chủ Windows EC2, thực hiện cấu hình hệ thống, join domain và kiểm thử giao tiếp giữa các máy chủ hoạt động ổn định.
* Đánh giá kiến trúc tự động với AWS Service Screener & Well-Architected Tool:
  * Nắm vững cơ chế hoạt động an toàn của AWS Service Screener (chạy trực tiếp trên AWS CloudShell, chỉ gọi các API dạng read-only như describe, get, list nên không làm thay đổi tài nguyên hiện có).
  * Cài đặt, chạy quét thành công và biết cách đọc, phân tích báo cáo HTML tổng hợp các khuyến nghị tối ưu hóa theo 5 trụ cột của AWS Well-Architected Framework (Bảo mật, Độ tin cậy, Vận hành xuất sắc, Hiệu năng và Tối ưu chi phí).
  * Tích hợp thành công kết quả quét vào AWS Well-Architected Tool để theo dõi và cải thiện kiến trúc hệ thống một cách bài bản.
