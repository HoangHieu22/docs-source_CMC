# Giới thiệu về Webhook

{% hint style="info" %}
CMC sẽ gửi các request http (method POST) đến Webhook url của Shop/Partner khi có các thay đổi liên quan đến lịch sử cuộc gọi, bao gồm: lịch sử cuộc gọi được tạo, lịch sử cuộc gọi được cập nhật file ghi âm.
{% endhint %}

## Hướng dẫn cấu hình Webhook

CMC cho phép khách hàng [cấu hình webhook trực tiếp](/broken/pages/QaFtbtL1RAWqP7C1YGLt#heading-h.lnxbz9) trên trang quản trị [https://admin-zns-zcc.cmctelecom.vn/](https://admin-zns-zcc.cmctelecom.vn/) hoặc thông qua API:&#x20;

* [Tạo Wehook](/broken/pages/bJbyiN7T9eF9QJCTQvLz)
* [Lấy danh sách Webhook](/broken/pages/agDFVG1uT7UgIUXfbQPS)
* [Xóa Webhook](/broken/pages/8zAOsAkJiSQcDYZpAWYw)

## Tiêu chí phản hồi của Webhook&#x20;

* Thành công khi đáp ứng:&#x20;
  * http status code = 200&#x20;
  * Response body = ok hoặc ok\n (chính xác, phân biệt hoa thường)&#x20;
  * Thời gian phản hồi < 60 giây&#x20;
* Thất bại nếu: timeout, lỗi mạng, status ≠ 200, body khác "ok", hoặc response > 60 giây.

## Retry Event Webhook

* &#x20;CMC hỗ trợ gửi lại sự kiện về địa chỉ webhook đã tạo đối với những sự kiện gửi không thành công. Hệ thống retry theo Hybrid Exponential Backoff tối đa 14 lần, từ 30 giây → 24h.&#x20;
* Nếu vẫn thất bại, webhook sẽ bị disable và cần cấu hình lại.
