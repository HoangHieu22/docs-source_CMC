# Sự kiện người dùng gửi danh thiếp

```json
"{
  "event_name": "user_send_business_card",
  "app_id": ""663461135417947644",
  "sender": {
    "id": "2269534183882639390"
  },
  "recipient": {
    "id": "2607422273982216036"
  },
  "message": {
    "attachments": [
      {
        "payload": {
          "thumbnail": "https://s120.avatar.talk.zdn.vn/f/d/8/0/181/120/16a45eb259d55bfdc07cbc893b94d997.jpg",
          "description": "{\"qrCodeUrl\":\"https:\\/\\/qr-talk.zdn.vn\\/59\\/541604702\\/6a836a3a9e7877262e69.jpg\"}",
          "url": "www.zaloapp.com"
        },
        "type": "link"
      }
    ],
    "text": "Ái Hiệp",
    "msg_id": "d8c9e699e77b75202c6f"
  },
  "timestamp": "1731488637253"
}"
```

#### Mô tả thuộc tính data <a href="#mo-ta-thuoc-tinh" id="mo-ta-thuoc-tinh"></a>

<table><thead><tr><th width="129.79998779296875">Thuộc tính</th><th width="131.99993896484375">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>app_id</td><td>String</td><td>Id của ứng dụng đang nhận sự kiện.</td></tr><tr><td>sender</td><td>Json Object</td><td><p>Trong đó:</p><ul><li>"id": Id của User gửi tin nhắn</li></ul></td></tr><tr><td>recipient</td><td>Json Object</td><td><p>Trong đó:</p><ul><li>"id": Id của Official Account nhận tin nhắn</li></ul></td></tr><tr><td>attachments</td><td>Json Array</td><td><p>Trong đó:</p><ul><li><p>payload: Chứa thông tin chi tiết của tin nhắn đa phương tiện</p><ul><li>thumbnail: thumbnail của ảnh</li><li>url: đường dẫn đến hình ảnh gốc</li></ul></li><li>type: Loại tin nhắn</li></ul></td></tr><tr><td>event_name</td><td>String</td><td><p>Xác định loại event, gồm các giá trị sau:</p><ul><li>event _name="user_send_business_card": Người dùng gửi tin nhắn văn bản</li></ul></td></tr><tr><td>message</td><td>Json Object</td><td><p>Tùy theo event_name mà message sẽ có định dạng khác nhau, chi tiết sẽ được định nghĩa bên dưới bảng này.</p><p>Trong đó:</p><ul><li>"text": Nội dung tin nhắn người dùng gửi cho Official Account.</li><li>"msg_id": Id của tin nhắn.</li></ul><p>Ngoài ra:</p><ul><li>Nếu tin nhắn được gửi là tin nhắn đa phương tiện (Hình ảnh, ảnh gif, video,...) thì sẽ có thêm thuộc tính <strong>attachments.</strong></li><li>Nếu trong data trả về có thuộc tính “quote_msg_id”  thì tin nhắn này được gửi qua “Trả lời"</li></ul></td></tr><tr><td>timestamp</td><td>String</td><td>Thời điểm request được gửi, tính bằng milisecond</td></tr></tbody></table>
