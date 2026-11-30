---
title: "Worklog Tuần 6"
date: 2026-10-26
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Hiểu mô hình điện toán đơn giản với chi phí cố định và thực hành triển khai, vận hành ứng dụng web trên Amazon Lightsail.
* Nắm vững quy trình đóng gói, đẩy Docker image và triển khai ứng dụng dạng container không cần quản trị máy chủ hay cluster bằng Amazon Lightsail Containers kết hợp AWS CloudShell.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Amazon Lightsail (gói tài nguyên cố định, OS/Application Blueprint, Managed Database) <br> - Thực hành: Tạo Lightsail managed MySQL database và triển khai blog WordPress (Ubuntu 24.04 OS blueprint, launch script, gắn Static IP và cấu hình WordPress) | 26/10/2026 | 26/10/2026 | [Amazon Lightsail](https://000045.awsfcaj.com) |
| 3 | - Thực hành Lightsail: <br>&emsp; + Triển khai cửa hàng trực tuyến PrestaShop bằng application blueprint có sẵn, gắn Static IP và thiết lập domain <br>&emsp; + Bảo mật các ứng dụng bằng quy tắc tường lửa (firewall rules) | 27/10/2026 | 27/10/2026 | [Amazon Lightsail](https://000045.awsfcaj.com) |
| 4 | - Thực hành vận hành Lightsail: <br>&emsp; + Tạo Snapshots sao lưu dữ liệu và nâng cấp/di chuyển WordPress sang instance cấu hình lớn hơn từ snapshot mà không mất dữ liệu <br>&emsp; + Tạo cảnh báo CPU (CPU Alarm) | 28/10/2026 | 28/10/2026 | [Amazon Lightsail](https://000045.awsfcaj.com) |
| 5 | - Tìm hiểu Amazon Lightsail Containers (cơ chế power, scale, load balancer tích hợp sẵn HTTPS public domain) <br> - Thực hành: Tạo Container Service tại Region Singapore và triển khai public image (nginx từ Docker Hub) | 29/10/2026 | 29/10/2026 | [Lightsail Containers](https://000046.awsfcaj.com) |
| 6 | - Thực hành Lightsail Containers: <br>&emsp; + Sử dụng AWS CloudShell (tích hợp sẵn Docker & AWS CLI) để build custom Docker image và push lên container service <br>&emsp; + Deploy image mới (phiên bản 2), kiểm thử truy cập qua HTTPS | 30/10/2026 | 30/10/2026 | [Lightsail Containers](https://000046.awsfcaj.com) |

### Kết quả đạt được tuần 6:

* Triển khai và vận hành ứng dụng nhanh với Amazon Lightsail:
  * Hiểu rõ lợi ích của Amazon Lightsail cho các website và ứng dụng quy mô vừa/nhỏ: đóng gói sẵn máy chủ ảo, SSD, băng thông, IPv4 và DNS với mức phí cố định hàng tháng mà không cần tự thiết kế VPC, Security Group hay EBS phức tạp.
  * Triển khai thành công hai ứng dụng thực tế: WordPress (kết nối với Lightsail managed MySQL database qua OS blueprint) và PrestaShop (qua application blueprint), gắn Static IP và thiết lập tên miền hoàn chỉnh.
  * Thành thạo các tác vụ vận hành thiết yếu: thiết lập firewall rules để bảo mật, tạo Snapshots, mở rộng cấu hình (migrate sang instance lớn hơn từ snapshot mà không mất dữ liệu) và cấu hình CPU Alarm.
* Triển khai ứng dụng Container với Amazon Lightsail Containers:
  * Nắm rõ cơ chế hoạt động của Lightsail Container Service (chọn power và scale, tự động chạy container sau load balancer với tên miền HTTPS công khai mà không cần tự quản trị cluster).
  * Thực hành thành công quy trình triển khai container đầy đủ: khởi tạo container service, chạy public image nginx (version 1), sau đó dùng AWS CloudShell để build custom Docker image, push lên dịch vụ và cập nhật lên phiên bản mới (version 2) một cách nhanh chóng, an toàn.
