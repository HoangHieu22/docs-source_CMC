# Kiểm tra khách hàng đã cấp quyền gọi

{% hint style="info" %}
**Lưu ý:**

* Đối với các API sử dụng cho Shop thì `API key:`[`<api_key>`](../../shop/tai-khoan.md#api-key)`.`Thông tin base\_url của [Shop](../../shop/tai-khoan.md)
* Đối với các API sử dụng cho Partner thì `API key:`[`<shop_key>`](../../partner/su-dung.md#ket-noi-lan-thu-hai-tro-di)`.`Thông tin base\_url của [Partner](../../partner/tai-khoan.md)
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger_partner_v2.json" path="$BASE_URL.Zalo/CheckConsent" method="post" %}
[swagger_partner_v2.json](../../../.gitbook/assets/swagger_partner_v2.json)
{% endopenapi %}

**Request:**

```json
curl --location '$BASE_URL.Zalo/CheckConsent' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API-KEY' \
--data '{
  "oa_id": "<int64>",
  "phone": "<string>"
}'
```

**Response:**

```json
{
  "error": 0,
  "expired_time": "2019-08-24T14:15:22Z",
  "message": "string"
}
```

**Cấu trúc body của request**

<table><thead><tr><th width="162.33333333333331">Tham số</th><th width="94">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>oa_id</td><td>int64</td><td>ID của OA</td></tr><tr><td>phone</td><td>string</td><td>Số điện thoại người nhận</td></tr></tbody></table>

**Cấu trúc thuộc tính dữ liệu trả về**

<table><thead><tr><th width="162.33333333333331">Tham số</th><th width="201">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>error_code</td><td>int</td><td>Mã lỗi</td></tr><tr><td>message</td><td>string</td><td>Thông báo lỗi</td></tr><tr><td>expired_time</td><td>string&#x3C;date-time></td><td>Ngày hết hạn</td></tr></tbody></table>
