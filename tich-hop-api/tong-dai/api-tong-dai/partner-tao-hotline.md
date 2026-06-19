---
description: API này cho phép Partner thêm mới hotline trên hệ thống
---

# Partner tạo hotline

{% hint style="info" %}
Lưu ý:&#x20;

* Vui lòng sử dụng [`<api_key>`](../../partner/tai-khoan.md)mà CMC Telecom đã cung cấp trước đó. Thông tin base\_url của [Partner](../../partner/tai-khoan.md)
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger.json" path="$BASE_URL.CMCtelecom/PartnerAddHotline" method="post" %}
[swagger.json](../../../.gitbook/assets/swagger.json)
{% endopenapi %}

Request:

```json
curl --location '/$BASE_URL.CMCtelecom/PartnerAddHotline' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "description": "<string>",
  "hotline": "<string>",
  "is_free_charge": true,
  "name": "<string>",
  "network": "mobifone",
  "owner_id": "<string>"
}'
```

**Response:**

```json
{
  "connection_id": "string",
  "connection_method": "unknown",
  "created_at": "2019-08-24T14:15:22Z",
  "description": "string",
  "hotline": "string",
  "id": "string",
  "is_free_charge": true,
  "name": "string",
  "network": "unknown",
  "owner_id": "string",
  "status": "Z",
  "updated_at": "2019-08-24T14:15:22Z"
}
```

**Cấu trúc body của request:**

| Tham số                                                    | Kiểu dữ liệu                  | Mô tả                                                                           |
| ---------------------------------------------------------- | ----------------------------- | ------------------------------------------------------------------------------- |
| description                                                | string                        | Mô tả hotline                                                                   |
| <p>hotline <br><mark style="color:red;">require</mark></p> | string                        | Số hotline muốn tạo                                                             |
| is\_free\_charge                                           | boolean                       | **`true`**: không kiểm tra số dư khi gọi **`false`**: kiểm tra số dư khi gọi    |
| <p>name <br><mark style="color:red;">required</mark></p>   | string                        | Tên hotline                                                                     |
| network                                                    | string (tcMobileNetwork) Enum | Nhà mạng **`unknown`** **`mobifone`** **`vinaphone`** **`viettel`** **`other`** |

**Cấu trúc thuộc tính dữ liệu trả về:**

| Tham số            | Kiểu dữ liệu       | Mô tả                                                                                                                                      |
| ------------------ | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ |
| connection\_id     | string\<int64>     | ID phiên kết nối                                                                                                                           |
| connection\_method | string             | Phương thức kết nối                                                                                                                        |
| created\_at        | string\<date-time> | Thời gian khởi tạo                                                                                                                         |
| description        | string             | Mô tả hotline                                                                                                                              |
| hotline            | string\<int64>     | Số hotline                                                                                                                                 |
| id                 | string\<int64>     | ID của hotline                                                                                                                             |
| is\_free\_charge   | boolean            | <p><strong><code>true</code></strong>: không kiểm tra số dư khi gọi </p><p><strong><code>false</code></strong>: kiểm tra số dư khi gọi</p> |
| name               | string             | Tên hotline                                                                                                                                |
| network            | string             | Nhà mạng **`unknown`** **`mobifone`** **`vinaphone`** **`viettel`** **`other`**                                                            |
| owner\_id          | string\<int64>     | ID người quản lý                                                                                                                           |
| status             | string             | Trạng thái **`Z`**: Mới tạo **`P`**: Enable **`N`**: Disable                                                                               |
| updated\_at        | string\<date-time> | Ngày cập nhật                                                                                                                              |
