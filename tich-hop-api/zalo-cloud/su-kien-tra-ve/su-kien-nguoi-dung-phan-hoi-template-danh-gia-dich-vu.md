---
description: >-
  Khi có sự kiện người dùng phản hồi (feedback) qua template đánh giá dịch vụ,
  hệ thống eTelecom sẽ gửi đến Webhook Url của ứng dụng một HTTP request như
  sau.
---

# Sự kiện người dùng phản hồi template đánh giá dịch vụ

{% hint style="info" %}
**Lưu ý:**\
**Quyền cần có:** Sử dụng Zalo Notification Service
{% endhint %}

Ví dụ:&#x20;

```json
{
  "event_name": "user_feedback",
  "message": {
    "note": "Tôi rất hài lòng.",
    "rate": 5,
    "submit_time": "1616673095659",
    "msg_id": "7e4c33cfc20b05575c18",
    "feedbacks": [
            "Nhân viên vui vẻ",
            "Quy trình đơn giản, hiệu quả",
            "Xử lý nhanh nhẹn",
            "Tác phong chuyên nghiệp",
            "Hướng dẫn tận tình"
    ],
    "tracking_id": "1956"
  },
  "app_id": "2074138120372622546",
  "oa_id": "2074138120372622547",
  "timestamp": "1602560967477"
}
```

#### Mô tả thuộc tính <a href="#mo-ta-thuoc-tinh" id="mo-ta-thuoc-tinh"></a>

<table><thead><tr><th width="143">Thuộc tính</th><th width="155">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>event_name<br></td><td>String</td><td>Tên sự kiện<br>Giá trị nhận về: user_feedback</td></tr><tr><td>app_id<br></td><td>String</td><td>ID của App</td></tr><tr><td>oa_id<br></td><td>String</td><td>ID của OA</td></tr><tr><td>message<br></td><td>Json</td><td>Thông tin đánh giá của người dùng</td></tr><tr><td>timestamp<br></td><td>String</td><td>Thời gian hệ thống gửi thông báo</td></tr></tbody></table>

#### Cấu trúc thuộc tính message <a href="#cau-truc-thuoc-tinh-message" id="cau-truc-thuoc-tinh-message"></a>

<table><thead><tr><th width="141">Thuộc tính</th><th width="164">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>note</td><td>String</td><td>Ghi chú của người dùng</td></tr><tr><td>rate</td><td>Integer</td><td>Số sao đánh giá của người dùng</td></tr><tr><td>submit_time</td><td>String</td><td>Thời điểm người dùng gửi đánh giá Note: tính theo timestamp</td></tr><tr><td>msg_id</td><td>String</td><td>ID của thông báo</td></tr><tr><td>feedbacks</td><td>List&#x3C;String></td><td>Danh sách phần nhận xét từ người dùng</td></tr><tr><td>trackingId</td><td>String</td><td>Tracking ID do đối tác truyền vào khi gửi ZNS</td></tr></tbody></table>
