# Sự kiện người dùng nhận thông báo ZNS

```json
{
  "sender": {
    "id": "2893352839501541173"
  },
  "recipient": {
    "id": "84123456789"
  },
  "event_name": "user_received_message",
  "message": {
    "delivery_time": "1602960467432",
    "msg_id": "15a0cc0bbb13bd4ce403",
    "tracking_id": "tracking_id"
  },
  "app_id": "2074138120372622546",
  "timestamp": "1602560967477"
}
```

#### Mô tả thuộc tính data <a href="#mo-ta-thuoc-tinh" id="mo-ta-thuoc-tinh"></a>

<table><thead><tr><th width="201">Thuộc tính</th><th width="144">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>sender.id</td><td>string</td><td>ID của Official Account gửi thông báo</td></tr><tr><td>recipient.id</td><td>string</td><td>Số điện thoại người dùng nhận thông báo<br><br>Lưu ý: Số điện thoại sẽ có dạng mã hóa SHA-256 nếu đối tác gửi ZNS sử dụng hash phone.</td></tr><tr><td>event_name</td><td>string</td><td>Tên sự kiện<br>Giá trị nhận về: user_received_message</td></tr><tr><td>message.delivery_time</td><td>string</td><td>Thời gian thiết bị của người dùng nhận được thông báo ZNS</td></tr><tr><td>message.msg_id</td><td>string</td><td>ID của thông báo</td></tr><tr><td>message.tracking_id</td><td>string</td><td>Mã số đánh dấu lần gọi API của đối tác, do đối tác định nghĩa.</td></tr><tr><td>app_id</td><td>string</td><td>ID của ứng dụng gửi tin (ứng dụng mà OA đã cấp quyền)</td></tr><tr><td>timestamp</td><td>string</td><td>Thời điểm gửi sự kiện</td></tr></tbody></table>
