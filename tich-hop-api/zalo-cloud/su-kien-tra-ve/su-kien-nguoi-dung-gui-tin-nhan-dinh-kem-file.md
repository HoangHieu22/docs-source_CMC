# Sự kiện người dùng gửi tin nhắn đính kèm file

```json
"{
  "event_name": "user_send_file",
  "app_id": "663461135417947644",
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
          "size": "568781",
          "name": "Tài_liệu_mô_tả_sự_kiện_trả_về_webhook (1).docx",
          "checksum": "5af7b95db392312b721ddfeb2eae7e21",
          "type": "docx",
          "url": "https://do55.dlfl.me/0acaf214cdcd63933adc/994590783956048429"
        },
        "type": "file"
      }
    ],
    "msg_id": "f7ea3a4feeae7cf525ba"
  },
  "timestamp": "1731488452911"
}"
```

<table><thead><tr><th width="129.79998779296875">Thuộc tính</th><th width="131.99993896484375">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>app_id</td><td>String</td><td>Id của ứng dụng đang nhận sự kiện.</td></tr><tr><td>sender</td><td>Json Object</td><td><p>Trong đó:</p><ul><li>"id": Id của User gửi tin nhắn</li></ul></td></tr><tr><td>recipient</td><td>Json Object</td><td><p>Trong đó:</p><ul><li>"id": Id của Official Account nhận tin nhắn</li></ul></td></tr><tr><td>attachments</td><td>Json Array</td><td><p>Trong đó: </p><ul><li><p>payload:</p><ul><li>size: kích thước của file</li><li>name: tên file</li><li>checksum: kết quả nhận được khi hash MD5 file, dùng để check tính toàn vẹn của file.</li><li>type : loại file</li><li>url" đường dẫn để download file</li></ul></li><li>type: Loại tin nhắn</li></ul></td></tr><tr><td>event_name</td><td>String</td><td><p>Xác định loại event, gồm các giá trị sau:</p><ul><li>event _name="user_send_file": Người dùng gửi tin nhắn văn bản</li></ul></td></tr><tr><td>message</td><td>Json Object</td><td><p>Tùy theo event_name mà message sẽ có định dạng khác nhau, chi tiết sẽ được định nghĩa bên dưới bảng này.</p><p>Trong đó:</p><ul><li>"text": Nội dung tin nhắn người dùng gửi cho Official Account.</li><li>"msg_id": Id của tin nhắn.</li></ul><p>Ngoài ra:</p><ul><li>Nếu tin nhắn được gửi là tin nhắn đa phương tiện (Hình ảnh, ảnh gif, video,...) thì sẽ có thêm thuộc tính <strong>attachments.</strong></li><li>Nếu trong data trả về có thuộc tính “quote_msg_id”  thì tin nhắn này được gửi qua “Trả lời"</li></ul></td></tr><tr><td>timestamp</td><td>String</td><td>Thời điểm request được gửi, tính bằng milisecond</td></tr></tbody></table>
