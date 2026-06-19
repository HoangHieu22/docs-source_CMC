# Lấy thông tin máy nhánh

Sau khi tạo máy nhánh thành công, sử dụng **số máy nhánh** (extension\_number) để lấy thông tin máy nhánh (password, domain ...), nhằm mục đích login và thực hiện cuộc gọi trên máy nhánh này (Tham khảo api [VOIP SDK](../voip-sdk/))

{% hint style="info" %}
**Lưu ý:**

* Đối với các API sử dụng cho Shop thì `API key:`[`<api_key>`](../../shop/tai-khoan.md#api-key)`.`Thông tin base\_url của [Shop](../../shop/tai-khoan.md)
* Đối với các API sử dụng cho Partner thì `API key:`[`<shop_key>`](../../partner/su-dung.md#ket-noi-lan-thu-hai-tro-di)`.`Thông tin base\_url của [Partner](../../partner/tai-khoan.md)
{% endhint %}

### Lấy thông tin máy nhánh <a href="#lay-thong-tin-may-nhanh" id="lay-thong-tin-may-nhanh"></a>

{% openapi src="../../../.gitbook/assets/swagger_partner_v2.json" path="$BASE_URL.CMCtelecom/GetExtensionInfo" method="post" %}
[swagger_partner_v2.json](../../../.gitbook/assets/swagger_partner_v2.json)
{% endopenapi %}

**Headers**

| Name           | Type   | Description      |
| -------------- | ------ | ---------------- |
| Content-Type\* |        | application/json |
| Authorization  | String | Bearer $API\_KEY |

**Request Body**

| Name              | Type   | Description |
| ----------------- | ------ | ----------- |
| extension\_number | String | 101         |

200: OK

```json
{
  "extension_number": "101",
  "extension_password": "",
  "tenant_domain": "",
  "expires_at": ""
}
```

**Request**

```json
curl --request POST \
  --url $BASE_URL.CMCtelecom/GetExtensionInfo \
  --header 'Content-Type: application/json' \
  --header 'Authorization: Bearer $API_KEY' \
  --data '{
    "extension_number": "101"
}'
```

**Response**

```json
{
  "extension_number": "101",
  "extension_password": "",
  "tenant_domain": "",
  "expires_at": ""
}
```

| Tên trường          | Kiểu dữ liệu | Mô tả                                                    |
| ------------------- | ------------ | -------------------------------------------------------- |
| extension\_number   | string       | Số máy nhánh                                             |
| extension\_password | string       | Mật khẩu máy nhánh                                       |
| tenant\_domain      | string       | Domain tổng đài                                          |
| expires\_at         | string       | Ngày hết hạn máy nhánh (VD: "2021-03-10T17:07:19+07:00") |
