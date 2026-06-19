---
description: API này dùng để lấy danh sách hotline đã được gắn lên tổng đài.
---

# Lấy danh sách hotline

{% hint style="info" %}
**Lưu ý:**

* Đối với các API sử dụng cho Shop thì `API key:`[`<api_key>`](../../shop/tai-khoan.md#api-key)`.`Thông tin base\_url của [Shop](../../shop/tai-khoan.md)
* Đối với các API sử dụng cho Partner thì `API key:`[`<shop_key>`](../../partner/su-dung.md#ket-noi-lan-thu-hai-tro-di)`.`Thông tin base\_url của [Partner](../../partner/tai-khoan.md)
{% endhint %}

Hỗ trợ API lấy danh sách hotline được khởi tạo gán cho tenant

{% openapi src="../../../.gitbook/assets/swagger_partner_v2.json" path="$BASE_URL.CMCtelecom/GetHotlines" method="post" %}
[swagger_partner_v2.json](../../../.gitbook/assets/swagger_partner_v2.json)
{% endopenapi %}

### Lấy thông tin danh sách hotline <a href="#lay-thong-tin-danh-sach-hotline" id="lay-thong-tin-danh-sach-hotline"></a>

`POST` `$BASE_URL.CMCtelecom/GetHotlines`

**Headers**

| Name           | Type   | Description      |
| -------------- | ------ | ---------------- |
| Content-Type\* |        | application/json |
| Authorization  | String | Bearer $API\_KEY |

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

**Request**

```json
curl --request POST \
  --url $BASE_URL.CMCtelecom/GetHotlines \
  --header 'Content-Type: application/json' \
  --header 'Authorization: Bearer $API_KEY' \
  --data '{
    "paging": {
      "after": "",
      "before": "",
      "limit": 10,
      "sort": ""
    }
  }'
```

**Response**

```json
{
    "hotlines": [
        {
            "id": "1296512517170432451",
            "owner_id": "1259583699478577793",
            "name": "Hotline 1",
            "hotline": "0335830688",
            "network": "unknown",
            "connection_id": "1000632092361806111",
            "connection_method": "direct",
            "created_at": "2023-06-30T02:03:54.50533Z",
            "updated_at": "2023-08-03T02:28:26.75579Z",
            "status": "P",
            "description": "",
            "is_free_charge": true
        }
    ],
    "paging": {
        "before": "",
        "after": ".",
        "limit": 1,
        "sort": "",
        "prev": "Ef4jQ-DKicMBAAX_TzqeTHL7",
        "next": "Ef4jQ-DKicMBAAX_TzqeTHL7"
    }
}
```

* Giải thích một số fields ở kết quả trả về:

| Tên trường  | Kiểu dữ liệu | Mô tả                                                                                                                                                         |
| ----------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| id          | string       | ID hotline                                                                                                                                                    |
| name        | string       | Tên hotline                                                                                                                                                   |
| hotline     | string       | Số hotline                                                                                                                                                    |
| network     | string       | Nhà mạng                                                                                                                                                      |
| created\_at | string       | Ngày khởi tạo máy nhánh                                                                                                                                       |
| update\_at  | string       | Thời gian cập nhật gần nhất                                                                                                                                   |
| status      | string       | <p>Trạng thái</p><p><strong><code>Z</code></strong>: Mới tạo</p><p><strong><code>P</code></strong>: Enable</p><p><strong><code>N</code></strong>: Disable</p> |
