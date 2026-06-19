# Gỡ máy nhánh khỏi nhân viên

{% hint style="info" %}
**Lưu ý:**

* Đối với các API sử dụng cho Shop thì `API key:`[`<api_key>`](../../shop/tai-khoan.md#api-key)`.`Thông tin base\_url của [Shop](../../shop/tai-khoan.md)
* Đối với các API sử dụng cho Partner thì `API key:`[`<shop_key>`](../../partner/su-dung.md#ket-noi-lan-thu-hai-tro-di)`.`Thông tin base\_url của [Partner](../../partner/tai-khoan.md)
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger_partner_v2.json" path="$BASE_URL.CMCtelecom/RemoveUserOfExtension" method="post" %}
[swagger_partner_v2.json](../../../.gitbook/assets/swagger_partner_v2.json)
{% endopenapi %}

**Request:**

```json
curl --location '$BASE_URL.CMCtelecom/RemoveUserOfExtension' \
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

<table><thead><tr><th width="255">Tên trường</th><th width="325.3333333333333">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>extension_id</td><td>int64</td><td>ID của máy nhánh</td></tr><tr><td>user_id</td><td>int64</td><td>ID nhân viên</td></tr></tbody></table>

**Cấu trúc thuộc tính dữ liệu trả về:**

| Tên trường | Kiểu dữ liệu | Mô tả                                                                                                                                                                         |
| ---------- | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| updated    | int          | <p>Trạng thái<br><mark style="color:red;"><strong><code>0</code></strong></mark>: Thất bại<br><mark style="color:red;"><strong><code>1</code></strong></mark>: Thành công</p> |
