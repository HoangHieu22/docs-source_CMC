# Gửi tin Tư vấn theo mẫu yêu cầu thông tin người dùng

{% hint style="info" %}
**Lưu ý:**

* Đối với các API sử dụng cho Shop thì `API key:`[`<api_key>`](../../shop/tai-khoan.md#api-key)`.`Thông tin base\_url của [Shop](../../shop/tai-khoan.md)
* Đối với các API sử dụng cho Partner thì `API key:`[`<shop_key>`](../../partner/su-dung.md#ket-noi-lan-thu-hai-tro-di)`.`Thông tin base\_url của [Partner](../../partner/tai-khoan.md)
{% endhint %}

{% openapi src="../../../.gitbook/assets/Zalo-API__( v1 shop.Zalo--- BASE_URL.Zalo).json" path="$BASE_URL.Zalo/RequestUserInfo" method="post" %}
[Zalo-API__( v1 shop.Zalo--- BASE_URL.Zalo).json](<../../../.gitbook/assets/Zalo-API__( v1 shop.Zalo--- BASE_URL.Zalo).json>)
{% endopenapi %}

**Request:**

```json
curl --location 'BASE_URL.Zalo/RequestUserInfo' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "oa_id": "string",
  "zl_user_id": "string"
}'
```

**Response:**

```json
{
  "updated": 0
}
```

**Cấu trúc body của request**

| Tham số      | Kiểu dữ liệu | Mô tả              |
| ------------ | ------------ | ------------------ |
| oa\_id       | string       | ID của OA          |
| zl\_user\_id | string       | ID người dùng Zalo |
