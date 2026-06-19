# Tạo tổng đài

{% hint style="info" %}
**Lưu ý:**

* Đối với các API sử dụng cho Shop thì `API key:`[`<api_key>`](../../shop/tai-khoan.md#api-key)`.`Thông tin base\_url của [Shop](../../shop/tai-khoan.md)
* Đối với các API sử dụng cho Partner thì `API key:`[`<shop_key>`](../../partner/su-dung.md#ket-noi-lan-thu-hai-tro-di)`.`Thông tin base\_url của [Partner](../../partner/tai-khoan.md)


{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger_partner_v2.json" path="$BASE_URL.CMCtelecom/CreateTenant" method="post" %}
[swagger_partner_v2.json](../../../.gitbook/assets/swagger_partner_v2.json)
{% endopenapi %}

**Request:**

```json
curl --location '$BASE_URL.CMCtelecom/CreateTenant' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{}'
```

**Response:**

```json
{
  "connection_id": "string",
  "connection_method": "unknown",
  "created_at": "2019-08-24T14:15:22Z",
  "domain": "string",
  "id": "string",
  "name": "string",
  "owner_id": "string",
  "status": "Z",
  "updated_at": "2019-08-24T14:15:22Z"
}
```

**Cấu trúc thuộc tính dữ liệu trả về:**

<table><thead><tr><th width="201.33333333333331">Tham số</th><th width="198">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>connection_id</td><td>int64</td><td>ID phiên kết nối</td></tr><tr><td>connection_method</td><td>string</td><td>Phương thức kết nối</td></tr><tr><td>created_at</td><td>string&#x3C;date-time></td><td>Thời gian khởi tạo</td></tr><tr><td>domain</td><td>string</td><td>Domain của tổng đài</td></tr><tr><td>id</td><td>int64</td><td>ID của tổng đài</td></tr><tr><td>name</td><td>string</td><td>Tên của tổng đài</td></tr><tr><td>owner_id</td><td>int64</td><td>ID người quản lý</td></tr><tr><td>status</td><td>string</td><td>Trạng thái<br><mark style="color:red;"><strong><code>Z</code></strong></mark>: Mới tạo<br><mark style="color:red;"><strong><code>P</code></strong></mark>: Enable<br><mark style="color:red;"><strong><code>N</code></strong></mark>: Disable</td></tr><tr><td>updated_at</td><td>string&#x3C;date-time></td><td>Ngày cập nhật</td></tr></tbody></table>
