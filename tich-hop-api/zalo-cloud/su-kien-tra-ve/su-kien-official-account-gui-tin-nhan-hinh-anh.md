# Sự kiện Official Account gửi tin nhắn hình ảnh

Ví dụ:

```json
"{
  "event_name": "oa_send_image",
  "app_id": "663461135417947644",
  "sender": {
    "id": "2607422273982216036"
  },
  "recipient": {
    "id": "2269534183882639390"
  },
  "message": {
    "attachments": [
      {
        "payload": {
          "thumbnail": "https://brcast-msg-photo.zadn.vn/4653748556488221138/bae8c4afb6e75fb906f6.jpg",
          "url": "https://brcast-msg-photo.zadn.vn/4653748556488221138/bae8c4afb6e75fb906f6.jpg"
        },
        "type": "image"
      }
    ],
    "msg_id": "0734dd8f6352f109a846"
  },
  "timestamp": "1731487538296"
}"
```

Mô tả thuộc tính data

<table><thead><tr><th width="151.79998779296875">Thuộc tính</th><th width="132.79998779296875">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>event_name</td><td>string</td><td>Tên sự kiện<br>Giá trị nhận về: oa_send_sticker</td></tr><tr><td>app_id</td><td>string</td><td>ID của ứng dụng gửi tin (ứng dụng mà OA đã cấp quyền)</td></tr><tr><td>sender.id</td><td>string</td><td>ID của Official Account gửi thông báo</td></tr><tr><td>recipient.id</td><td>string</td><td>Số điện thoại người dùng nhận thông báo<br>Lưu ý: Số điện thoại sẽ có dạng mã hóa SHA-256 nếu đối tác gửi ZNS sử dụng hash phone.</td></tr><tr><td>attachments</td><td>Json Array</td><td><p>Trong đó:</p><ul><li><p>payload: Chứa thông tin chi tiết của tin nhắn đa phương tiện</p><ul><li>thumbnail: thumbnail của ảnh</li><li>url: đường dẫn đến hình ảnh gốc</li></ul></li><li>type: Loại tin nhắn</li></ul></td></tr><tr><td>message.msg_id</td><td>string</td><td>ID của thông báo</td></tr><tr><td>timestamp</td><td>string</td><td>Thời điểm gửi sự kiện</td></tr></tbody></table>
