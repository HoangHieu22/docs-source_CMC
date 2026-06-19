# Sự kiện người dùng đã đọc tin nhắn

```json
"{
  "sender": {
    "id": "3117645593666788214"
  },
  "user_id_by_app": "2417075930421966694",
  "recipient": {
    "id": "8164334968677623715"
  },
  "event_name": "user_seen_message",
  "message": {
    "msg_ids": [
      "7e874d0f77429e1ac755"
    ]
  },
  "app_id": "1522139056050171274",
  "timestamp": "1747125761016"
}"
```

#### Mô tả thuộc tính data <a href="#mo-ta-thuoc-tinh" id="mo-ta-thuoc-tinh"></a>

<table><thead><tr><th width="119.39996337890625">Thuộc tính</th><th width="155.39996337890625">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>app_id</td><td>String</td><td>Id của ứng dụng đang nhận sự kiện.</td></tr><tr><td>sender</td><td>Json Object</td><td><p>Trong đó:</p><ul><li>"id": Id của Official Account gửi tin nhắn</li></ul></td></tr><tr><td>recipient</td><td>Json Object</td><td><p>Trong đó:</p><ul><li>"id": Id của User nhận tin nhắn</li></ul></td></tr><tr><td>event_name</td><td>String</td><td>Giá trị là "user_seen_message".</td></tr><tr><td>message</td><td>Json Object</td><td><p>Trong đó:</p><ul><li>"msg_ids": Danh sách id của các tin nhắn đã được người dùng xem.</li></ul></td></tr><tr><td>timestamp</td><td>String</td><td>Thời điểm request được gửi, tính bằng milisecond</td></tr></tbody></table>
