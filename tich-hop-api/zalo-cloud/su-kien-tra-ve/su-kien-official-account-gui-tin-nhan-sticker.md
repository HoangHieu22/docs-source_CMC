# Sự kiện Official Account gửi tin nhắn sticker

Ví dụ:

<pre class="language-json"><code class="lang-json">"{
<strong>  "event_name": "oa_send_sticker",
</strong>  "app_id": "663461135417947644",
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
          "id": "95bc13962fd3c68d9fc2",
          "url": "https://zalo-api.zadn.vn/api/emoticon/oasticker?eid=1520792977128947679&#x26;size=130"
        },
        "type": "sticker"
      }
    ],
    "msg_id": "dad22f13e1ce73952ada"
  },
  "timestamp": "1731487426556"
}"
</code></pre>

#### Mô tả thuộc tính data <a href="#mo-ta-thuoc-tinh" id="mo-ta-thuoc-tinh"></a>

<table><thead><tr><th width="152.99993896484375">Thuộc tính</th><th width="128">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>event_name</td><td>string</td><td>Tên sự kiện<br>Giá trị nhận về: oa_send_sticker</td></tr><tr><td>app_id</td><td>string</td><td>ID của ứng dụng gửi tin (ứng dụng mà OA đã cấp quyền)</td></tr><tr><td>sender.id</td><td>string</td><td>ID của Official Account gửi thông báo</td></tr><tr><td>recipient.id</td><td>string</td><td>Số điện thoại người dùng nhận thông báo<br>Lưu ý: Số điện thoại sẽ có dạng mã hóa SHA-256 nếu đối tác gửi ZNS sử dụng hash phone.</td></tr><tr><td>attachments</td><td>Json Array</td><td><p>Ví dụ:</p><pre class="language-json"><code class="lang-json">[
      {
        "payload": {
          "id": "95bc13962fd3c68d9fc2",
          "url": "https://zalo-api.zadn.vn/api/emoticon/oasticker?eid=1520792977128947679&#x26;size=130"
        },
        "type": "sticker"
      }
    ]
</code></pre><ul><li><p>payload: Chứa thông tin chi tiết của tin nhắn đa phương tiện</p><ul><li>url: đường dẫn đến sticker</li><li>id: id của sticker</li></ul></li><li>type: Loại tin nhắn</li></ul></td></tr><tr><td>message.msg_id</td><td>string</td><td>ID của thông báo</td></tr><tr><td>timestamp</td><td>string</td><td>Thời điểm gửi sự kiện</td></tr></tbody></table>
