---
description: API này dùng để lấy danh sách nhân viên đã được tạo trước đó.
---

# Lấy danh sách nhân viên

{% hint style="info" %}
**Lưu ý:**

* Đối với các API sử dụng cho Shop thì `API key:`[`<api_key>`](../../shop/tai-khoan.md#api-key)`.`Thông tin base\_url của [Shop](../../shop/tai-khoan.md)
* Đối với các API sử dụng cho Partner thì `API key:`[`<shop_key>`](../../partner/su-dung.md#ket-noi-lan-thu-hai-tro-di)`.`Thông tin base\_url của [Partner](../../partner/tai-khoan.md)
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger_partner_v2.json" path="$BASE_URL.Shop/GetAccountUsers" method="post" %}
[swagger_partner_v2.json](../../../.gitbook/assets/swagger_partner_v2.json)
{% endopenapi %}

**Request:**

```json
curl --location '$BASE_URL.Shop/GetAccountUsers' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API-KEY' \
--data '{
  "filter": {
    "extension_number": "<string>",
    "has_extension": "<boolean>",
    "name": "<string>",
    "phone": "<string>",
    "user_ids": [
      "<int64>",
      "<int64>"
    ]
  },
  "paging": {
    "after": "<string>",
    "before": "<string>",
    "limit": "<integer>",
    "sort": "<string>"
  }
}'
```

**Response:**

```json
{
  "account_users": [
    {
      "account_id": "string",
      "deleted": true,
      "department_id": "string",
      "email": "string",
      "full_name": "string",
      "permissions": [
        "string"
      ],
      "phone": "string",
      "position": "string",
      "roles": [
        "string"
      ],
      "short_name": "string",
      "user_id": "string"
    }
  ],
  "paging": {
    "after": "string",
    "before": "string",
    "limit": 0,
    "next": "string",
    "prev": "string",
    "sort": "string"
  }
}
```

**Cấu trúc body của request:**

<table><thead><tr><th width="211.33333333333331">Tên trường</th><th>Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>extension_number</td><td>string</td><td>Số máy nhánh</td></tr><tr><td>has_extension</td><td>boolean</td><td><p><mark style="color:red;"><strong><code>True</code></strong></mark></p><p><mark style="color:red;"><strong><code>False</code></strong></mark> </p></td></tr><tr><td>name</td><td>string</td><td>ID nhân viên gán máy nhánh</td></tr><tr><td>phone</td><td>string</td><td>Số điện thoại nhân viên</td></tr><tr><td>user_ids</td><td>array of int64</td><td>ID của nhân viên</td></tr></tbody></table>

**Cấu trúc thuộc tính dữ liệu trả về:**

<table><thead><tr><th width="248.33333333333331">Tham số</th><th width="188">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>account_id</td><td>int64</td><td>ID tài khoản chủ shop</td></tr><tr><td>deleted</td><td>boolean</td><td><p><mark style="color:red;"><strong><code>True</code></strong></mark></p><p><mark style="color:red;"><strong><code>False</code></strong></mark> </p></td></tr><tr><td>email</td><td>string</td><td>Địa chỉ email</td></tr><tr><td>full_name</td><td>string</td><td>Tên nhân viên</td></tr><tr><td>phone</td><td>string</td><td>Số điện thoại nhân viên</td></tr><tr><td>user_id</td><td>int64</td><td>ID của nhân viên</td></tr></tbody></table>
