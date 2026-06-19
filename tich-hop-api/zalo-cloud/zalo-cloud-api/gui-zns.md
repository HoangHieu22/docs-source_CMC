# Gửi ZNS

{% hint style="info" %}
**Lưu ý:**

* Đối với các API sử dụng cho Shop thì `API key:`[`<api_key>`](../../shop/tai-khoan.md#api-key)`.`Thông tin base\_url của [Shop](../../shop/tai-khoan.md)
* Đối với các API sử dụng cho Partner thì `API key:`[`<shop_key>`](../../partner/su-dung.md#ket-noi-lan-thu-hai-tro-di)`.`Thông tin base\_url của [Partner](../../partner/tai-khoan.md)
{% endhint %}

{% openapi-operation spec="cmc-organiztion-api" path="$BASE_URL.Zalo/SendZNS" method="post" %}
[OpenAPI cmc-organiztion-api](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/8ef3077b07f7c17d11cef0b1581857aeb53feed1d6879df845019152499797e9.txt?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=dce48141f43c0191a2ad043a6888781c%2F20260619%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20260619T123806Z&X-Amz-Expires=172800&X-Amz-Signature=d8fe4b72d1344c2853e05a484ef93326aa8ab1f237727f2c8c5bb6e46130d2bb&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

**Request:**

```json
curl --location '$BASE_URL.Zalo/SendZNS' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "mode": "unknown",
  "oa_id": "string",
  "phone": "string",
  "sending_mode": "unknown",
  "template_data": {
    "property1": "string",
    "property2": "string"
  },
  "template_id": "<int>",
  "tracking_id": "<string>"
}'
```

**Response:**

```json
{
  "campaign_id": "string",
  "created_at": "2019-08-24T14:15:22Z",
  "delivery_status": "unknown",
  "delivery_time": "2019-08-24T14:15:22Z",
  "error_code": 0,
  "error_message": "string",
  "fee_main": 0,
  "fee_token": 0,
  "id": "string",
  "is_charged": true,
  "journey_id": "string",
  "is_development": true,
  "msg_id": "string",
  "oa_id": "string",
  "phone": "string",
  "sent_time": "2019-08-24T14:15:22Z",
  "sending_mode": "unknown",
  "shop_id": "string",
  "status": "Z",
  "template_data": {
    "property1": "string",
    "property2": "string"
  },
  "template_id": 0,
  "timeout": 0,
  "tracking_id": "string",
  "type": "unknown",
  "updated_at": "2019-08-24T14:15:22Z",
  "user_id": "string"
}
```

**Cấu trúc body của request**

<table><thead><tr><th width="136.87880452473956">Tham số</th><th width="102.09088134765625">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>mode</td><td>string</td><td><p><strong>Enum: "unknown" "development"</strong> <strong>development</strong>: Khi có nhu cầu gửi thử mẫu ZNS để kiểm tra trước khi gửi chính thức, bạn có thể gọi lệnh ZNS API ở chế độ development. Chế độ development chỉ hỗ trợ gửi thử mẫu ZNS đến quản trị viên của ứng dụng hoặc quản trị viên của OA.</p><p>Nếu tham số mode không được truyền, mặc định <strong>mode = unknown</strong></p></td></tr><tr><td>oa_id</td><td>int64</td><td>ID của OA</td></tr><tr><td>template_id</td><td>int</td><td>ID của mẫu tin</td></tr><tr><td>sending_mode</td><td>string</td><td>Chế độ gửi:</td></tr><tr><td>phone</td><td>string</td><td>Số điện thoại người nhận</td></tr><tr><td>template_data</td><td>object</td><td><p>Các thuộc tính của mẫu tin mà bạn đã đăng ký với Zalo</p><p>Lưu ý: Cấu trúc template_data được quy định riêng ứng với từng mẫu tin</p></td></tr><tr><td>tracking_id</td><td>string</td><td>Mã số đánh dấu lần gọi API của bạn, do bạn định nghĩa. Bạn có thể dùng tracking_id để đối soát mà không phụ thuộc vào message_id của CMC Telecom cung cấp.</td></tr></tbody></table>

<table><thead><tr><th width="116">Giá trị </th><th width="165">Tên chế độ gửi </th><th width="274.54541015625">Mô tả</th></tr></thead><tbody><tr><td>"unknown"</td><td>Không xác định</td><td>Không xác định</td></tr><tr><td>"default"</td><td>Gửi thường</td><td>Tin ZNS được gửi theo cơ chế thông thường</td></tr><tr><td>"tag3"</td><td>Gửi vượt hạn mức</td><td>Cơ chế cho phép OA gửi tin ZNS tag 3 vượt hạn mức<br>Lưu ý: Chế độ Gửi vượt hạn mức (sending_mode = "tag3") chỉ áp dụng cho các OA được whitelist.</td></tr></tbody></table>

**Cấu trúc thuộc tính dữ liệu trả về**

<table><thead><tr><th width="139.78786214192706">Tham số</th><th width="166.0908203125">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>id</td><td>int64</td><td>ID tin nhắn trên hệ thống của CMC Telecom</td></tr><tr><td>shop_id</td><td>int64</td><td>ID cửa hàng trên hệ thống của CMC Telecom</td></tr><tr><td>user_id</td><td>int64</td><td>ID người gửi tin trên hệ thống của CMC Telecom</td></tr><tr><td>campaign_id</td><td>int64</td><td>ID của chiến dịch</td></tr><tr><td>delivery_status</td><td>string</td><td><p><mark style="color:red;"><strong><code>Unkown</code></strong></mark>: Không xác định</p><p><mark style="color:red;"><strong><code>Received</code></strong></mark>: Đã nhận <br><mark style="color:red;"><strong><code>Seen</code></strong></mark>: Đã xem </p></td></tr><tr><td>delivery_time</td><td>string&#x3C;date-time></td><td>Thời gian thiết bị của người dùng nhận được thông báo ZNS</td></tr><tr><td>error_code</td><td>int</td><td>Mã lỗi</td></tr><tr><td>error_message</td><td>string</td><td>Thông báo lỗi</td></tr><tr><td>fee_main</td><td>int</td><td>Phí chính</td></tr><tr><td>fee_token</td><td>int</td><td>Phí khởi tạo token</td></tr><tr><td>is_charged</td><td>boolean</td><td><p><mark style="color:red;"><strong><code>True</code></strong></mark>: Tin ZNS được tính phí</p><p><mark style="color:red;"><strong><code>False</code></strong></mark>: Tin ZNS không được tính phí</p></td></tr><tr><td>is_development</td><td>boolean </td><td><p><mark style="color:red;"><strong><code>True</code></strong></mark>: Tin ZNS ở chế độ phát triển thử nghiệm</p><p><mark style="color:red;"><strong><code>False</code></strong></mark>: Tin ZNS không ở chế độ phát triển thử nghiệm</p></td></tr><tr><td>journey_id</td><td>string</td><td>ID của journey</td></tr><tr><td>msg_id</td><td>string</td><td>ID của thông báo ZNS</td></tr><tr><td>type</td><td>string</td><td><p><mark style="color:red;"><strong><code>template</code></strong></mark>: ZNS thường</p><p><mark style="color:red;"><strong><code>journey</code></strong></mark>: ZNS  journey</p></td></tr><tr><td>status</td><td>string</td><td>Trạng thái<br><mark style="color:red;"><strong><code>Z</code></strong></mark>: Mới tạo<br><mark style="color:red;"><strong><code>P</code></strong></mark>: Enable<br><mark style="color:red;"><strong><code>N</code></strong></mark>: Disable</td></tr><tr><td>template_data</td><td>object</td><td>Tham số tin nhắn</td></tr><tr><td>phone</td><td>string</td><td>Số điện thoại người nhận</td></tr><tr><td>sent_time</td><td>string&#x3C;date-time></td><td>Thời gian gửi thông báo ZNS</td></tr><tr><td>sending_mode</td><td>string</td><td><p>Bao gồm giá trị:</p><ul><li>"unknown": Không xác định</li><li>"default": tin ZNS được gửi theo cơ chế thông thường</li><li>"tag3": tin ZNS được gửi theo cơ chế vượt hạn </li></ul></td></tr><tr><td>template_id</td><td>integer</td><td>ID của mẫu tin</td></tr><tr><td>timeout</td><td>integer</td><td>Thời gian tối đa mà hệ thống xử lý yêu cầu</td></tr><tr><td>tracking_id</td><td>string</td><td>Mã số đánh dấu lần gọi API của bạn, do bạn định nghĩa. Bạn có thể dùng tracking_id để đối soát mà không phụ thuộc vào message_id của CMC Telecom cung cấp.</td></tr><tr><td>updated_at</td><td>string&#x3C;date-time></td><td>Ngày cập nhật</td></tr><tr><td>created_at</td><td>string&#x3C;date-time></td><td>Ngày tạo</td></tr></tbody></table>
