---
title: "Bản đề xuất"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

<div style="text-align: center; margin: 1.2rem 0 2rem 0;">
  <h2 style="font-size: 2rem; font-weight: 600; color: #232F3E; margin: 0 0 0.5rem 0; letter-spacing: 0.3px;">ProShop v2 — E-Commerce Platform on AWS</h2>
  <p style="font-size: 1.1rem; color: #546E7A; margin: 0; line-height: 1.5;">Giải pháp triển khai MERN Stack trên hạ tầng VPC Multi-AZ với EC2, SSM, S3 và SES</p>
</div>

### 1. Tóm tắt điều hành  
ProShop v2 là nền tảng thương mại điện tử xây dựng trên MERN Stack (MongoDB, Express.js, React 18, Node.js 18) gồm đầy đủ chức năng mua sắm, thanh toán PayPal và trang quản trị. Đề xuất này chuyển dịch hệ thống từ máy cá nhân lên AWS Cloud (ap-southeast-1) trên hạ tầng VPC Multi-AZ (10.0.0.0/16), sử dụng Amazon EC2 chạy ứng dụng, AWS SSM Session Manager để quản trị an toàn không mở cổng SSH 22, Amazon S3 lưu ảnh sản phẩm, Amazon SES gửi email xác nhận đơn hàng và IAM Role ProShop-EC2-Role để phân quyền. Toàn bộ kiến trúc tối ưu trong AWS Free Tier cho giai đoạn workshop và dễ dàng mở rộng thực tế.  

### 2. Tuyên bố vấn đề  
*Vấn đề hiện tại*  
Ứng dụng hiện chỉ chạy cục bộ (localhost), chưa truy cập được qua Internet 24/7; ảnh sản phẩm lưu trên ổ đĩa server dễ mất dữ liệu khi mở rộng; hệ thống chưa có email xác nhận đơn hàng tự động và chưa có hạ tầng mạng, bảo mật chuẩn AWS.  

*Giải pháp*  
Triển khai ProShop v2 lên Amazon EC2 (Ubuntu, Node.js, Nginx, PM2) trong VPC Multi-AZ (10.0.0.0/16) chỉ mở cổng 80 và 443. Gắn IAM Role ProShop-EC2-Role cho EC2 để quản trị qua AWS SSM Session Manager (không cần cổng SSH 22), tải ảnh sản phẩm trực tiếp lên Amazon S3, gửi email đơn hàng qua Amazon SES và kết nối cơ sở dữ liệu MongoDB Atlas qua TLS.  

*Lợi ích và hoàn vốn đầu tư (ROI)*  
Tách biệt hoàn toàn tầng xử lý (EC2), lưu trữ ảnh (S3 với độ bền 99,999999999%) và gửi email (SES); loại bỏ rủi ro lộ cổng SSH 22 và khóa cứng; sẵn sàng mở rộng Multi-AZ. Chi phí vận hành trong 12 tháng đầu là $0.00/tháng nhờ AWS Free Tier (sau Free Tier khoảng $12.36/tháng), không tốn chi phí phần cứng.  

### 3. Kiến trúc giải pháp  
Hệ thống triển khai trên AWS Cloud được minh họa qua 3 sơ đồ: kiến trúc tổng thể, mạng VPC Multi-AZ và phân quyền IAM Role kết hợp AWS SSM.  

![ProShop v2 - AWS System Architecture](/images/2-Proposal/system_architecture.jpg)

![ProShop v2 - VPC Multi-AZ Network Architecture](/images/2-Proposal/vpc_multi_az_network.jpg)

![ProShop v2 - IAM Role & AWS SSM Access](/images/2-Proposal/iam_ssm_access.jpg)

