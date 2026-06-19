---
description: API này cho phép Partner gỡ hotline ra khỏi tổng đài.
---

# Partner gỡ hotline ra khỏi tổng đài

{% hint style="info" %}
Lưu ý:&#x20;

* Vui lòng sử dụng [`<api_key>`](../../partner/tai-khoan.md)mà CMC Telecom đã cung cấp trước đó. Thông tin base\_url của [Partner](../../partner/tai-khoan.md)
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger.json" path="$BASE_URL.CMCtelecom/PartnerRemoveHotlineFromTenant" method="post" %}
[swagger.json](../../../.gitbook/assets/swagger.json)
{% endopenapi %}

**Request:**

```json
curl --location '/$BASE_URL.CMCtelecom/PartnerRemoveHotlineFromTenant' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "hotline_id": "<string>",
  "owner_id": "<string>"
}'
```

**Response:**

```json
{
  "removed": 0
}
```

**Cấu trúc của body request:**

| Tham số                                                              | Kiểu dữ liệu | Mô tả            |
| -------------------------------------------------------------------- | ------------ | ---------------- |
| <p>hotline_id require<br><mark style="color:red;">require</mark></p> | string       | ID hotline       |
| <p>owner_id require<br><mark style="color:red;">require</mark></p>   | string       | ID người quản lý |
