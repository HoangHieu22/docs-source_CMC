# Sự kiện người dùng gửi tin nhắn text

```json
"{
  "event_name": "user_send_text",
  "app_id": "663461135417947644",
  "sender": {
    "id": "2269534183882639390"
  },
  "recipient": {
    "id": "2607422273982216036"
  },
  "message": {
    "text": "Tìm hiểu dịch vụ ZNS",
    "msg_id": "6c815cfa5c1bce40970f"
  },
  "timestamp": ""1731488377627"
}"
```

Mô tả thuộc tính data

<table><thead><tr><th width="129.79998779296875">Thuộc tính</th><th width="131.99993896484375">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>app_id</td><td>String</td><td>Id của ứng dụng đang nhận sự kiện.</td></tr><tr><td>sender</td><td>Json Object</td><td><p>Trong đó:</p><ul><li>"id": Id của User gửi tin nhắn</li></ul></td></tr><tr><td>recipient</td><td>Json Object</td><td><p>Trong đó:</p><ul><li>"id": Id của Official Account nhận tin nhắn</li></ul></td></tr><tr><td>event_name</td><td>String</td><td><p>Xác định loại event, gồm các giá trị sau:</p><ul><li>event _name="user_send_text": Người dùng gửi tin nhắn văn bản</li></ul></td></tr><tr><td>message</td><td>Json Object</td><td><p>Tùy theo event_name mà message sẽ có định dạng khác nhau, chi tiết sẽ được định nghĩa bên dưới bảng này.</p><p>Trong đó:</p><ul><li>"text": Nội dung tin nhắn người dùng gửi cho Official Account.</li><li>"msg_id": Id của tin nhắn.</li></ul><p>Ngoài ra:</p><ul><li>Nếu tin nhắn được gửi là tin nhắn đa phương tiện (Hình ảnh, ảnh gif, video,...) thì sẽ có thêm thuộc tính <strong>attachments.</strong></li><li>Nếu trong data trả về có thuộc tính “quote_msg_id”  thì tin nhắn này được gửi qua “Trả lời"</li></ul></td></tr><tr><td>timestamp</td><td>String</td><td>Thời điểm request được gửi, tính bằng milisecond</td></tr></tbody></table>
