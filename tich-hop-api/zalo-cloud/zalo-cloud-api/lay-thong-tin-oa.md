---
description: >-
  API này dùng để lấy thông tin của OA như: Chất lượng gửi tin, quota tin ZNS,
  quota tin tag 3 (hậu mãi),....
---

# Lấy thông tin OA

{% hint style="info" %}
**Lưu ý:**

* Đối với các API sử dụng cho Shop thì `API key:`[`<api_key>`](../../shop/tai-khoan.md#api-key)`.`Thông tin base\_url của [Shop](../../shop/tai-khoan.md)
* Đối với các API sử dụng cho Partner thì `API key:`[`<shop_key>`](../../partner/su-dung.md#ket-noi-lan-thu-hai-tro-di)`.`Thông tin base\_url của [Partner](../../partner/tai-khoan.md)
{% endhint %}

{% openapi src="../../../.gitbook/assets/Zalo-API__( v1 shop.Zalo--- BASE_URL.Zalo).json" path="$BASE_URL.Zalo/GetShopOA" method="post" %}
[Zalo-API__( v1 shop.Zalo--- BASE_URL.Zalo).json](<../../../.gitbook/assets/Zalo-API__( v1 shop.Zalo--- BASE_URL.Zalo).json>)
{% endopenapi %}

Request:

<pre class="language-json"><code class="lang-json"><strong>curl --location '/$BASE_URL.Zalo/GetShopOA' \
</strong>--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--data '{
  "oa_id": "string"
}'
</code></pre>

**Response:**

```json
{
  "app_id": "string",
  "avatar": "string",
  "connection_id": "string",
  "connection_method": "unknown",
  "cover": "string",
  "created_at": "2019-08-24T14:15:22Z",
  "current_quality": "unknown",
  "daily_quota": 0,
  "daily_quota_promotion": 0,
  "description": "string",
  "estimated_next_month_promotion_quota": 0,
  "expires_at": "2019-08-24T14:15:22Z",
  "is_verified": true,
  "last_week_quality": "unknown",
  "monthly_promotion_quota": 0,
  "name": "string",
  "oa_id": "string",
  "onwer_id": "string",
  "remaining_monthly_promotion_quota": 0,
  "remaining_quota": 0,
  "shop_id": "string",
  "status": "Z",
  "updated_at": "2019-08-24T14:15:22Z",
  "webhook_url": "string"
}
```

**Cấu trúc body của request**

| Tham số | Kiểu dữ liệu | Mô tả     |
| ------- | ------------ | --------- |
| oa\_id  | int64        | ID của OA |

**Cấu trúc thuộc tính dữ liệu trả về**

| Tham số                                  | Kiểu dữ liệu       | Mô tả                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ---------------------------------------- | ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| app\_id                                  | int64              | ID của ứng dụng                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| avatar                                   | string             | Đường dẫn đến ảnh bìa của OA                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| connection\_id                           | int64              | ID kết nối                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| connection\_method                       | string             | <p>Phương thức kết nối</p><p><mark style="color:red;"><strong><code>unknown</code></strong></mark> <mark style="color:red;"><strong><code>builtin</code></strong></mark> <mark style="color:red;"><strong><code>direct</code></strong></mark></p>                                                                                                                                                                                                                                                                                                                      |
| description                              | string             | Mô tả                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| is\_verified                             | boolean            | <p><mark style="color:red;"><strong><code>True</code></strong></mark>: OA được verify</p><p><mark style="color:red;"><strong><code>False</code></strong></mark>: OA chưa được verify</p>                                                                                                                                                                                                                                                                                                                                                                               |
| name                                     | string             | Tên OA                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| oa\_id                                   | int64              | ID của OA                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| owner\_id                                | int64              | ID của chủ shop trên hệ thống eTelecom                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| shop\_id                                 | int64              | ID của shop trên hệ thống eTelecom                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| status                                   | string             | <p>Trạng thái</p><p><mark style="color:red;"><strong><code>P</code></strong></mark>: Đang kết nối</p><p><mark style="color:red;"><strong><code>N</code></strong></mark>: Ngắt kết nối</p>                                                                                                                                                                                                                                                                                                                                                                              |
| current\_quality                         | string             | <p>Chất lượng gửi thông báo ZNS trong 48 giờ gần nhất của OA.</p><ul><li><mark style="color:red;"><strong>HIGH</strong></mark> - Mức độ chất lượng tốt</li><li><mark style="color:red;"><strong>MEDIUM</strong></mark> - Mức độ chất lượng trung bình</li><li><mark style="color:red;"><strong>LOW</strong></mark> - Mức độ chất lượng kém</li><li><mark style="color:red;"><strong>UNDEFINED</strong></mark> - Mức độ chất lượng OA chưa được xác định (trường hợp OA không gửi thông báo ZNS nào trong khung thời gian đánh giá)</li></ul>                           |
| last\_week\_quality                      | string             | <p>Chất lượng gửi thông báo ZNS trong 7 ngày gần nhất của OA.</p><p>Các giá trị trả về:</p><ul><li><mark style="color:red;"><strong>HIGH</strong></mark> - Mức độ chất lượng tốt</li><li><mark style="color:red;"><strong>MEDIUM</strong></mark> - Mức độ chất lượng trung bình</li><li><mark style="color:red;"><strong>LOW</strong></mark> - Mức độ chất lượng kém</li><li><mark style="color:red;"><strong>UNDEFINED</strong></mark> - Mức độ chất lượng OA chưa được xác định (trường hợp OA không gửi thông báo ZNS nào trong khung thời gian đánh giá)</li></ul> |
| daily\_quota                             | int                | Số thông báo ZNS OA được gửi trong 1 ngày.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| remaining\_quota                         | int                | Số thông báo ZNS OA được gửi trong ngày còn lại.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| daily\_quota\_promotion                  | int                | Số tin ZNS hậu mãi OA được gửi trong ngày. Ghi chú: Từ ngày 1/11, thuộc tính này sẽ trả về giá trị null                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| monthly\_promotion\_quota                | int                | Số tin ZNS hậu mãi OA được gửi trong tháng.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| remaining\_monthly\_promotion\_quota     | int                | Số tin ZNS hậu mãi còn lại OA được gửi trong tháng.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| estimated\_next\_month\_promotion\_quota | int                | Số tin ZNS hậu mãi dự kiến mà OA có thể gửi trong tháng tiếp theo.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| expires\_at                              | string\<date-time> | Thời gian hết hạn của refresh token                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| updated\_at                              | string\<date-time> | Ngày cập nhật                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| created\_at                              | string\<date-time> | Ngày tạo                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
