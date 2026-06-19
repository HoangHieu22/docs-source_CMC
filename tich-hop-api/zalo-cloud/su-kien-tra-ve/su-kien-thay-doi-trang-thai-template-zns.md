# Sự kiện thay đổi trạng thái Template ZNS

```json
"{
  "oa_id": "2607422273982216036",
  "reason": "Template đã được duyệt",
  "event_name": "change_template_status",
  "template_id": "405936",
  "app_id": "2224124964638201527",
  "status": {
    "prev_status": "PENDING_REVIEW",
    "new_status": "ENABLE"
  },
  "timestamp": "1738991064377"
}"
```

#### Mô tả thuộc tính data <a href="#mo-ta-thuoc-tinh" id="mo-ta-thuoc-tinh"></a>

<table><thead><tr><th width="140.20001220703125">Thuộc tính</th><th width="120.60003662109375">Kiểu dữ liệu </th><th>Mô tả</th></tr></thead><tbody><tr><td>event_name</td><td>string</td><td>Tên sự kiện<br>Giá trị nhận về: <strong>change_template_status</strong></td></tr><tr><td>oa_id</td><td>string</td><td>ID của OA ủy quyền</td></tr><tr><td>app_id</td><td>string</td><td>ID của App ủy quyền</td></tr><tr><td>template_id</td><td>string</td><td>ID của template ghi nhận thay đổi trạng thái</td></tr><tr><td>status<br></td><td>Json Object</td><td><p>Trong đó:</p><ul><li>new_status: Trạng thái template sau khi cập nhật</li><li>prev_status: Trạng thái trước khi cập nhật</li></ul><p>Các trạng thái bao gồm:</p><ul><li>ENABLE: Trạng thái template được kích hoạt</li><li>PENDING_REVIEW: Trạng thái template chờ duyệt</li><li>DELETE: Trạng thái template bị xóa</li><li>REJECT: Trạng thái template bị từ chối</li><li>DISABLE: Trạng thái template bị hủy kích hoạt</li></ul></td></tr><tr><td>reason</td><td>string</td><td>Lý do thay đổi trạng thái template</td></tr><tr><td>timestamp</td><td>string</td><td>Thời gian hệ thống gửi thông báo</td></tr></tbody></table>