*Dịch vụ AWS sử dụng*  
- Amazon VPC & Internet Gateway: Mạng Multi-AZ 10.0.0.0/16 trên ap-southeast-1a và ap-southeast-1b gồm 2 Public Subnet (10.0.1.0/24, 10.0.2.0/24), 2 Private Subnet dự phòng (10.0.11.0/24, 10.0.12.0/24), Public Route Table (0.0.0.0/0 -> IGW) và Security Group chỉ mở cổng 80, 443.  
- Amazon EC2: Máy chủ Ubuntu t3.micro trong Public Subnet 1 chạy ứng dụng ProShop (React + Node.js, Nginx Reverse Proxy, PM2).  
- AWS SSM Session Manager: Cho phép Admin quản trị máy chủ EC2 an toàn không cần mở cổng SSH 22.  
- AWS IAM: IAM Role ProShop-EC2-Role gắn vào EC2 với 3 quyền tối thiểu: SSM Access, S3 Upload và SES Send Email.  
- Amazon S3: Lưu trữ tập trung và phân phối ảnh sản phẩm qua HTTPS công khai.  
- Amazon SES: Tự động gửi email xác nhận đơn hàng đến hộp thư khách hàng.  
- AWS Budgets & CloudWatch: Giám sát tài nguyên EC2 và cảnh báo chi phí tự động.  

*Thiết kế thành phần*  
- Tầng mạng: VPC Multi-AZ tách rõ Public và Private Subnet; AZ2 (10.0.2.0/24) sẵn sàng cho mở rộng dự phòng.  
- Tầng ứng dụng: Nginx nhận lưu lượng cổng 80/443 và chuyển tiếp vào Node.js/Express quản lý bởi PM2.  
- Tầng quản trị & bảo mật: Admin truy cập qua AWS SSM Session Manager; EC2 dùng ProShop-EC2-Role gọi S3/SES không lưu Access Key cứng.  
- Tầng lưu trữ & dữ liệu: Ảnh sản phẩm lưu trên Amazon S3 (chỉ mở đọc công khai); dữ liệu đơn hàng, sản phẩm lưu trên MongoDB Atlas qua TLS.  
- Tầng thông báo: Gửi email HTML xác nhận đơn hàng qua Amazon SES, cô lập lỗi bằng try/catch để không gián đoạn quá trình đặt hàng.  

### 4. Triển khai kỹ thuật  
*Các giai đoạn triển khai*  
1. Khởi tạo hạ tầng AWS: Tạo VPC Multi-AZ (10.0.0.0/16), 4 subnet, IGW, Route Table, Security Group (80, 443), IAM Role ProShop-EC2-Role, S3 Bucket, SES Identity và AWS Budgets.  
2. Tích hợp S3 & SES vào Backend: Chuyển upload ảnh sang Amazon S3, bổ sung chức năng gửi email đơn hàng qua Amazon SES và cấu hình cookie linh hoạt.  
3. Triển khai lên EC2: Khởi tạo EC2 Ubuntu gắn ProShop-EC2-Role, truy cập qua SSM Session Manager, cài đặt Node.js, PM2, Nginx, tạo 2 GB Swap và cấu hình kết nối MongoDB Atlas.  
4. Kiểm thử & nghiệm thu: Kiểm thử truy cập SSM, upload ảnh S3, đặt hàng nhận email SES và rà soát bảo mật.  

*Yêu cầu kỹ thuật*  
- Hạ tầng AWS: VPC 10.0.0.0/16, Ubuntu LTS cài sẵn SSM Agent, ProShop-EC2-Role và đóng cổng SSH 22.  
- Ứng dụng: Node.js 18, Express, React 18, Multer giới hạn ảnh 5 MB và AWS SDK kết nối S3/SES.  

