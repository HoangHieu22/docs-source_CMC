---
description: >-
  Khi có sự kiện người dùng phản hồi qua template response button, hệ thống
  eTelecom sẽ gửi đến Webhook Url của ứng dụng một HTTP request như sau.
---

# Sự kiện người dùng phản hồi template Response button

{% hint style="info" %}
**Lưu ý:**\
**Quyền cần có:** Sử dụng Zalo Notification Service
{% endhint %}

Ví dụ:&#x20;

```json
{
  "oa_id": "2607422273982216036",
  "event_name": "user_click_response_button",
  "msg_id": "976d44e24bbfcfe796a8",
  "message": {
    "data": "Dịch vụ ZNS",
    "submit_time": "1759215799072",
    "button_type": "response",
    "tracking_id": "32323"
  },
  "app_id": "663461135417947644",
  "timestamp": "1759215799075"
}
```

#### Mô tả thuộc tính <a href="#mo-ta-thuoc-tinh" id="mo-ta-thuoc-tinh"></a>

<table><thead><tr><th width="143">Thuộc tính</th><th width="155">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>event_name<br></td><td>String</td><td>Tên sự kiện<br>Giá trị nhận về: user_click_response_button</td></tr><tr><td>app_id<br></td><td>String</td><td>ID của App</td></tr><tr><td>oa_id<br></td><td>String</td><td>ID của OA</td></tr><tr><td>message<br></td><td>object</td><td>Thông tin phản hồi của người dùng</td></tr><tr><td>timestamp<br></td><td>String</td><td>Thời gian hệ thống gửi thông báo</td></tr></tbody></table>

#### Cấu trúc thuộc tính message <a href="#cau-truc-thuoc-tinh-message" id="cau-truc-thuoc-tinh-message"></a>

<table><thead><tr><th width="141">Thuộc tính</th><th width="164">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>submit_time</td><td>String</td><td>Thời điểm user click button</td></tr><tr><td>button_type</td><td>String</td><td>Loại button. Cụ thể: “response”</td></tr><tr><td>data</td><td>String</td><td>Nội dung phản hồi của user</td></tr><tr><td>tracking_id</td><td>String</td><td>Tracking ID do đối tác truyền vào khi gửi ZNS</td></tr></tbody></table>
