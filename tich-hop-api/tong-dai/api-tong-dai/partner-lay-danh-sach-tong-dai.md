---
description: API này cho phép Partner lấy danh sách tổng đài đã tạo trước đó
---

# Partner lấy danh sách tổng đài

{% hint style="info" %}
Lưu ý:&#x20;

* Vui lòng sử dụng [`<api_key>`](../../partner/tai-khoan.md)mà CMC Telecom đã cung cấp trước đó. Thông tin base\_url của [Partner](../../partner/tai-khoan.md)
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger.json" path="$BASE_URL.CMCtelecom/GetPartnerTenantList" method="post" %}
[swagger.json](../../../.gitbook/assets/swagger.json)
{% endopenapi %}

Request

```json
curl --location '/$BASE_URL.CMCtelecom/GetPartnerTenantList' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--data '{
  "filter": {
    "name": "<string>",
    "owner_id": "<int64>"
  },
  "paging": {
    "after": "<string>",
    "before": "<string>",
    "limit": "<integer>",
    "sort": "<string>"
  }
}'
```

Respone

<pre class="language-json"><code class="lang-json">{
"paging": {
<strong> "after": "string",
</strong> "before": "string",
 "limit": 0,
 "next": "string",
 "prev": "string",
 "sort": "string"
},
"tenants": [
{
 "connection_id": "string",
 "connection_method": "unknown",
 "created_at": "2019-08-24T14:15:22Z",
<strong> "domain": "string",
</strong> "id": "string",
 "name": "string",
 "owner_id": "string",
 "status": "Z",
 "updated_at": "2019-08-24T14:15:22Z"
}
]
}
</code></pre>

**Cấu trúc thuộc tính dữ liệu trả về:**

| Tham số            | Kiểu dữ liệu       | Mô tả                                                                                                                                                                                                                                                           |
| ------------------ | ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| connection\_id     | string\<int64>     | ID phiên kết nối                                                                                                                                                                                                                                                |
| connection\_method | string             | Phương thức kết nối                                                                                                                                                                                                                                             |
| created\_at        | string\<date-time> | Thời gian khởi tạo                                                                                                                                                                                                                                              |
| domain             | string             | Domain của tổng đài                                                                                                                                                                                                                                             |
| id                 | string\<int64>     | ID của tổng đài                                                                                                                                                                                                                                                 |
| name               | string             | Tên của tổng đài                                                                                                                                                                                                                                                |
| owner\_id          | string\<int64>     | ID người quản lý                                                                                                                                                                                                                                                |
| status             | string             | <p>Trạng thái</p><p><mark style="color:red;"><strong><code>Z</code></strong></mark>: Mới tạo </p><p><mark style="color:red;"><strong><code>P</code></strong></mark>: Enable </p><p><mark style="color:red;"><strong><code>N</code></strong></mark>: Disable</p> |
| updated\_at        | string\<date-time> | Ngày cập nhật                                                                                                                                                                                                                                                   |