### 5. Lộ trình & Mốc triển khai  
- *Giai đoạn 1 — Học nền tảng AWS (Tuần 1 – Tuần 7)*: Hoàn thành trọn bộ 16 bài học *Explore AWS Services* (Account, Budgets, Support, IAM, IAM Role, Cloud9, VPC, EC2, AWS CLI, Lightsail, S3, RDS, Auto Scaling, CloudWatch, Route 53, Highly Available Web App).  
- *Giai đoạn 2 — Chuẩn bị & Tích hợp dự án (Tuần 8 – Tuần 9)*: Chốt đề tài nhóm 5 thành viên, vẽ kiến trúc/ERD, tích hợp S3 & SES vào backend, hoàn thiện giao diện 30 sản phẩm và đẩy code lên GitHub Phuc0705/ProShop-v2.  
- *Giai đoạn 3 — Triển khai Live & Kiểm thử E2E (Tuần 10)*: Dựng hạ tầng AWS (ap-southeast-1), triển khai live trên EC2 ([http://13.215.67.95/](http://13.215.67.95/)), di chuyển 30/30 ảnh lên S3 và kiểm thử nhận email SES thật.  
- *Giai đoạn 4 — Hoàn thiện, Bảo vệ & Dọn dẹp (Tuần 11 – Tuần 12, dự kiến)*: Quay video demo, theo dõi vận hành/chi phí, tổng duyệt bảo vệ đồ án cuối khóa và dọn dẹp tài nguyên sau khi chấm điểm.  

### 6. Ước tính ngân sách  
Chi phí được đối chiếu theo đơn giá Region ap-southeast-1 (Singapore) trên [AWS Pricing Calculator](https://calculator.aws/), giả định chạy 24/7 (730 giờ/tháng):  

*Chi phí hạ tầng*  
- Amazon EC2 (1 × t3.micro, 730 giờ/tháng): $0.00 trong Free Tier *(750 giờ miễn phí)* — sau Free Tier: ~$9.64/tháng.  
- Amazon EBS (20 GB gp3): $0.00 trong Free Tier *(30 GB miễn phí)* — sau Free Tier: ~$1.92/tháng.  
- Amazon S3 (Standard, < 5 GB ảnh sản phẩm): $0.00 trong Free Tier — sau Free Tier: ~$0.30/tháng.  
- Amazon SES (< 3.000 email/tháng): $0.00 trong Free Tier — sau Free Tier: ~$0.50/tháng.  
- IAM / VPC / Security Group / SSM Session Manager / AWS Budgets: $0.00.  
- MongoDB Atlas (M0 Shared Cluster, 512 MB): $0.00 trọn đời.  

*Tổng*: $0.00/tháng trong 12 tháng AWS Free Tier; khoảng $12.36/tháng (~$148.32/năm) sau Free Tier.  

### 7. Đánh giá rủi ro  
*Ma trận rủi ro*  
- Amazon SES ở chế độ Sandbox (chỉ gửi email đã xác minh): Ảnh hưởng cao, xác suất cao.  
- Lỗi kết nối SSM do thiếu quyền hoặc outbound HTTPS: Ảnh hưởng cao, xác suất trung bình.  
- EC2 thiếu RAM khi build React (1 GB RAM) hoặc lỗi kết nối MongoDB Atlas do đổi IP: Ảnh hưởng trung bình, xác suất trung bình.  
- Vượt ngân sách Free Tier hoặc cấu hình sai quyền ghi S3: Ảnh hưởng cao, xác suất thấp.  

*Chiến lược giảm thiểu*  
- Xác minh sẵn email demo trên SES; gắn policy AmazonSSMManagedInstanceCore vào ProShop-EC2-Role.  
- Tạo 2 GB Swap trên EC2, cấp Elastic IP để whitelist cố định trên MongoDB Atlas và giới hạn ảnh upload 5 MB.  
- Chặn quyền ghi công khai trên S3, đóng cổng SSH 22 và bật AWS Budgets Alert cảnh báo vượt $1.00.  

*Kế hoạch dự phòng*  
- Lỗi gửi email SES được bắt riêng trong try/catch để đơn hàng vẫn lưu bình thường trên MongoDB Atlas.  
- Khi AZ1 gặp sự cố, triển khai nhanh EC2 sang Public Subnet 2 (10.0.2.0/24) tại AZ2 đã chuẩn bị sẵn.  
- Build sẵn frontend ở máy cục bộ nếu EC2 thiếu RAM và lưu sẵn script/cấu hình Nginx để khôi phục nhanh.  

### 8. Kết quả kỳ vọng  
*Cải tiến kỹ thuật*: Vận hành ProShop v2 ổn định trên AWS VPC Multi-AZ (10.0.0.0/16), bảo mật không mở cổng SSH 22 nhờ AWS SSM Session Manager và ProShop-EC2-Role, tối ưu lưu trữ ảnh qua S3 và tự động hóa email đơn hàng qua SES.  
*Giá trị dài hạn*: Sẵn sàng mở rộng sang giai đoạn tiếp theo với Application Load Balancer, Auto Scaling Group trên AZ2, cơ sở dữ liệu trong Private Tier, CloudFront CDN và CI/CD.
