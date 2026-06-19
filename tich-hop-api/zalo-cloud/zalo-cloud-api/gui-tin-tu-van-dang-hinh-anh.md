# Gửi tin tư vấn dạng hình ảnh

{% hint style="info" %}
**Lưu ý:**

* Đối với các API sử dụng cho Shop thì `API key:`[`<api_key>`](../../shop/tai-khoan.md#api-key)`.`Thông tin base\_url của [Shop](../../shop/tai-khoan.md)
* Đối với các API sử dụng cho Partner thì `API key:`[`<shop_key>`](../../partner/su-dung.md#ket-noi-lan-thu-hai-tro-di)`.`Thông tin base\_url của [Partner](../../partner/tai-khoan.md)
{% endhint %}

{% openapi-operation spec="15-05-2025" path="/v1/shop.Zalo/OASendImage" method="post" %}
[OpenAPI 15-05-2025](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/2853a19b917527e21597519d2329ad25298816f96c86df93ae40d6e83d6147b0.txt?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=dce48141f43c0191a2ad043a6888781c%2F20260619%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20260619T123806Z&X-Amz-Expires=172800&X-Amz-Signature=7ee883bbea756614dcdbd9dfb68c3b4fb70ef90132d4c330d133ecc40a3c5500&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

**Request:**

```json
curl --location 'BASE_URL.Zalo/OASendImage' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "message": {
    "attachment_id": "string",
    "image_url": "string"
  },
  "oa_id": "string",
  "recipient": {
    "user_id": "string"
  }
}'
```

**Response:**

```json
{
  "direction": "in",
  "msg_id": "string",
  "oa_id": "string",
  "quota": {
    "expired_date": "string",
    "owner_id": "string",
    "owner_type": "string",
    "quota_type": "string",
    "remain": "string",
    "total": "string"
  },
  "recipient_id": "string",
  "sender_id": "string",
  "shop_id": "string",
  "type": "unknown",
  "user_id": "string",
  "wl_partner_id": "string",
  "zl_user_id": "string"
}
```

**Cấu trúc body của request**

| Tham số        | Kiểu dữ liệu | Mô tả                                    |
| -------------- | ------------ | ---------------------------------------- |
| attachment\_id | string       | ID hình ảnh, có được khi dùng API upload |
| image\_url     | string       | URL hình ảnh                             |
| oa\_id         | int64        | ID của OA                                |
| user\_id       | string       | ID người dùng Zalo                       |

**Cấu trúc thuộc tính dữ liệu trả về**

<table><thead><tr><th width="234.33333333333331">Tham số</th><th width="191">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>direction</td><td>string (nzMessageDirection)</td><td><mark style="color:red;"><strong><code>in</code></strong></mark><br><mark style="color:red;"><strong><code>out</code></strong></mark></td></tr><tr><td>msg_id</td><td>string</td><td>ID của thông báo</td></tr><tr><td>oa_id</td><td>string</td><td>ID của OA</td></tr><tr><td>expired_date</td><td>string</td><td>Ngày hết hạn sử dụng tin Tư vấn miễn phí theo gói dịch vụ OA</td></tr><tr><td>remain</td><td>string</td><td><ul><li>Số lượt gửi tin tin Tư vấn miễn phí trong hạn mức 8 tin 48 giờ còn lại (Tin gửi ra là tin trong khung 8 tin 48h - “reply”)</li><li>Số lượt gửi tin Tư vấn miễn phí theo gói dịch vụ OA còn lại (Tin gửi ra là tin nằm trong hạn mức miễn phí theo gói - “sub_quota”)</li></ul></td></tr><tr><td>total</td><td>string</td><td>Tổng số lượng gửi tin Tư vấn miễn phí theo gói dịch vụ OA</td></tr><tr><td>owner_id</td><td></td><td>ID thực thể sở hữu Quota Package <br>Giá trị: OA ID hoặc App ID</td></tr><tr><td>owner_type</td><td>string</td><td>Thực thể sở hữu Quota Package <br>Giá trị:<br>OA: Thực thể sở hữu là OA<br>App: Thực thể sở hữu là App</td></tr><tr><td>quota_type</td><td>string</td><td>Nguồn quota sử dụng Mang giá trị:<br><strong>“reply”</strong>: Tin gửi ra là tin trong khung 8 tin 48h<br><strong>“sub_quota”</strong>: Tin gửi ra là tin nằm trong hạn mức miễn phí theo gói<br><strong>“purchase_quota”</strong>: Tin gửi ra là tin nằm trong hạn mức gói tính năng lẻ<br><strong>“reward_quota”</strong>: Tin gửi ra là tin nằm trong hạn mức Redeem code</td></tr><tr><td>recipient_id</td><td>string</td><td>ID của người nhận</td></tr><tr><td>sender_id</td><td>string</td><td>ID người gửi</td></tr><tr><td>shop_id</td><td>string</td><td>ID của shop trên CMC Telecom</td></tr><tr><td>type</td><td>string (vqUIDType)</td><td><mark style="color:red;"><strong><code>"unknown" "text" "audio" "video" "photo" "GIF" "link" "file" "sticker" "location" "business_card"</code></strong></mark></td></tr><tr><td>user_id</td><td>string</td><td>ID user trên CMC Telecom</td></tr></tbody></table>
