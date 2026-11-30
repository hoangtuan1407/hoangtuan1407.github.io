---
title: "Blog 3"
date: 2026-11-08
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

## AWS Cost Optimization – Làm thế nào để tiết kiệm chi phí trên AWS?

Link bài viết gốc: [Xem trên AWS Study Group (Facebook)](https://www.facebook.com/groups/awsstudygroupfcj/posts/2352451235519835)

Khi sử dụng AWS, có bao giờ mọi người thắc mắc tại sao ứng dụng không có nhiều người truy cập nhưng hóa đơn hàng tháng vẫn tăng?

Đôi khi nguyên nhân không nằm ở lượng người dùng mà đến từ việc quản lý tài nguyên chưa hợp lý, chẳng hạn như quên tắt EC2, sử dụng cấu hình máy chủ quá lớn hoặc lưu trữ những dữ liệu không còn cần thiết.

Trong bài viết này, mình muốn chia sẻ một số kiến thức tìm hiểu được về AWS Cost Optimization và cách áp dụng vào thực tế.

### FinOps và những nguyên nhân gây lãng phí

FinOps là phương pháp quản lý chi phí Cloud thông qua ba giai đoạn: Inform (phân tích), Optimize (tối ưu) và Operate (vận hành, cải tiến).

Một số nguyên nhân khiến AWS Bill tăng mà chúng ta dễ bỏ qua:

* EC2 và RDS chạy 24/7 dù không sử dụng.
* EBS Volume không còn gắn với EC2.
* NAT Gateway và chi phí truyền tải dữ liệu.
* Load Balancer không còn phục vụ ứng dụng.
* Snapshot và CloudWatch Logs lưu trữ quá lâu.
* Cấu hình tài nguyên lớn hơn nhu cầu thực tế.

Điều đáng chú ý là nhiều tài nguyên vẫn phát sinh chi phí ngay cả khi hệ thống không có người dùng.

### Làm thế nào để biết tiền đang được sử dụng vào đâu?

AWS cung cấp một số công cụ khá hữu ích để giải quyết vấn đề này:

* AWS Cost Explorer: Giúp phân tích chi phí theo từng dịch vụ, Region, Account hoặc dự án. Khi hóa đơn tăng bất thường, chúng ta có thể sử dụng Cost Explorer để xác định dịch vụ nào đang phát sinh nhiều chi phí nhất.
* AWS Budgets: Cho phép đặt ngân sách và gửi cảnh báo khi chi phí đạt hoặc vượt ngưỡng đã thiết lập. Ví dụ, nếu ngân sách mỗi tháng là 100 USD, chúng ta có thể đặt cảnh báo tại các mức 50%, 80% và 100%. Tuy nhiên, AWS Budgets không phải là giới hạn chi tiêu tuyệt đối — đặt ngân sách 100 USD không có nghĩa là AWS sẽ tự động ngừng tính phí khi đạt con số này.
* AWS Cost Anomaly Detection: Sử dụng Machine Learning để phát hiện những thay đổi bất thường trong chi phí. Chẳng hạn, một hệ thống thường tiêu tốn 5 USD/ngày nhưng đột nhiên tăng lên 30 USD/ngày sau khi cập nhật ứng dụng.

Cả ba công cụ đều phụ thuộc vào dữ liệu Billing nên cần lưu ý rằng thông tin chi phí không được cập nhật tức thời.

### Tối ưu tài nguyên với Compute Optimizer và Cost Optimization Hub

Giả sử một ứng dụng đang chạy trên EC2 với 8 vCPU và 32 GB RAM, nhưng trong phần lớn thời gian chỉ sử dụng một phần nhỏ tài nguyên. Việc duy trì cấu hình này có thể gây lãng phí khá nhiều.

AWS Compute Optimizer phân tích mức độ sử dụng tài nguyên và đưa ra đề xuất cấu hình phù hợp hơn. Quá trình này được gọi là Rightsizing. Tuy nhiên, không nên chỉ nhìn vào CPU trung bình để quyết định giảm cấu hình — chúng ta còn phải xem xét Memory, Network, Disk I/O và những thời điểm hệ thống có tải cao.

Một công cụ khác là AWS Cost Optimization Hub, giúp tập hợp và ưu tiên các đề xuất tiết kiệm như:

* Giảm kích thước tài nguyên.
* Dừng tài nguyên nhàn rỗi.
* Xóa tài nguyên không sử dụng.
* Nâng cấp Instance Generation.
* Sử dụng Savings Plans hoặc Reserved Instances.

Một điểm khá hay của Cost Optimization Hub là khả năng loại bỏ những khoản tiết kiệm bị trùng lặp. Ví dụ, nếu giảm cấu hình một EC2 có thể tiết kiệm 20 USD/tháng, trong khi loại bỏ chính EC2 đó có thể tiết kiệm 50 USD/tháng, thì tổng số tiền tiết kiệm không thể tính thành 70 USD.

### Một số phương pháp tiết kiệm chi phí AWS

*Compute*

* Sử dụng On-Demand khi nhu cầu chưa ổn định.
* Cân nhắc Savings Plans hoặc Reserved Instances khi nhu cầu sử dụng ổn định.
* Sử dụng Spot Instances cho các tác vụ có khả năng chịu gián đoạn.
* Tắt tài nguyên ngoài giờ làm việc.
* Nên tối ưu cấu hình và nhu cầu sử dụng trước khi lựa chọn các gói cam kết dài hạn.

*Storage*

* Sử dụng S3 Lifecycle.
* Lựa chọn Storage Class phù hợp.
* Kiểm tra EBS Volume và Snapshot không sử dụng.
* Thiết lập thời gian lưu giữ CloudWatch Logs.
* Không phải Storage Class có giá lưu trữ rẻ hơn thì tổng chi phí cũng thấp hơn, vì còn có phí truy xuất và thời gian lưu trữ tối thiểu.

*Networking*

* Kiểm tra chi phí NAT Gateway.
* Hạn chế truyền dữ liệu Cross-AZ và Cross-Region không cần thiết.
* Sử dụng Amazon CloudFront khi phù hợp.
* Sử dụng Gateway Endpoint cho S3 và DynamoDB.

Ngoài ra, việc sử dụng Cost Allocation Tags như Project, Owner, Environment và CostCenter cũng giúp xác định chi phí thuộc về dự án hoặc bộ phận nào.

### Tự động hóa việc tiết kiệm chi phí

Thay vì phải đăng nhập AWS Console mỗi ngày để kiểm tra và tắt tài nguyên, chúng ta có thể xây dựng một quy trình tự động.

Ví dụ, môi trường Development chỉ được sử dụng từ 8 giờ sáng đến 6 giờ chiều, từ thứ Hai đến thứ Sáu. Nếu để EC2 chạy liên tục, tài nguyên sẽ hoạt động 168 giờ mỗi tuần, trong khi nhu cầu thực tế chỉ khoảng 50 giờ.

Có thể sử dụng Amazon EventBridge Scheduler kết hợp với AWS Lambda để tự động bật và tắt EC2 theo lịch. AWS Step Functions sẽ hỗ trợ điều phối nếu quy trình có nhiều bước kiểm tra và xử lý.

Tuy nhiên, dừng EC2 không đồng nghĩa với việc toàn bộ chi phí liên quan sẽ biến mất. EBS, Snapshot và một số tài nguyên mạng vẫn có thể tiếp tục phát sinh phí.

### Phân tích sơ đồ Architecture

![Bọc HTTPS cho Backend EC2 bằng Amazon CloudFront Custom Origin](/images/3-BlogsPosted/blog3-cloudfront-https.jpg)

Trong sơ đồ đính kèm, mình chia hệ thống thành các nhóm chức năng chính:

* Cost Monitoring: Theo dõi và phân tích chi phí.
* Cost Optimization: Tìm kiếm cơ hội tiết kiệm.
* Automation Workflow: Điều phối và tự động hóa.
* AWS Resources: Các tài nguyên cần tối ưu.
* Governance & Observability: Quản lý quyền, giám sát và kiểm toán.

EventBridge Scheduler kích hoạt quy trình theo lịch, Step Functions điều phối các bước xử lý và Lambda thực hiện những hành động đã được cho phép. Amazon SNS được sử dụng để gửi thông báo, trong khi IAM, CloudWatch và CloudTrail hỗ trợ quản lý quyền truy cập, giám sát và theo dõi các thay đổi.

Đối với môi trường Production, việc thay đổi hoặc xóa tài nguyên cần được đánh giá và phê duyệt trước để tránh ảnh hưởng đến hệ thống đang hoạt động.

### Tổng kết

Qua chủ đề này, mình nhận thấy việc tiết kiệm chi phí AWS không nhất thiết phải bắt đầu bằng những thay đổi lớn. Đôi khi chỉ cần kiểm tra tài nguyên đang chạy, lựa chọn cấu hình phù hợp và thiết lập lịch hoạt động cũng có thể giảm được một phần chi phí không cần thiết.

Điều quan trọng là tiết kiệm đúng chỗ, chứ không phải đánh đổi hiệu suất, bảo mật hay tính ổn định của hệ thống để có một hóa đơn thấp hơn.

### Nguồn tham khảo

* [AWS Cost Optimization Hub](https://docs.aws.amazon.com/cost-management/latest/userguide/cost-optimization-hub.html)
* [AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
* [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
* [AWS Budget Actions](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-controls.html)
* [Cost Anomaly Detection](https://docs.aws.amazon.com/cost-management/latest/userguide/manage-ad.html)
* [AWS Compute Optimizer](https://aws.amazon.com/compute-optimizer/)
* [Savings Plans](https://docs.aws.amazon.com/savingsplans/latest/userguide/)
* [Instance Scheduler](https://docs.aws.amazon.com/solutions/latest/instance-scheduler-on-aws/solution-overview.html)
* [Cost Efficiency Metric](https://docs.aws.amazon.com/cost-management/latest/userguide/coh-cost-efficiency.html)
* [AWS Cost Optimization](https://docs.aws.amazon.com/whitepapers/latest/how-aws-pricing-works/aws-cost-optimization.html)
* [Cloud Financial Management](https://docs.aws.amazon.com/solutions/cloud-financial-management-on-aws/)
* [AWS Pricing Calculator](https://calculator.aws/)
* [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/)
