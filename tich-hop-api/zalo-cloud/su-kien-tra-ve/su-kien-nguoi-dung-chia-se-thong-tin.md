# Sự kiện người dùng chia sẻ thông tin

```json
"{
  "sender": {
    "id": "1747933996572869295"
  },
  "recipient": {
    "id": "3117645593666788214"
  },
  "event_name": "user_submit_info",
  "app_id": "2224124964638201527",
  "timestamp": "1731557328057",
  "info": {
    "address": "HCM",
    "phone": 84868660041,
    "city": "Bình Định",
    "district": "Thành phố Qui Nhơn",
    "name": "Ái Hiệp"
  }
}"
```

#### Mô tả thuộc tính data <a href="#mo-ta-thuoc-tinh" id="mo-ta-thuoc-tinh"></a>

<table data-header-hidden><thead><tr><th width="115.4000244140625">Thuộc tính</th><th width="131.79998779296875">Kiểu dữ liệu </th><th>Mô tả</th></tr></thead><tbody><tr><td>sender</td><td>Json Object</td><td><p><br>Trong đó:</p><p>· “id”: Id của User gửi tin nhắn</p></td></tr><tr><td>recipient</td><td>Json Object</td><td><p>Trong đó:</p><p>· “id”: Id của Official Account nhận tin nhắn</p></td></tr><tr><td>event_name</td><td>String</td><td>Giá trị là “user_submit_info”.</td></tr><tr><td>app_id</td><td>String</td><td>Id của ứng dụng đang nhận sự kiện</td></tr><tr><td>timestamp</td><td>String</td><td>Thời điểm request được gửi, tính bằng milisecond</td></tr><tr><td>info</td><td>Json Object</td><td><p>Trong đó:</p><p>· “address”: Địa chỉ của người dùng<br>· “phone”: Số điện thoại của người dùng</p><p>· “city”: Thành phố</p><p>· “district”: Quận / Huyện</p><p>· “name”: Tên người dùng</p></td></tr></tbody></table>
