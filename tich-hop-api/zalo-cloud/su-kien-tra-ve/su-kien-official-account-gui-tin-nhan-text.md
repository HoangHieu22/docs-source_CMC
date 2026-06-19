# Sự kiện Official Account gửi tin nhắn text

Ví dụ:

```json
{
  "app_id": "360846524894903967",
  "sender": {
    "id": "388613280879808645",
    "admin_id": "4267886274574868951"
  },
  "recipient": {
    "id": "246845883529197922"
  },
  "event_name": "oa_send_text",
  "message": {
    "text": "message",
    "msg_id": "465928106db72e8cba7"
  },
  "user_id_by_app": "552177279717587730",
  "timestamp": "1543980770426"
}
```

#### Mô tả thuộc tính data <a href="#mo-ta-thuoc-tinh" id="mo-ta-thuoc-tinh"></a>

<table><thead><tr><th width="205">Thuộc tính</th><th width="128">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>event_name</td><td>string</td><td>Tên sự kiện<br>Giá trị nhận về: oa_send_text</td></tr><tr><td>app_id</td><td>string</td><td>ID của ứng dụng gửi tin (ứng dụng mà OA đã cấp quyền)</td></tr><tr><td>sender.id</td><td>string</td><td>ID của Official Account gửi thông báo</td></tr><tr><td>recipient.id</td><td>string</td><td>Số điện thoại người dùng nhận thông báo<br>Lưu ý: Số điện thoại sẽ có dạng mã hóa SHA-256 nếu đối tác gửi ZNS sử dụng hash phone.</td></tr><tr><td>recipient.text</td><td>string</td><td>Nội dung OA muốn gửi</td></tr><tr><td>message.msg_id</td><td>string</td><td>ID của thông báo</td></tr><tr><td>timestamp</td><td>string</td><td>Thời điểm gửi sự kiện</td></tr></tbody></table>
