---
title: "Worklog Tuần 10"
date: 2026-11-23
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Đi sâu vào kiến trúc mạng quy mô doanh nghiệp trên AWS thông qua bài lab AWS Networking and Content Delivery (VPC, Transit Gateway, Site-to-Site VPN, Route 53 Internal Hosted Zones, VPC Endpoints, VPC Peering và Network Manager).
* Nắm vững và thực hành mô hình phân phối nội dung tĩnh an toàn, tốc độ cao bằng Amazon CloudFront kết hợp S3 Bucket Origin theo chuẩn AWS Well-Architected Framework.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu chuyên sâu về hạ tầng mạng AWS (Region, AZ, Edge Locations, VPC, Subnet, Route Table, ENI, EIP, SG, NACL, Direct Connect, NLB) <br> - Thực hành: Triển khai VPC, thiết lập Cisco CSR Agreement và thực hành VPC Components Deep Dive | 23/11/2026 | 23/11/2026 | [AWS Networking](https://000092.awsfcaj.com) |
| 3 | - Thực hành Transit Gateway & VPN: Triển khai Datacenter Router, Transit Gateway, truy cập Cisco CSR qua Cloud9, thiết lập Site-to-Site VPN và cấu hình ECMP Paths <br> - Thực hành DNS: Triển khai và kiểm thử Route 53 DNS Endpoints & Internal Hosted Zones | 24/11/2026 | 24/11/2026 | [AWS Networking](https://000092.awsfcaj.com) |
| 4 | - Thực hành kết nối riêng tư & Quản trị mạng: <br>&emsp; + Triển khai và kiểm thử VPC Endpoints (Gateway/Interface) và VPC Endpoint Services <br>&emsp; + Thiết lập VPC Peering (Request, Routing, Testing) và cấu hình Transit Gateway Network Manager (Network Insights) | 25/11/2026 | 25/11/2026 | [AWS Networking](https://000092.awsfcaj.com) |
| 5 | - Tìm hiểu mô hình CloudFront with S3 Bucket Origin và lợi ích về hiệu năng, bảo mật <br> - Thực hành: Tạo S3 Bucket, tải file index.html lên và cấu hình Amazon CloudFront làm lớp phân phối nội dung | 26/11/2026 | 26/11/2026 | [CloudFront & S3](https://000094.awsfcaj.com) |
| 6 | - Thực hành: Kiểm thử truy cập website tĩnh qua CloudFront, đối chiếu các nguyên tắc bảo mật theo AWS Well-Architected Framework | 27/11/2026 | 27/11/2026 | [CloudFront & S3](https://000094.awsfcaj.com) |

### Kết quả đạt được tuần 10:

* Nắm vững và triển khai kiến trúc mạng nâng cao trên AWS (AWS Networking):
  * Hiểu sâu bản chất và vai trò của các thành phần mạng cốt lõi (CIDR, 5 IP dự trữ trong mỗi Subnet, ENI, EIP, IGW, NAT Gateway, Security Group, NACL, Network Load Balancer và AWS Direct Connect).
  * Thiết lập thành công mô hình kết nối mạng tập trung bằng AWS Transit Gateway kết hợp Site-to-Site VPN (sử dụng Cisco CSR Router và mở rộng băng thông với ECMP Paths).
  * Triển khai và kiểm thử hoàn chỉnh hệ thống phân giải tên miền nội bộ với Route 53 DNS Endpoints & Internal Hosted Zones.
  * Thực hành kết nối riêng tư không đi qua Internet bằng VPC Endpoints (Gateway & Interface), cung cấp dịch vụ riêng tư qua VPC Endpoint Services, liên thông trực tiếp giữa các VPC bằng VPC Peering và giám sát mạng tập trung với Transit Gateway Network Manager.
* Phân phối và bảo vệ nội dung tĩnh với Amazon CloudFront & S3:
  * Triển khai thành công website tĩnh lưu trữ trên Amazon S3 và phân phối toàn cầu qua Amazon CloudFront.
  * Hiểu cách kết hợp S3 Origin với CloudFront để giảm độ trễ cho người dùng cuối, tăng khả năng bảo mật cho tài nguyên lưu trữ và tuân thủ các tiêu chuẩn của AWS Well-Architected Framework.
