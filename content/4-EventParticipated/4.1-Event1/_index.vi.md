---
title: "Event 1"
date: 2026-10-02
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

## Bài thu hoạch “Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam”

* Thời gian tổ chức: 02/10/2026
* Địa điểm: Tầng 26, tòa nhà Bitexco Financial Tower, TP. Hồ Chí Minh
* Vai trò trong sự kiện: Người tham dự

### Mục Đích Của Sự Kiện

* Lắng nghe chia sẻ thực tế về hành trình xây dựng hạ tầng quy mô lớn tại Amazon và sự ra đời của AWS.
* Tìm hiểu văn hóa kỹ thuật, tư duy đo lường độ tin cậy và cách thiết kế hệ thống phân tán chịu lỗi.
* Định hướng vai trò của lập trình viên trong kỷ nguyên AI thông qua hình mẫu "Renaissance Developer".
* Kết nối và trao đổi trực tiếp giữa sinh viên, kỹ sư công nghệ với cộng đồng AWS Heroes và Community Builders tại Việt Nam.

### Danh Sách Diễn Giả

* Tiến sĩ Werner Vogels — CTO & Vice President, Amazon
* Cộng đồng AWS Heroes & AWS Community Builders tại Việt Nam

### Nội Dung Nổi Bật

#### Chuyện hậu trường của Amazon, DynamoDB và sự ra đời của AWS

* Quy mô tăng trưởng vượt ngưỡng: Hơn 22 năm trước khi mới gia nhập Amazon, Dr. Werner bất ngờ khi thấy hệ thống tăng trưởng gấp 10 lần mỗi năm và phần mềm thương mại không đáp ứng nổi, buộc đội ngũ phải tự xây dựng hạ tầng từ cơ sở dữ liệu, hệ thống nhắn tin đến CI/CD.
* Sự ra đời của DynamoDB: Sau sự cố sập cụm cơ sở dữ liệu quan hệ thương mại vào ngày mua sắm cao điểm 12/12 gây thiệt hại hàng triệu USD, nhóm phân tích phát hiện 70% truy vấn thực chất chỉ là tra cứu key-value (như giỏ hàng), 20% là bảng đơn không quan hệ và chỉ 10% thực sự cần quan hệ. Từ đó Dynamo và sau này là Amazon DynamoDB ra đời.
* Chuyển dịch mô hình kinh tế ngành IT với AWS: Xuất phát từ khó khăn của các startup tốn hàng triệu USD mua phần cứng khi mở rộng, AWS ra đời (bắt đầu từ S3 và EC2), chuyển từ hợp đồng trả trước dài hạn sang trả tiền theo mức sử dụng (pay-as-you-go).

#### Ba nguyên tắc trong văn hóa kỹ thuật Amazon

* Đo lường ở phân vị p99.9: Thay vì chỉ nhìn độ trễ trung vị (median), kỹ sư phải tối ưu ở p99.9 để bảo vệ trải nghiệm của nhóm khách hàng tương tác nhiều nhất.
* Loại bỏ điểm lỗi đơn (SPOF) & Game Days: Chủ động ngắt mạng toàn bộ một trung tâm dữ liệu để kiểm thử khả năng chịu lỗi; mọi bước chuyển đổi dự phòng (failover) còn cần con người can thiệp đều là điểm lỗi, và đồng bộ lại dữ liệu khi khôi phục cũng quan trọng không kém lúc failover.
* Đặt khách hàng làm trung tâm: Văn hóa kỹ thuật tập trung giải quyết bài toán thực tế cho khách hàng thay vì chỉ chạy theo tối ưu phần cứng nội bộ một cách cứng nhắc.

#### Hình mẫu "Renaissance Developer" trong kỷ nguyên AI

AI sẽ không làm nghề lập trình biến mất, nhưng đòi hỏi kỹ sư phải rèn luyện 5 phẩm chất:

