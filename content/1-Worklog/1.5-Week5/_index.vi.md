---
title: "Worklog Tuần 5"
date: 2026-10-19
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Nắm vững dịch vụ lưu trữ đối tượng Amazon S3, thực hành triển khai website tĩnh kết hợp Amazon CloudFront và quản lý vòng đời/đồng bộ dữ liệu.
* Hiểu kiến trúc cơ sở dữ liệu quan hệ được quản lý Amazon RDS, thực hành khởi tạo DB instance trong VPC, kết nối với ứng dụng trên EC2 và sao lưu/khôi phục dữ liệu.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Amazon S3 (Object Storage, độ bền 11 số 9, các use case phổ biến) <br> - Thực hành: Tạo S3 Bucket, tải dữ liệu lên, bật Static Website Hosting, cấu hình Public Access Block / Public Objects và kiểm thử website | 19/10/2026 | 19/10/2026 | [Amazon S3](https://000057.awsfcaj.com) |
| 3 | - Thực hành S3 nâng cao: <br>&emsp; + Tăng tốc và bảo mật website tĩnh với Amazon CloudFront (chặn toàn bộ public access trực tiếp vào S3) <br>&emsp; + Bật Bucket Versioning, di chuyển object và cấu hình Replication đa Region | 20/10/2026 | 20/10/2026 | [Amazon S3](https://000057.awsfcaj.com) |
| 4 | - Tìm hiểu Amazon RDS: các DB Engine hỗ trợ, Storage Options (gp3/io1), Multi-AZ, Read Replicas, bảo mật và cơ chế Backup/Recovery <br> - Thực hành chuẩn bị: Tạo VPC, Security Group và DB Subnet Group | 21/10/2026 | 21/10/2026 | [Amazon RDS](https://000005.awsfcaj.com) |
| 5 | - Thực hành RDS: <br>&emsp; + Tạo RDS Database Instance trong DB Subnet Group <br>&emsp; + Khởi tạo EC2 Instance và triển khai ứng dụng kết nối tới RDS | 22/10/2026 | 22/10/2026 | [Amazon RDS](https://000005.awsfcaj.com) |
| 6 | - Thực hành vận hành RDS: Thực hiện Backup & Restore (tạo Manual Snapshot và khôi phục dữ liệu) | 23/10/2026 | 23/10/2026 | [Amazon RDS](https://000005.awsfcaj.com) |

### Kết quả đạt được tuần 5:

* Lưu trữ đối tượng và hosting website tĩnh với Amazon S3:
  * Nắm rõ kiến trúc và đặc tính của Amazon S3 (độ bền 99.999999999%, khả năng mở rộng linh hoạt), tạo thành công S3 Bucket và cấu hình Static Website Hosting.
  * Biết cách kiểm soát quyền truy cập công khai (Public Access Block, Bucket Policy) và kết hợp Amazon CloudFront để phân phối nội dung toàn cầu trong khi vẫn giữ S3 Bucket ở trạng thái riêng tư (block all public access).
  * Thực hành thành công Bucket Versioning (quản lý phiên bản đối tượng), di chuyển dữ liệu và cấu hình Cross-Region Replication để sao chép tự động dữ liệu sang Region khác.
* Triển khai và quản trị cơ sở dữ liệu với Amazon RDS:
  * Hiểu rõ vai trò của Amazon RDS cho các workload OLTP, phân biệt được các DB Engine được hỗ trợ (Aurora, MySQL, PostgreSQL, MariaDB, Oracle, SQL Server), các loại lưu trữ (General Purpose SSD, Provisioned IOPS) và cơ chế sẵn sàng cao (Multi-AZ, Read Replicas).
  * Thiết lập hoàn chỉnh hạ tầng mạng cô lập cho database gồm VPC, Security Group và DB Subnet Group, sau đó khởi tạo thành công RDS DB Instance.
  * Triển khai ứng dụng trên Amazon EC2 kết nối ổn định tới RDS, thực hành thành công quy trình Backup & Restore (tạo snapshot và khôi phục DB).
