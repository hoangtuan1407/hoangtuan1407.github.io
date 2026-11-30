---
title: "Worklog Tuần 8"
date: 2026-11-09
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Hiểu kiến trúc phân giải tên miền lai (Hybrid DNS) và thực hành tích hợp giữa hệ thống DNS on-premises với Amazon Route 53 Resolver.
* Nắm vững cơ chế hoạt động, cấu hình và thành thạo sử dụng AWS CLI để quản trị, khởi tạo tài nguyên AWS trực tiếp bằng dòng lệnh (S3, SNS, IAM, VPC, EC2).

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Amazon Route 53 và Route 53 Resolver (Outbound Endpoints, Inbound Endpoints, Resolver Rules) <br> - Thực hành chuẩn bị: Tạo Key Pair, khởi tạo hạ tầng qua CloudFormation Template, cấu hình Security Group, kết nối RDGW và triển khai Microsoft AD | 09/11/2026 | 09/11/2026 | [Route 53 Hybrid DNS](https://000010.awsfcaj.com) |
| 3 | - Thực hành cấu hình Hybrid DNS: <br>&emsp; + Tạo Route 53 Outbound Endpoint, thiết lập Route 53 Resolver Rules và tạo Route 53 Inbound Endpoints <br>&emsp; + Kiểm thử kết quả phân giải DNS hai chiều | 10/11/2026 | 10/11/2026 | [Route 53 Hybrid DNS](https://000010.awsfcaj.com) |
| 4 | - Tìm hiểu AWS CLI: các môi trường hỗ trợ, quản lý Profile (--profile, AWS_PROFILE), Credentials, Default Region và Output Format (json, yaml, text, table) <br> - Thực hành: Cài đặt AWS CLI, cấu hình aws configure và kiểm tra tài nguyên AWS qua dòng lệnh | 11/11/2026 | 11/11/2026 | [AWS CLI](https://000011.awsfcaj.com) |
| 5 | - Thực hành AWS CLI với các dịch vụ cốt lõi: <br>&emsp; + Thao tác với Amazon S3 (quản lý bucket, đồng bộ và tải dữ liệu) <br>&emsp; + Thao tác với Amazon SNS và quản trị tài nguyên AWS IAM bằng dòng lệnh | 12/11/2026 | 12/11/2026 | [AWS CLI](https://000011.awsfcaj.com) |
| 6 | - Thực hành AWS CLI với Networking & Compute: <br>&emsp; + Tạo hạ tầng mạng (VPC, Subnet, Internet Gateway, Route Table) và khởi tạo EC2 instance hoàn toàn bằng AWS CLI <br>&emsp; + Thực hành xử lý lỗi (Troubleshooting) | 13/11/2026 | 13/11/2026 | [AWS CLI](https://000011.awsfcaj.com) |

### Kết quả đạt được tuần 8:

* Thiết lập và vận hành kiến trúc Hybrid DNS với Amazon Route 53 Resolver:
  * Hiểu rõ cách hoạt động và vai trò của 3 thành phần cốt lõi trong Route 53 Resolver: Outbound Endpoints (gửi truy vấn DNS từ AWS về on-premises), Inbound Endpoints (tiếp nhận truy vấn DNS từ on-premises sang AWS) và Resolver Rules (định tuyến chuyển tiếp truy vấn theo tên miền).
  * Triển khai hoàn chỉnh môi trường thực hành qua CloudFormation, kết nối RDGW, cấu hình Microsoft AD và kiểm thử thành công quá trình phân giải tên miền hai chiều giữa hệ thống DNS on-premises mô phỏng và AWS.
* Thành thạo quản trị và triển khai tài nguyên bằng AWS CLI:
  * Hiểu rõ cấu trúc quản lý cấu hình của AWS CLI (file config và credentials, cơ chế dùng nhiều named profiles, lựa chọn Region tối ưu độ trễ/chi phí và tùy biến định dạng đầu ra json, yaml, text, table).
  * Cài đặt, cấu hình thành công aws configure và sử dụng thành thạo dòng lệnh để kiểm tra, quản lý trực tiếp các dịch vụ Amazon S3, Amazon SNS và AWS IAM.
  * Tự tay khởi tạo hoàn chỉnh một hạ tầng mạng (VPC, Subnet, Internet Gateway, Route Table) và triển khai Amazon EC2 hoàn toàn qua câu lệnh AWS CLI, biết cách xử lý lỗi (Troubleshooting).
