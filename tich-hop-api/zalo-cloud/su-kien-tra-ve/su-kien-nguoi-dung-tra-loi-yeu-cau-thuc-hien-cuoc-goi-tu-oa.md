# Sự kiện người dùng trả lời yêu cầu thực hiện cuộc gọi từ OA

```json
"{
  "confirmed_time": 1731905089645,
  "user_consent": "ALLOW",
  "oa_id": "2607422273982216036",
  "phone": "84344127555",
  "event_name": "user_reply_consent",
  "expired_time": "1734497089645",
  "app_id": ""663461135417947644",
  "timestamp": "1731905089683"
}"
```

#### Mô tả thuộc tính data <a href="#mo-ta-thuoc-tinh" id="mo-ta-thuoc-tinh"></a>

<table data-header-hidden><thead><tr><th width="158.60003662109375">Thuộc tính</th><th width="146.79998779296875">Kiểu dữ liệu </th><th>Mô tả </th></tr></thead><tbody><tr><td>event_name</td><td>String</td><td>Thuộc tính xác định loại event.</td></tr><tr><td>oa_id</td><td>String</td><td>Id của Official Account.</td></tr><tr><td>phone</td><td>String</td><td>Số điện thoại của User nhận yêu cầu (Trả về nếu api <a href="https://stc-developers.zdn.vn/docs/v2/official-account/goi-thoai/cap-quyen-goi/gui-yeu-cau-cap-quyen-goi">gửi thông báo yêu cầu quyền thực hiện cuộc gọi đến người dùng</a> truyền vào số điện thoại).</td></tr><tr><td>user_consent</td><td>String</td><td><p>Trường này có một trong hai giá trị sau:</p><p>· ALLOW: Người dùng đồng ý thực hiện cuộc gọi.</p><p>· USER_BLOCKED: Người dùng từ chối thực hiện cuộc gọi.</p></td></tr><tr><td>confirmed_time</td><td>String</td><td>Thời gian người dùng trả lời yêu cầu, tính bằng milisecond.</td></tr><tr><td>expired_time</td><td>String</td><td><p>Thời gian tối đa mà OA có quyền thực hiện cuộc gọi đến user, tính bằng milisecond. Ví dụ:</p><p>· 1646923352005(expired_time) – 1646750552005 (confirmed_time) = 172800000 (48h)</p><p>· Trường hợp expired_time = 0 thì OA có quyền gọi đến người dùng không giới hạn thời gian</p></td></tr><tr><td>app_id</td><td>String</td><td>Id ứng dụng.</td></tr><tr><td>timestamp</td><td>String</td><td>Thời điểm request được gửi, tính bằng milisecond.</td></tr></tbody></table>
