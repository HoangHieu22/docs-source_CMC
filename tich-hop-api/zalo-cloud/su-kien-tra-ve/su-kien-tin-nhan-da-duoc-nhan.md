# Sự kiện tin nhắn đã được nhận

```json
"{
  "sender": {
    "id": "2607422273982216036"
  },
  "recipient": {
    "id": "8832509132079120882"
  },
  "event_name": "user_received_message",
  "receiver_device": "PC",
  "message": {
    "msg_id": "d5067d81765fe404bd4b"
  },
  "app_id": "663461135417947644",
  "timestamp": "1731487621391"
}"
```

Mô tả thuộc tính data

<table><thead><tr><th width="125.79998779296875">Thuộc tính</th><th width="160">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>app_id</td><td>String</td><td>Id của ứng dụng đang nhận sự kiện.</td></tr><tr><td>sender</td><td>Json Object</td><td><p>Trong đó:</p><ul><li>"id": Id của Official Account gửi tin nhắn</li></ul></td></tr><tr><td>recipient</td><td>Json Object</td><td><p>Trong đó:</p><ul><li>"id": Id của User nhận tin nhắn</li></ul></td></tr><tr><td>event_name</td><td>String</td><td>Giá trị là "user_received_message".</td></tr><tr><td>message</td><td>Json Object</td><td><p>Trong đó:</p><ul><li>"msg_id": Id của tin nhắn.</li></ul></td></tr><tr><td>timestamp</td><td>String</td><td>Thời điểm request được gửi, tính bằng milisecond</td></tr></tbody></table>
