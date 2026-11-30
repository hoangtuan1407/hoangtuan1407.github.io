---
title: "Worklog Tuần 9"
date: 2026-11-16
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Nắm vững kiến trúc cơ sở dữ liệu NoSQL được quản lý hoàn toàn với Amazon DynamoDB và thực hành thao tác dữ liệu qua AWS Management Console, AWS CloudShell và Python (AWS SDK).
* Hiểu rõ dịch vụ bộ nhớ đệm in-memory Amazon ElastiCache (Redis), thực hành khởi tạo cluster ở cả hai chế độ (Cluster Mode Disabled/Enabled) và lập trình đọc/ghi dữ liệu bằng AWS SDK.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Amazon DynamoDB: Core Components, Primary Key, Secondary Index (GSI), Naming Rules & Data Types, Read Consistency và Read/Write Capacity Mode <br> - Thực hành trên Console: Tạo access key, tạo bảng, ghi/đọc/cập nhật/truy vấn dữ liệu, tạo và truy vấn Global Secondary Index (GSI) | 16/11/2026 | 16/11/2026 | [Amazon DynamoDB](https://000060.awsfcaj.com) |
| 3 | - Thực hành DynamoDB với CloudShell & Python SDK: <br>&emsp; + Thực hiện lại toàn bộ thao tác tạo bảng, CRUD và truy vấn GSI trên AWS CloudShell <br>&emsp; + Cấu hình AWS CLI và dùng Python (AWS SDK) để tạo bảng, nạp dữ liệu mẫu, thực hiện CRUD, Query, Scan và xóa bảng | 17/11/2026 | 17/11/2026 | [Amazon DynamoDB](https://000060.awsfcaj.com) |
| 4 | - Tìm hiểu Amazon ElastiCache - Redis và chuẩn bị môi trường (tạo AWS Access Key, cài đặt và cấu hình AWS CLI) <br> - Thực hành tạo Cluster: Tạo Subnet Group (Console & CLI), khởi tạo Redis Cluster ở chế độ Cluster Mode Disabled và Cluster Mode Enabled | 18/11/2026 | 18/11/2026 | [ElastiCache - Redis](https://000061.awsfcaj.com) |
| 5 | - Thực hành kết nối & phân quyền ElastiCache: <br>&emsp; + Cấp quyền truy cập vào cluster, kiểm tra user group <br>&emsp; + Kết nối tới cluster node ở cả chế độ Cluster Mode Disabled/Enabled và lấy thông tin Endpoints qua AWS CLI | 19/11/2026 | 19/11/2026 | [ElastiCache - Redis](https://000061.awsfcaj.com) |
| 6 | - Thực hành AWS SDK với ElastiCache: Kết nối và thao tác dữ liệu: Set/Get Strings, Set/Get Hash với nhiều phần tử, Publish/Subscribe (Pub/Sub) và đọc/ghi trên Stream | 20/11/2026 | 20/11/2026 | [ElastiCache - Redis](https://000061.awsfcaj.com) |

### Kết quả đạt được tuần 9:

* Làm chủ cơ sở dữ liệu NoSQL với Amazon DynamoDB:
  * Hiểu rõ các khái niệm cốt lõi của Amazon DynamoDB: Primary Key, Global Secondary Index (GSI), kiểu dữ liệu, quy tắc đặt tên, cơ chế Read Consistency và chế độ Read/Write Capacity Mode.
  * Thành thạo thao tác quản trị và truy vấn dữ liệu trên cả 3 môi trường: AWS Management Console, AWS CloudShell và lập trình bằng Python (AWS SDK).
  * Phân biệt và thực hành thành công sự khác nhau giữa Query (truy vấn tối ưu theo key/index) và Scan (quét toàn bộ bảng), đồng thời hoàn tất đầy đủ các thao tác CRUD và nạp dữ liệu mẫu.
* Triển khai và ứng dụng bộ nhớ đệm với Amazon ElastiCache (Redis):
  * Nắm vững quy trình khởi tạo hạ tầng cho Amazon ElastiCache - Redis (Subnet Group, phân quyền truy cập, lấy Endpoint qua AWS CLI) và phân biệt được hai chế độ triển khai Cluster Mode Disabled và Cluster Mode Enabled.
  * Kết nối và thao tác thành công với Redis Cluster thông qua AWS SDK cho nhiều cấu trúc dữ liệu và mô hình giao tiếp thực tế: Strings, Hash (nhiều phần tử), Publish/Subscribe (Pub/Sub) và Redis Stream.
