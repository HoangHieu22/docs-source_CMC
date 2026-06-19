# Tạo máy nhánh

_**Bước 1**_: Bạn cần liên hệ với CMC Telecom để tạo tổng đài trước khi thực hiện các bước này.

_**Bước 2**_: Đăng nhập [CMC Telecom](https://cs-zns-zcc.cmctelecom.vn/register)

_**Bước 3**_: Chọn mục **Nhân viên**, tab **Máy nhánh**. Bấm **Tạo máy nhánh**

**API tạo máy nhánh**

{% hint style="info" %}
**Lưu ý:**

* Đối với các API sử dụng cho Shop thì `API key:`[`<api_key>`](../../shop/tai-khoan.md#api-key)`.`Thông tin base\_url của [Shop](../../shop/tai-khoan.md)
* Đối với các API sử dụng cho Partner thì `API key:`[`<shop_key>`](../../partner/su-dung.md#ket-noi-lan-thu-hai-tro-di)`.`Thông tin base\_url của [Partner](../../partner/tai-khoan.md)
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger_partner_v2.json" path="$BASE_URL.CMCtelecom/CreateExtension" method="post" %}
[swagger_partner_v2.json](../../../.gitbook/assets/swagger_partner_v2.json)
{% endopenapi %}

`POST/v1/shop.CMCtelecom/CreateExtension`

**Request:**

```json
curl --location '$BASE_URL.CMCtelecom/CreateExtension' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "extension_number": 101,
  "hotline_id": "1296121461794938793"
}'
```

**Response Sample:**

```json
{
    "id": "string",
    "user_id": "0",
    "account_id": "string",
    "extension_number": "string",
    "extension_password": "string",
    "tenant_id": "string",
    "tenant_domain": "string",
    "hotline_id": "string",
    "created_at": "2023-08-15T14:42:20.175908+07:00",
    "updated_at": "2023-08-15T14:42:20.326398+07:00",
    "expires_at": "0001-01-01T00:00:00Z",
    "subscription_id": "string",
    "state": "Z"
}
```

| Tên trường          | Kiểu dữ liệu | Mô tả                                                                                                                                                                                                                                                      |
| ------------------- | ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| id                  | string       | ID máy nhánh                                                                                                                                                                                                                                               |
| extension\_number   | string       | Số máy nhánh                                                                                                                                                                                                                                               |
| extension\_password | string       | Mật khẩu máy nhánh                                                                                                                                                                                                                                         |
| tenant\_id          | string       | ID tenant                                                                                                                                                                                                                                                  |
| tenant\_domain      | string       | Domain tenant                                                                                                                                                                                                                                              |
| hotline\_id         | string       | ID của hotline                                                                                                                                                                                                                                             |
| created\_at         | string       | Thời gian tạo máy nhánh                                                                                                                                                                                                                                    |
| updated\_at         | string       | Thời gian cập nhật                                                                                                                                                                                                                                         |
| expires\_at         | string       | Thời gian hết hạn                                                                                                                                                                                                                                          |
| state               | string       | <p>Trạng thái</p><p><mark style="color:red;"><strong><code>Z</code></strong></mark>: Mới tạo <br><mark style="color:red;"><strong><code>P</code></strong></mark>: Còn hạn <br><mark style="color:red;"><strong><code>N</code></strong></mark>: Hết hạn</p> |
