---
title: "Blog 1"
date: 2026-10-15
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

## Tụi mình đóng cổng 22 rồi mà vẫn vào server ngon lành

Link bài viết gốc: [Xem trên AWS Study Group (Facebook)](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2352733262158299&hoisted_section_header_type=recently_seen)

Hồi đầu làm đồ án nhóm, cả team 5 người xài chung một cái EC2. Mình tạo key pair, tải file .pem về, rồi gửi vô group chat cho mọi người. Nghe quen không? Rồi có bạn lưu file đó trong Downloads, có bạn gửi lại cho bạn khác, có bạn đổi máy là mất luôn. Mình ngồi nhìn Security Group mở port 22 cho "mọi IP cho tiện demo" mà thấy hơi rờn rợn.

Lúc đó mình mới nghiêm túc đọc về Session Manager của Systems Manager. Cái mình thích nhất là cách nó đảo ngược chiều kết nối. Bình thường mình mở cửa cho người ngoài gõ vào. Còn ở đây, con EC2 tự cầm điện thoại gọi ra cho AWS (SSM Agent chủ động kết nối ra các endpoint của Systems Manager qua HTTPS), còn mình chỉ việc mở phiên từ Console hoặc CLI. Theo tài liệu của AWS thì cách này không cần mở inbound port, không cần bastion host và không cần giữ SSH key. Security Group của tụi mình giờ không có rule nào cho port 22, nhìn sạch hẳn.

![Vào EC2 mà không mở cổng 22](/images/3-BlogsPosted/blog1-ssm-session-manager.jpg)

Để nó chạy thì EC2 cần có Instance Profile gắn chính sách AmazonSSMManagedInstanceCore. Mình quên đúng chỗ này lần đầu: tạo máy xong, mở Session Manager, bấm hoài mà không thấy máy đâu. Hóa ra chưa gắn role. Gắn xong, đợi agent đăng ký lại là thấy máy hiện lên. Một lỗi ngớ ngẩn nhưng mất của mình gần nửa buổi chiều, nên ghi lại cho ai đang làm lab giống mình.

Phần quyền thì dễ chịu hơn nhiều. Ai được mở phiên là do IAM policy quyết định, nên khi một bạn nghỉ nhóm mình chỉ cần gỡ quyền của bạn đó, khỏi phải đổi key rồi gửi lại cho 4 người còn lại. Muốn xem lại ai đã vào lúc nào thì có CloudTrail, còn nếu muốn ghi lại cả lệnh đã gõ và kết quả thì bật log phiên sang S3 hoặc CloudWatch Logs.

Có một chỗ mình đọc kỹ rồi mà vẫn suýt hiểu nhầm: tài liệu ghi rõ là log lệnh không dùng được với phiên đi qua SSH hoặc port forwarding. Session Manager vẫn cho phép SSH xuyên qua nó (kiểu ProxyCommand với AWS-StartSSHSession), tiện khi cần scp file, nhưng đổi lại phần log chi tiết sẽ mất. Nên nếu bạn đóng cổng 22 vì lý do kiểm toán thì đừng dùng đường này cho việc quan trọng.

Thêm một lưu ý cho ai có EC2 trong private subnet: máy vẫn phải có đường ra tới endpoint của SSM, thường là qua NAT Gateway hoặc VPC endpoint. Tụi mình đặt EC2 ở public subnet nên không gặp, nhưng mình đoán đây là chỗ nhiều bạn sẽ mắc.

Mình nghĩ đây là một trong những thay đổi nhỏ nhất mà đáng làm nhất khi mới học AWS. Còn mọi người, nhóm mình có bạn vẫn quen SSH hơn, vậy ở chỗ các bạn đang dùng cách nào? Giữ bastion host hay đã chuyển hết sang Session Manager rồi?

### Tài liệu mình đã đọc

* [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
* [Ghi log phiên](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-logging.html)
* [SSH qua Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-getting-started-enable-ssh-connections.html)
