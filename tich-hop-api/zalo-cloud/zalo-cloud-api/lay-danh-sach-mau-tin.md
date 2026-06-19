# Lấy danh sách mẫu tin

{% hint style="info" %}
**Lưu ý:**

* Đối với các API sử dụng cho Shop thì `API key:`[`<api_key>`](../../shop/tai-khoan.md#api-key)`.`Thông tin base\_url của [Shop](../../shop/tai-khoan.md)
* Đối với các API sử dụng cho Partner thì `API key:`[`<shop_key>`](../../partner/su-dung.md#ket-noi-lan-thu-hai-tro-di)`.`Thông tin base\_url của [Partner](../../partner/tai-khoan.md)
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger_partner_v2.json" path="$BASE_URL.Zalo/ListTemplates" method="post" %}
[swagger_partner_v2.json](../../../.gitbook/assets/swagger_partner_v2.json)
{% endopenapi %}

**Request:**

```json
curl --location '$BASE_URL.Zalo/ListTemplates' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "filter": {
    "date_from": "2023-07-24T14:15:22Z",
    "date_to": "2023-08-02T14:15:22Z"
  },
  "paging": {
    "limit": 50
  }
}'
```

**Response:**

```json
{
  "paging": {
    "after": "string",
    "before": "string",
    "limit": 0,
    "next": "string",
    "prev": "string",
    "sort": "string"
  },
  "templates": [
    {
      "apply_template_quota": true,
      "created_at": "2019-08-24T14:15:22Z",
      "price": 0,
      "template_daily_quota": 0,
      "template_id": 0,
      "template_name": "string",
      "template_params": [
        {
          "accept_null": true,
          "max_length": 0,
          "min_length": 0,
          "name": "string",
          "require": true,
          "type": "string"
        }
      ],
      "template_quality": "unknown",
      "template_remaining_quota": 0,
      "template_status": "unknown",
      "template_tag": "unknown",
      "timeout": 0,
      "type": "unknown",
      "updated_at": "2019-08-24T14:15:22Z"
    }
  ]
}
```

**Cấu trúc body của request**

<table><thead><tr><th width="176.33333333333331">Tham số</th><th width="205">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>oa_id</td><td>int64</td><td>ID của OA</td></tr><tr><td>type</td><td>string</td><td>Enum: <mark style="color:red;"><strong>"unknown" "text" "otp" "table" "rating"</strong></mark></td></tr><tr><td>template_id</td><td>integer</td><td>ID của mẫu tin</td></tr><tr><td>template_name</td><td>string</td><td>Tên mẫu tin</td></tr><tr><td>date_from</td><td>string&#x3C;date-time></td><td>Ngày bắt đầu</td></tr><tr><td>date_to</td><td>string&#x3C;date-time></td><td>Ngày kết thúc</td></tr></tbody></table>

**Cấu trúc thuộc tính dữ liệu trả về**

| Tham số                    | Kiểu dữ liệu       | Mô tả                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| -------------------------- | ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| template\_id               | integer            | ID của mẫu tin                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| template\_name             | string             | Tên của mẫu tin                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| price                      | integer            | Đơn giá của mẫu tin                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| timeout                    | integer            | Thời gian tính phí của mẫu tin                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| apply\_template\_quota     | boolean            | <p><mark style="color:red;"><strong><code>True</code></strong></mark></p><p><mark style="color:red;"><strong><code>False</code></strong></mark> </p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| template\_daily\_quota     | integer            | Số lượng tin ZNS có thể gửi trong 1 ngày                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| template\_quality          | string             | <p><mark style="color:red;"><strong><code>unknown</code></strong></mark>: Không xác định</p><p><mark style="color:red;"><strong><code>UNDEFINED</code></strong></mark>: Mức độ chất lượng OA chưa được xác định (trường hợp OA không gửi thông báo ZNS nào trong khung thời gian đánh giá)<br><mark style="color:red;"><strong><code>LOW</code></strong></mark>: Mức độ chất lượng kém</p><p><mark style="color:red;"><strong><code>MEDIUM</code></strong></mark>: Mức độ chất lượng trung bình<br><mark style="color:red;"><strong><code>HIGH</code></strong></mark>: Mức độ chất lượng cao</p>                                                                                                                                                                                                                                                         |
| template\_remaining\_quota | integer            | Số lượng tin ZNS có thể gửi còn lại trong 1 ngày                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| template\_status           | string             | <p>Trạng thái mẫu tin<br><mark style="color:red;"><strong><code>unknown</code></strong></mark>: Không xác định<br><mark style="color:red;"><strong><code>PENDING_REVIEW</code></strong></mark>: Đang duyệt<br><mark style="color:red;"><strong><code>DISABLE</code></strong></mark>: Bị khóa<br><mark style="color:red;"><strong><code>ENABLE</code></strong></mark>: Đã duyệt<br><mark style="color:red;"><strong><code>REJECT</code></strong></mark>: Bị từ chối</p>                                                                                                                                                                                                                                                                                                                                                                                   |
| template\_tag              | string             | <p>Cấp độ mẫu tin<br><mark style="color:red;"><strong><code>unknown</code></strong></mark>: Không xác định</p><p><mark style="color:red;"><strong><code>OTP</code></strong></mark>: Tin OTP (tag 0)</p><p><mark style="color:red;"><strong><code>IN_TRANSACTION</code></strong></mark>: Xác nhận/Cập nhật thông tin giao dịch (Tag 1)</p><p><mark style="color:red;"><strong><code>POST_TRANSACTION</code></strong></mark>: Hỗ trợ dịch vụ liên quan sau giao dịch (Tag 2)</p><p><mark style="color:red;"><strong><code>ACCOUNT_UPDATE</code></strong></mark>: Cập nhật thông tin tài khoản (Tag 3)</p><p><mark style="color:red;"><strong><code>GENERAL_UPDATE</code></strong></mark>: Thay đổi thông tin dịch vụ (Tag 4)</p><p><mark style="color:red;"><strong><code>FOLLOW_UP</code></strong></mark>: Thông báo ưu đãi đến khách hàng cũ (Tag 5)</p> |
| template\_params           | array object       | Danh sách các thuộc tính của mẫu tin                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| updated\_at                | string\<date-time> | Thời gian cập nhật                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| created\_at                | string\<date-time> | Thời gian tạo                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
