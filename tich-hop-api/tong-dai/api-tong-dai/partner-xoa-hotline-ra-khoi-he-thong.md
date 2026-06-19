---
description: API này cho phép Partner xóa hotline ra khỏi hệ thống.
---

# Partner xóa hotline ra khỏi hệ thống

{% hint style="info" %}
Lưu ý:&#x20;

* Vui lòng sử dụng [`<api_key>`](../../partner/tai-khoan.md)mà CMC Telecom đã cung cấp trước đó. Thông tin base\_url của [Partner](../../partner/tai-khoan.md)
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger.json" path="$BASE_URL.CMCtelecom/PartnerRemoveHotline" method="post" %}
[swagger.json](../../../.gitbook/assets/swagger.json)
{% endopenapi %}

**Request:**

```powershell
curl --location '/$BASE_URL.CMCtelecom/PartnerRemoveHotline' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "id": "<string>"
}'
```

**Response:**

```json
{
  "removed": 0
}
```

**Cấu trúc của body request:**

| Tham số                                                      | Kiểu dữ liệu | Mô tả      |
| ------------------------------------------------------------ | ------------ | ---------- |
| <p>id require<br><mark style="color:red;">require</mark></p> | string       | ID hotline |
