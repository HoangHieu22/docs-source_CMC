# Sự kiện người dùng bỏ quan tâm Official Account

```json
"{
  "oa_id": "2607422273982216036",
  "follower": {
  "id": "2269534183882639390"
  },
  "event_name": "unfollow",
  "source": "unfollow",
  "app_id": "663461135417947644",
  "timestamp": "1732085636707"
}"
```

#### Mô tả thuộc tính data <a href="#mo-ta-thuoc-tinh" id="mo-ta-thuoc-tinh"></a>

<table data-header-hidden><thead><tr><th width="117.800048828125"></th><th width="122.79998779296875"></th><th></th></tr></thead><tbody><tr><td>Thuộc tính</td><td>Kiểu dữ liệu</td><td>Mô tả</td></tr><tr><td>oa_id</td><td>String</td><td>Official Account Id mà user đã quan tâm/bỏ quan tâm</td></tr><tr><td>follower</td><td>Json Object</td><td><p>Trong đó:</p><p>·        “id”: Id của User quan tâm/bỏ quan tâm Official Account</p></td></tr><tr><td>event_name</td><td>String</td><td><p>Xác định loại event, gồm các giá trị sau:</p><p>· event _name=”unfollow”: Người dùng bỏ quan tâm Official Account</p></td></tr><tr><td>source</td><td>String</td><td><p>Xác định cách thức người dùng quan tâm Official Account:</p><p>· oa_profile: Người dùng nhấn nút quan tâm trên trang chủ của Official Account</p><p>· message_invite: Người dùng nhấn đồng ý trên tin nhắn mời quan tâm</p><p>· social_plugin: Người dùng nhấn nút quan tâm của social_plugin </p></td></tr><tr><td>app_id</td><td>String</td><td>Id của ứng dụng bên thứ 3</td></tr><tr><td>timestamp</td><td>String</td><td>Thời điểm request được gửi, tính bằng milisecond</td></tr></tbody></table>
