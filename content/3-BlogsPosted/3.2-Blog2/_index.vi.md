---
title: "Blog 2"
date: 2026-10-25
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

## Email xác nhận đơn hàng chạy ngon trên máy mình, gửi cho khách thì im re

Link bài viết gốc: [Xem trên AWS Study Group (Facebook)](https://www.facebook.com/groups/660548818043427?multi_permalinks=2353316268766665&hoisted_section_header_type=recently_seen)

Chuyện hơi buồn cười. Mình viết xong hàm gửi email hóa đơn cho shop, test bằng email của chính mình thì thư về ngay, đẹp luôn. Mình khoe với nhóm. Một bạn đặt thử đơn bằng email của bạn ấy, đợi mãi không thấy gì. Mình mở log backend, không có lỗi. Mở code, không sai. Ngồi gãi đầu một lúc mới nhớ ra: tài khoản AWS mới thì SES luôn nằm trong sandbox.

Sandbox nghĩa là gì? Theo tài liệu thì ở chế độ này bạn chỉ gửi được tới những địa chỉ đã verify (và mailbox simulator), tối đa 200 thư mỗi ngày. Mail của mình chạy được vì mình đã verify rồi. Mail của bạn kia thì chưa. Cách tụi mình xử lý lúc demo là verify sẵn mấy email nhận thử trong SES Identities. Muốn gửi cho khách thật thì phải gửi yêu cầu production access.

![Email đơn hàng với SES: chạy được khác gửi được cho khách](/images/3-BlogsPosted/blog2-ses-order-email.jpg)

Điều mình ngạc nhiên là blog của AWS khuyên làm một việc mà mình không nghĩ tới: test cách xử lý bounce, complaint và unsubscribe trước khi xin lên production, và khi điền form thì mô tả cụ thể (loại thư transactional hay marketing, bạn lấy địa chỉ ở đâu, xử lý email lỗi ra sao) chứ đừng viết chung chung kiểu "xin chuyển khỏi sandbox". Nghe hợp lý, vì SES quan tâm danh tiếng người gửi: gửi nhiều email chết hoặc bị khách báo spam thì bị đánh giá thấp.

Nên mình đi tìm hiểu cách bắt sự kiện bounce. SES báo qua SNS. Có hai cách: cấu hình thông báo ngay trên verified identity, hoặc tạo configuration set rồi thêm event destination trỏ tới SNS topic. Mình thích cách thứ hai hơn vì gom được sự kiện theo từng loại thư. Có mấy cái bẫy mình đọc được và ghi lại cho đỡ quên: lúc gửi thư phải truyền đúng tên configuration set thì mới có sự kiện, SNS topic phải nằm cùng Region với SES, và phải thêm quyền trong access policy để SES được publish vào topic. Ngoài ra khoản SNS này tính phí theo giá SNS bình thường, tuy nhỏ.

Từ SNS mình nghĩ ra hai đường: gửi mail cảnh báo cho team khi bounce tăng, và để SNS gọi vào một endpoint HTTPS của backend để đánh dấu email lỗi trong database, lần sau khỏi gửi nữa. Phần endpoint mình mới dừng ở ý tưởng, chưa làm, nên đừng hỏi mình code nhé.

Một thói quen mình thấy đáng giữ: lệnh gửi mail trong luồng đặt hàng của tụi mình được bọc try/catch riêng. SES lỗi hay bị giới hạn thì đơn hàng vẫn được lưu, khách vẫn đặt được, chỉ là thư chưa đi. Không ai muốn mất đơn vì cái email.

Nếu bạn đang làm tính năng gửi mail xác nhận, thử với một địa chỉ chưa verify trước khi nói "xong rồi". Mình thì đã học được bài đó bằng cách mất mặt trước nhóm.

Mọi người xử lý email bị bounce thế nào, tự động đánh dấu trong DB hay thỉnh thoảng mới vào xem?

### Tài liệu mình đã đọc

* [Thông báo qua SNS](https://docs.aws.amazon.com/ses/latest/dg/configure-sns-notifications.html)
* [Từ sandbox lên production](https://aws.amazon.com/blogs/messaging-and-targeting/how-large-senders-can-move-from-sandbox-to-production-using-amazon-ses)
* [Thiết lập bounce và complaint](https://aws.amazon.com/blogs/messaging-and-targeting/amazon-ses-set-up-notifications-for-bounces-and-complaints)