* Học hỏi trọn đời (Curiosity): Công nghệ và công cụ thay đổi liên tục (từ Pascal, COBOL đến Rust; từ vi đến VS Code, Cursor, Kiro), nên giữ thói quen học cái mới là điều bắt buộc.
* Tư duy hệ thống (System Thinking): Luôn nhìn bức tranh tổng thể về cách các thành phần tương tác với nhau thay vì chỉ tập trung vào một module nhỏ.
* Tinh thần làm chủ (Ownership): Khi dùng AI hỗ trợ viết code, trách nhiệm về lỗi và bảo mật vẫn thuộc về kỹ sư, không thể đổ lỗi cho công cụ.
* Kiến thức đa lĩnh vực (Polymath — Kỹ sư chữ T): Sâu ở một chuyên môn chính nhưng đủ rộng về giao diện và nghiệp vụ để phối hợp hiệu quả trong nhóm nhỏ Two-Pizza Teams (10–12 người).
* Kỹ năng giao tiếp và viết lách (Communication): Kỹ năng hay bị đánh giá thấp nhất; viết tài liệu giúp rèn tư duy mạch lạc và giúp giải thích rõ bài toán chi phí — độ sẵn sàng (99.99% cho luồng cốt lõi như giỏ hàng, thanh toán so với luồng phụ như danh sách bán chạy).

#### Ứng dụng AI thực tế, Prototyping và Quản trị rủi ro

* AI chỉ là một công cụ trong hộp đồ nghề: Không phải bài toán nào cũng cần LLM lớn đắt đỏ; nhiều trường hợp dịch vụ chuyên biệt như Amazon Rekognition hoặc mô hình nhỏ (Qwen, DeepSeek) lại hiệu quả và kinh tế hơn. Với AI Agent, bảo mật sẽ dựa nhiều vào Automated Reasoning và Formal Verification.
* Kết hợp Working Backwards với Prototype nhanh: Nhờ AI rút ngắn thời gian dựng prototype từ vài tuần xuống còn vài giờ, nhóm có thể kiểm chứng ý tưởng sớm trước khi hoàn thiện tài liệu PR/FAQ (cách Amazon Q và Kiro được phát triển).
* Review code AI theo mức độ rủi ro: Do AI nhận ngôn ngữ tự nhiên vốn mơ hồ và dễ bịa đặt chi tiết, cần phân tầng kiểm duyệt — xem lướt các tác vụ nhẹ (tóm tắt cuộc họp), nhưng kiểm tra cực kỳ chặt với các phần liên quan đến dữ liệu cá nhân (PII), tài chính hoặc y tế.

### Những Gì Học Được

#### Tư Duy Thiết Kế & Nghiệp Vụ

* Bắt đầu từ bài toán thật: Không chạy theo trào lưu công nghệ, luôn phân tích nhu cầu thực tế trước khi chọn dịch vụ hay mô hình AI.
* Cân bằng độ sẵn sàng và chi phí: Biết phân tách luồng nghiệp vụ sống còn và luồng phụ để đầu tư hạ tầng hợp lý.
* Tư duy hệ thống tổng thể: Hiểu rõ ảnh hưởng qua lại giữa mạng, cơ sở dữ liệu, ứng dụng và trải nghiệm người dùng cuối.

#### Kiến Trúc Kỹ Thuật & Vận Hành

* Chọn cơ sở dữ liệu đúng mục đích: Hiểu rõ khi nào nên dùng Key-Value/NoSQL (như DynamoDB) và khi nào cần cơ sở dữ liệu quan hệ.
* Tư duy thiết kế chịu lỗi: Giảm thiểu điểm lỗi đơn (SPOF), hạn chế thao tác thủ công và quan tâm cả quy trình đồng bộ khi khôi phục.
* Kiểm soát rủi ro khi dùng AI: Phân loại mức độ review theo tính nhạy cảm của hệ thống và luôn giữ quyền kiểm soát cuối cùng.

