# Sự kiện Official Account gửi tin nhắn tương tác

Ví dụ:

```json
"{
  "event_name": "oa_send_list",
  "app_id": "663461135417947644",
  "sender": {
    "id": "2607422273982216036"
  },
  "recipient": {
    "id": "8832509132079120882"
  },
  "message": {
    "attachments": [
      {
        "payload": {
          "thumbnail": "https://s160-ava-talk.zadn.vn/7/f/a/3/2/160/fdae951a3a9dd08958342c2e0fd88440.jpg",
          "description": "Nền tảng Giao tiếp Đa kênh CS CMC (Communications Platforms as a Service) kết nối các Nhà mạng & Zalo, giúp Doanh nghiệp triển khai Zalo Official Account (OA) nhanh chóng bao gồm OA Chat, ZNS, ZCC & Zalo Mini App. CS CMC hỗ trợ Doanh nghiệp API/SDK tích hợp Tổng đài ảo và phần mềm bên thứ 3 (e-Invoice, Chatbot, CDP, CRM, DMS, ERP, POS)",
          "title": "CMC - Đang yêu cầu thông tin từ bạn",
          "url": "https://oa.zalo.me/reqinfo?tk=miFAs1PMofAAd9JOGmUlrCV7xerP2gJHniFkbK9CxvYM__dI2ZIzY9_--zGFCAMUtRdrp4fqj9NOjl7BJ7oqbZPz"
        },
        "type": "link"
      }
    ],
    "text": "CMC - Đang yêu cầu thông tin từ bạn",
    "msg_id": "d5067d81765fe404bd4b"
  },
  "timestamp": "1731487620760"
}"
```

Mô tả thuộc tính data

<table><thead><tr><th width="142.60003662109375">Thuộc tính</th><th width="124.4000244140625">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>app_id</td><td>String</td><td>Id ứng dụng ứng với access_token gọi API gửi tin nhắn</td></tr><tr><td>sender</td><td>Json Object</td><td><p>Trong đó:</p><ul><li>"id": Id của Official Account gửi tin nhắn</li><li>"admin_id": Id của admin OA nhắn tin (Chỉ có khi OA gửi tin nhắn bằng tool chat OA - https://oa.zalo.me/chatv2)</li></ul></td></tr><tr><td>recipient</td><td>Json Object</td><td><p>Trong đó:</p><ul><li>"id": Id của User nhận tin nhắn</li></ul></td></tr><tr><td>attachments</td><td>Json Array</td><td><p>Trong đó:</p><ul><li><p>payload: Chứa thông tin chi tiết của tin nhắn đa phương tiện</p><ul><li>thumbnail: Hình ảnh hiển thị</li><li>description: Thông tin mô tả của trang web đó.</li><li>url: đường dẫn đến trang web</li></ul></li><li>type: Loại tin nhắn</li></ul></td></tr><tr><td>event_name</td><td>String</td><td><p>Thuộc tính xác định loại event, có giá trị như sau:</p><ul><li>event _name="oa_send_list": OA gửi tin nhắn tương tác</li></ul></td></tr><tr><td>message</td><td>Json Object</td><td><p>Tùy theo event_name mà message sẽ có định dạng khác nhau, chi tiết sẽ được định nghĩa bên dưới bảng này.</p><p>Trong đó:</p><ul><li>"text": Nội dung tin nhắn người dùng gửi cho Official Account.</li><li>"msg_id": Id của tin nhắn.</li></ul><p>Ngoài ra:</p><ul><li>Nếu tin nhắn được gửi là tin nhắn đa phương tiện (Hình ảnh, ảnh gif,...) thì sẽ có thêm thuộc tính <strong>attachments.</strong></li><li>Nếu trong data trả về có thuộc tính “quote_msg_id”  thì tin nhắn này được gửi qua Gửi tin tư vấn trích dẫn</li></ul></td></tr><tr><td>user_id_by_app</td><td>String</td><td>Trường này chỉ có khi app_id chỉ ứng dụng đang liên kết với Official Account nhận sự kiện.<br><br>Id này có thể sử dụng cho social_api</td></tr><tr><td>timestamp</td><td>String</td><td>Thời điểm request được gửi, tính bằng milisecond</td></tr></tbody></table>
