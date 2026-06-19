# Sự kiện OA gửi yêu cầu thực hiện cuộc gọi đến người dùng / yêu cầu đã hết hạn

```json
"{
  "oa_id": "2607422273982216036",
  "create_time": ""1731904989482",
  "request_type": "SENT",
  "phone": "84344127555",
  "event_name": "oa_send_consent",
  "expired_time": "1734496989482",
  "app_id": "663461135417947644",
  "timestamp": "1731904989311"
}"
```

#### Mô tả thuộc tính data <a href="#mo-ta-thuoc-tinh" id="mo-ta-thuoc-tinh"></a>

<table data-header-hidden><thead><tr><th width="136.20001220703125">Thuộc tính</th><th width="170">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>event_name</td><td>String</td><td>Thuộc tính xác định loại event.</td></tr><tr><td>oa_id</td><td>String</td><td>Id của Official Account.</td></tr><tr><td>phone</td><td>String</td><td>Số điện thoại của User nhận yêu cầu.</td></tr><tr><td>request_type</td><td>String</td><td><p>Mô tả yêu cầu:</p><p>· SENT: Yêu cầu vừa được gửi đi</p><p>· EXPIRED: Yêu cầu đã hết hạn</p></td></tr><tr><td>create_time</td><td>String</td><td>Thời gian người dùng trả lời yêu cầu, tính bằng milisecond.</td></tr><tr><td>expired_time</td><td>String</td><td>Thời gian tối đa mà OA có quyền thực hiện cuộc gọi đến user, tính bằng milisecond.</td></tr><tr><td>app_id</td><td>String</td><td>Id ứng dụng.</td></tr><tr><td>timestamp</td><td>String</td><td>Thời điểm request được gửi, tính bằng milisecond.</td></tr></tbody></table>
