---
description: API này cho phép Partner gán hotline vào tổng đài
---

# Partner gán hotline vào tổng đài

{% hint style="info" %}
Lưu ý:&#x20;

* Vui lòng sử dụng [`<api_key>`](../../partner/tai-khoan.md)mà CMC Telecom đã cung cấp trước đó. Thông tin base\_url của [Partner](../../partner/tai-khoan.md)
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger.json" path="$BASE_URL.CMCtelecom/PartnerAddHotlineToTenant" method="post" %}
[swagger.json](../../../.gitbook/assets/swagger.json)
{% endopenapi %}

**Request:**

```json
curl --location '/$BASE_URL.CMCtelecom/PartnerAddHotlineToTenant' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "hotline_id": "<string>",
  "tenant_id": "<string>"
}'
```

**Response:**

```json
{
  "updated": 0
}
```

**Cấu trúc của body request:**

| Tham số                                                              | Kiểu dữ liệu | Mô tả           |
| -------------------------------------------------------------------- | ------------ | --------------- |
| <p>hotline_id require<br><mark style="color:red;">require</mark></p> | string       | ID hotline      |
| <p>tenant_id require<br><mark style="color:red;">require</mark></p>  | string       | ID của tổng đài |
