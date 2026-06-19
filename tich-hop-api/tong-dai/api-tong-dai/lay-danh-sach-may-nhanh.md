# Lấy danh sách máy nhánh

{% hint style="info" %}
**Lưu ý:**

* Đối với các API sử dụng cho Shop thì `API key:`[`<api_key>`](../../shop/tai-khoan.md#api-key)`.`Thông tin base\_url của [Shop](../../shop/tai-khoan.md)
* Đối với các API sử dụng cho Partner thì `API key:`[`<shop_key>`](../../partner/su-dung.md#ket-noi-lan-thu-hai-tro-di)`.`Thông tin base\_url của [Partner](../../partner/tai-khoan.md)
{% endhint %}

API dùng để lấy danh sách máy nhánh đã được khởi tạo

### Lấy danh sách máy nhánh <a href="#lay-thong-tin-may-nhanh" id="lay-thong-tin-may-nhanh"></a>

{% openapi src="../../../.gitbook/assets/swagger_partner_v2.json" path="$BASE_URL.CMCtelecom/GetExtensions" method="post" %}
[swagger_partner_v2.json](../../../.gitbook/assets/swagger_partner_v2.json)
{% endopenapi %}

**Headers**

| Name           | Type   | Description      |
| -------------- | ------ | ---------------- |
| Content-Type\* |        | application/json |
| Authorization  | String | Bearer $API\_KEY |

200: OK

```json
{
  "extensions": [
    {
      "account_id": "string",
      "created_at": "2019-08-24T14:15:22Z",
      "expires_at": "2019-08-24T14:15:22Z",
      "extension_number": "string",
      "extension_password": "string",
      "hotline_id": "string",
      "id": "string",
      "state": "Z",
      "subscription_id": "string",
      "tenant_domain": "string",
      "tenant_id": "string",
      "updated_at": "2019-08-24T14:15:22Z",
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

**Request**

```json
curl --request POST \
  --url $BASE_URL.CMCtelecom/GetExtensions \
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
    "extensions": [
        {
            "id": "1341774216891066117",
            "user_id": "0",
            "account_id": "1259583697949455745",
            "extension_number": "107",
            "extension_password": "",
            "tenant_id": "1259585067728984007",
            "tenant_domain": "",
            "hotline_id": "1296512517170432451",
            "created_at": "2024-05-07T07:58:29.843654Z",
            "updated_at": "2024-05-07T07:58:29.843654Z",
            "expires_at": "2024-06-06T07:58:29.811713Z",
            "subscription_id": "1341774216823025419",
            "state": "Z"
        }
    ],
    "paging": {
        "before": "",
        "after": ".",
        "limit": 1,
        "sort": "",
        "prev": "Ep7wio6R5wUBAAYX2I03Msb7",
        "next": "Ep7wio6R5wUBAAYX2I03Msb7"
    }
}
```

* Giải thích một số fields ở kết quả trả về:

| Tên trường          | Kiểu dữ liệu | Mô tả                                                    |
| ------------------- | ------------ | -------------------------------------------------------- |
| id                  | string       | ID máy nhánh                                             |
| extension\_number   | string       | Số máy nhánh                                             |
| extension\_password | string       | Mật khẩu máy nhánh                                       |
| tenant\_domain      | string       | Domain tổng đài                                          |
| hotline\_id         | string       | ID hotline được gán cho máy nhánh                        |
| created\_at         | string       | Ngày khởi tạo máy nhánh                                  |
| expires\_at         | string       | Ngày hết hạn máy nhánh (VD: "2021-03-10T17:07:19+07:00") |