#### Kỹ Năng Nghề Nghiệp

* Rèn thói quen viết tài liệu rõ ràng và giao tiếp hiệu quả với cả đội kỹ thuật lẫn phía nghiệp vụ.
* Giữ niềm tự hào nghề nghiệp (professional pride) với chất lượng code và vận hành, đồng thời phát huy thế mạnh riêng của con người: khả năng phán đoán, sự thấu hiểu, óc sáng tạo và lòng thấu cảm.

### Ứng Dụng Vào Công Việc

* Tách luồng cốt lõi và luồng phụ trong dự án ProShop v2: Đảm bảo luồng đặt hàng và lưu MongoDB Atlas luôn ổn định, còn phần gửi email xác nhận qua Amazon SES được bọc try/catch riêng để lỗi email không làm gián đoạn đơn hàng.
* Siết chặt rà soát các cấu hình nhạy cảm về bảo mật: Gắn IAM Role quyền tối thiểu (ProShop-EC2-Role), đóng hoàn toàn cổng SSH 22 và chuyển sang quản trị máy chủ qua AWS SSM Session Manager.
* Quy hoạch sẵn hạ tầng VPC Multi-AZ: Chia sẵn Public/Private Subnet trên hai vùng sẵn sàng (ap-southeast-1a và ap-southeast-1b) để giảm phụ thuộc vào một điểm duy nhất và thuận tiện mở rộng sau này.
* Chủ động áp dụng quy trình review kỹ các đoạn code có AI hỗ trợ, đặc biệt ở phần xác thực người dùng, upload S3 và phân quyền.

### Trải Nghiệm Trong Event

Tham dự buổi “Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam” tại tầng 26 tòa nhà Bitexco là một kỷ niệm rất đáng nhớ trong kỳ thực tập của mình.

#### Lắng nghe trực tiếp từ diễn giả hàng đầu

* Không khí buổi trò chuyện rất gần gũi và cởi mở; Dr. Werner chia sẻ thẳng thắn cả những sự cố lớn từng gặp ở Amazon và cách đội ngũ rút kinh nghiệm để xây dựng nên AWS ngày nay.
* Những câu chuyện thực tế về DynamoDB, Game Days hay p99.9 giúp các khái niệm lý thuyết về hệ thống phân tán trở nên dễ hình dung và sống động hơn nhiều.

#### Góc nhìn thực tế về nghề kỹ sư trong thời đại AI

* Buổi chia sẻ giúp mình giải tỏa tâm lý lo ngại trước tốc độ phát triển của AI, thay vào đó tập trung rèn nền tảng kỹ thuật vững, tư duy hệ thống và kỹ năng giao tiếp.
* Mình đặc biệt ấn tượng với thông điệp công nghệ luôn phục vụ con người và niềm tự hào nghề nghiệp phía sau những hệ thống chạy âm thầm cho hàng triệu người dùng.

#### Kết nối cùng đồng đội và cộng đồng

* Mình có dịp tham dự trực tiếp cùng các bạn thực tập sinh và lắng nghe nhiều câu hỏi thực chiến từ cộng đồng AWS Heroes và Community Builders tại Việt Nam.

#### Bài học rút ra

* Công nghệ tốt nhất là công nghệ giải quyết đúng vấn đề với chi phí và độ tin cậy hợp lý.
* Khi làm việc cùng AI, tốc độ chỉ có giá trị khi đi kèm tinh thần làm chủ và quy trình kiểm duyệt rủi ro chặt chẽ.
* Sự kiên trì học hỏi, thói quen viết tài liệu rõ ràng và tinh thần phối hợp nhóm là những yếu tố giúp kỹ sư đi đường dài.

#### Một số hình ảnh khi tham gia sự kiện

![Hình ảnh tham gia sự kiện Fireside Chat with Dr. Werner tại tầng 26 Bitexco](/images/4-EventParticipated/event1-fireside-chat.jpg)
