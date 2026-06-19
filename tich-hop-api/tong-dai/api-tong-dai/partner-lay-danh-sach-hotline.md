---
description: API này cho phép Partner lấy danh sách hotline đã tạo trước đó.
---

# Partner lấy danh sách hotline

{% hint style="info" %}
Lưu ý:&#x20;

* Vui lòng sử dụng [`<api_key>`](../../partner/tai-khoan.md)mà CMC Telecom đã cung cấp trước đó. Thông tin base\_url của [Partner](../../partner/tai-khoan.md)
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger.json" path="$BASE_URL.CMCtelecom/GetPartnerHotlineList" method="post" %}
[swagger.json](../../../.gitbook/assets/swagger.json)
{% endopenapi %}

**Request:**

```json
curl --location '/$BASE_URL.CMCtelecom/GetPartnerHotlineList' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "paging": {
    "after": "<string>",
    "before": "<string>",
    "limit": 0,
    "sort": "<string>"
  }
}'
```

**Response:**

```json
{
  "hotlines": [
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

**Cấu trúc thuộc tính dữ liệu trả về:**

| Tham số            | Kiểu dữ liệu       | Mô tả                                                                                                                                                            |
| ------------------ | ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| connection\_id     | string\<int64>     | ID phiên kết nối                                                                                                                                                 |
| connection\_method | string             | Phương thức kết nối                                                                                                                                              |
| created\_at        | string\<date-time> | Thời gian khởi tạo                                                                                                                                               |
| description        | string             | Mô tả hotline                                                                                                                                                    |
| hotline            | string\<int64>     | Số hotline                                                                                                                                                       |
| id                 | string\<int64>     | ID của hotline                                                                                                                                                   |
| is\_free\_charge   | boolean            | <p><strong><code>true</code></strong>: không kiểm tra số dư khi gọi </p><p><strong><code>false</code></strong>: kiểm tra số dư khi gọi</p>                       |
| name               | string             | Tên hotline                                                                                                                                                      |
| network            | string             | Nhà mạng **`unknown`** **`mobifone`** **`vinaphone`** **`viettel`** **`other`**                                                                                  |
| owner\_id          | string\<int64>     | ID người quản lý                                                                                                                                                 |
| status             | string             | <p>Trạng thái </p><p><strong><code>Z</code></strong>: Mới tạo </p><p><strong><code>P</code></strong>: Enable </p><p><strong><code>N</code></strong>: Disable</p> |
| updated\_at        | string\<date-time> | Ngày cập nhật                                                                                                                                                    |
