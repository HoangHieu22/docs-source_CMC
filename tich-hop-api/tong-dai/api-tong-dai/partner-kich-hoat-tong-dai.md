---
description: >-
  Để gắn hotline hoặc thêm mới máy nhánh thì tổng đài cần phải được kích hoạt.
  API này cho phép Partner kích hoạt tổng đài.
---

# Partner kích hoạt tổng đài

{% hint style="info" %}
Lưu ý:&#x20;

* Vui lòng sử dụng [`<api_key>`](../../partner/tai-khoan.md)mà CMC Telecom đã cung cấp trước đó. Thông tin base\_url của [Partner](../../partner/tai-khoan.md)
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger.json" path="$BASE_URL.CMCtelecom/PartnerActivateTenant" method="post" %}
[swagger.json](../../../.gitbook/assets/swagger.json)
{% endopenapi %}

Request:

```json
curl --location '/$BASE_URL.CMCtelecom/PartnerActivateTenant' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "hotline_id": "<string>",
  "connection_id": "<string>",
  "owner_id": "<string>",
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

| Tham số                                                                        | Kiểu dữ liệu | Mô tả                                                                                        |
| ------------------------------------------------------------------------------ | ------------ | -------------------------------------------------------------------------------------------- |
| <p>connection_id require</p><p><mark style="color:red;">require</mark><br></p> | string       | ID phiên kết nối (thông tin này có được ở bước tạo tổng đài hoặc API lấy danh sách tổng đài) |
| hotline\_id                                                                    | string       | ID hotline                                                                                   |
| <p>owner_id require<br><mark style="color:red;">require</mark></p>             | string       | ID người quản lý (thông tin này có được ở bước tạo tổng đài hoặc API lấy danh sách tổng đài) |
|                                                                                |              |                                                                                              |
| <p>tenant_id require<br><mark style="color:red;">require</mark></p>            | string       | ID của tổng đài (thông tin này có được ở bước tạo tổng đài hoặc API lấy danh sách tổng đài)  |
