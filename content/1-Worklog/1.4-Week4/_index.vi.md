---
title: "Worklog Tuần 4"
date: 2026-10-12
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Hiểu và thực hành cơ chế cấp quyền an toàn cho máy chủ ảo bằng IAM Roles for EC2 (Instance Profile) thay vì lưu trực tiếp Access Key trên instance.
* Làm quen và sử dụng thành thạo môi trường dòng lệnh trực tiếp trên trình duyệt với AWS CloudShell để thao tác với AWS CLI.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu khái niệm IAM Role và Instance Profile cho Amazon EC2 <br> - Phân biệt ưu điểm bảo mật khi dùng IAM Role so với Access Key cố định | 12/10/2026 | 12/10/2026 | [IAM Roles for EC2](https://000048.awsfcaj.com) |
| 3 | - Thực hành: Tạo IAM Role với quyền phù hợp (ví dụ truy cập S3/EC2) và gắn (attach) vào EC2 Instance <br> - Kiểm thử khả năng truy cập tài nguyên AWS từ bên trong EC2 thông qua IAM Role | 13/10/2026 | 13/10/2026 | [IAM Roles for EC2](https://000048.awsfcaj.com) |
| 4 | - Thực hành: Thay đổi/gỡ bỏ IAM Role trên EC2 đang chạy và kiểm tra tính hiệu lực tức thời | 14/10/2026 | 14/10/2026 | [IAM Roles for EC2](https://000048.awsfcaj.com) |
| 5 | - Tìm hiểu AWS CloudShell (môi trường shell tích hợp sẵn AWS CLI, SDK và 1 GB lưu trữ) <br> - Thực hành: Khởi tạo môi trường CloudShell và thực hành các lệnh Linux cơ bản | 15/10/2026 | 15/10/2026 | [AWS CloudShell](https://000049.awsfcaj.com) |
| 6 | - Thực hành: Sử dụng AWS CLI trực tiếp trên CloudShell để kiểm tra, quản lý tài nguyên AWS | 16/10/2026 | 16/10/2026 | [AWS CloudShell](https://000049.awsfcaj.com) |

### Kết quả đạt được tuần 4:

* Nắm vững cơ chế hoạt động của Instance Profile và thực hành thành công việc gán IAM Role cho EC2 để cấp quyền tạm thời, tuân thủ nguyên tắc bảo mật không lưu thông tin xác thực cứng trên máy chủ.
* Biết cách khởi tạo và làm việc hiệu quả trên AWS CloudShell ngay trên trình duyệt mà không cần cài đặt hay cấu hình phức tạp ở máy cá nhân.
* Thực hành thành thạo các lệnh cơ bản và thao tác AWS CLI trực tiếp trên CloudShell để tương tác nhanh với các dịch vụ AWS.
