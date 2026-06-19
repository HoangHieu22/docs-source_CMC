---
description: >-
  Để nhân viên có thể nghe gọi trên hệ thống cần tiến hành gán máy nhánh cho
  nhân viên.
---

# Gán máy nhánh nhân viên

{% hint style="info" %}
**Lưu ý:**

* Đối với các API sử dụng cho Shop thì `API key:`[`<api_key>`](../../shop/tai-khoan.md#api-key)`.`Thông tin base\_url của [Shop](../../shop/tai-khoan.md)
* Đối với các API sử dụng cho Partner thì `API key:`[`<shop_key>`](../../partner/su-dung.md#ket-noi-lan-thu-hai-tro-di)`.`Thông tin base\_url của [Partner](../../partner/tai-khoan.md)
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger_partner_v2.json" path="$BASE_URL.CMCtelecom/AssignUserToExtension" method="post" %}
[swagger_partner_v2.json](../../../.gitbook/assets/swagger_partner_v2.json)
{% endopenapi %}

**Request:**

```json
curl --location '$BASE_URL.CMCtelecom/AssignUserToExtension' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "extension_id": "<int64>",
  "user_id": "<int64>"
}'
```

**Response:**

```json
{
  "updated": 0
}
```

**Cấu trúc body của request:**

| Tên trường                                                      | Kiểu dữ liệu | Mô tả            |
| --------------------------------------------------------------- | ------------ | ---------------- |
| <p>extension_id<br><mark style="color:red;">required</mark></p> | int64        | ID của máy nhánh |
| <p>user_id<br><mark style="color:red;">required</mark></p>      | int64        | ID nhân viên     |

**Cấu trúc thuộc tính dữ liệu trả về:**

| Tên trường | Kiểu dữ liệu | Mô tả                                                                                                                                                                         |
| ---------- | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| updated    | int          | <p>Trạng thái<br><mark style="color:red;"><strong><code>0</code></strong></mark>: Thất bại<br><mark style="color:red;"><strong><code>1</code></strong></mark>: Thành công</p> |
