# Lấy cấu hình tổng đài

{% hint style="info" %}
**Lưu ý:**

* Đối với các API sử dụng cho Shop thì `API key:`[`<api_key>`](../../shop/tai-khoan.md#api-key)`.`Thông tin base\_url của [Shop](../../shop/tai-khoan.md)
* Đối với các API sử dụng cho Partner thì `API key:`[`<shop_key>`](../../partner/su-dung.md#ket-noi-lan-thu-hai-tro-di)`.`Thông tin base\_url của [Partner](../../partner/tai-khoan.md)
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger_partner_v2.json" path="$BASE_URL.CMCtelecom/GetDriverConfig" method="post" %}
[swagger_partner_v2.json](../../../.gitbook/assets/swagger_partner_v2.json)
{% endopenapi %}

**Request:**

```json
curl --location '$BASE_URL.CMCtelecom/GetDriverConfig' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API-KEY' \
--data '{}'
```

**Response:**

```json
{
  "connection_id": "string",
  "push_head": "string",
  "push_id": "string",
  "sip_domain": "string",
  "sip_port": 0,
  "transport": "string",
  "version": "string",
  "websocket_url": "string"
}
```

**Cấu trúc thuộc tính dữ liệu trả về:**

<table><thead><tr><th width="201.33333333333331">Tham số</th><th width="137">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>connection_id</td><td>string</td><td>ID phiên kết nối</td></tr><tr><td>push_head</td><td>string</td><td>Phương thức đẩy thông báo</td></tr><tr><td>push_id</td><td>string</td><td>ID đẩy thông báo</td></tr><tr><td>sip_domain</td><td>string</td><td>Domain tổng đài</td></tr><tr><td>sip_port</td><td>int64</td><td>Port tổng đài</td></tr><tr><td>transport</td><td>string</td><td>Thông tin port kết nối</td></tr><tr><td>version</td><td>string</td><td>Phiên bản tổng đài</td></tr><tr><td>websocket_url</td><td>string</td><td>Link kết nối websocket</td></tr></tbody></table>
