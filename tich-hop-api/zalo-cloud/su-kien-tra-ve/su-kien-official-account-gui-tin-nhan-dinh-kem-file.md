# Sự kiện Official Account gửi tin nhắn đính kèm file

Ví dụ:

```json
"{
  "event_name": "oa_send_file",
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
          "size": "568781",
          "name": "Tài_liệu_mô_tả_sự_kiện_trả_về_webhook (1).docx",
          "checksum": "5af7b95db392312b721ddfeb2eae7e21",
          "type": "docx",
          "url": "https://do38.dlfl.me/98cba0836e5dc003994c/5036953932784956702"
        },
        "type": "file"
      }
    ],
    "msg_id": "8644dc3a50e7c2bc9bf3"
  },
  "timestamp": "1731487492263"
}"
```

Mô tả thuộc tính data

<table><thead><tr><th width="153">Thuộc tính</th><th width="128">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>event_name</td><td>string</td><td>Tên sự kiện<br>Giá trị nhận về: oa_send_sticker</td></tr><tr><td>app_id</td><td>string</td><td>ID của ứng dụng gửi tin (ứng dụng mà OA đã cấp quyền)</td></tr><tr><td>sender.id</td><td>string</td><td>ID của Official Account gửi thông báo</td></tr><tr><td>recipient.id</td><td>string</td><td>Số điện thoại người dùng nhận thông báo<br>Lưu ý: Số điện thoại sẽ có dạng mã hóa SHA-256 nếu đối tác gửi ZNS sử dụng hash phone.</td></tr><tr><td>attachments</td><td>Json Array</td><td><p>Trong đó các trường thông tin là: </p><ul><li><p>payload:</p><ul><li>size: kích thước của file</li><li>name: tên file</li><li>checksum: kết quả nhận được khi hash MD5 file, dùng để check tính toàn vẹn của file.</li><li>type : loại file</li><li>url" đường dẫn để download file</li></ul></li><li>type: Loại tin nhắn</li></ul></td></tr><tr><td>message.msg_id</td><td>string</td><td>ID của thông báo</td></tr><tr><td>timestamp</td><td>string</td><td>Thời điểm gửi sự kiện</td></tr></tbody></table>
