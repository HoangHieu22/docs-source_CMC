# Upload file

{% hint style="info" %}
**Lưu ý:**

* Đối với các API sử dụng cho Shop thì `API key:`[`<api_key>`](../../shop/tai-khoan.md#api-key)`.`Thông tin base\_url của [Shop](../../shop/tai-khoan.md)
* Đối với các API sử dụng cho Partner thì `API key:`[`<shop_key>`](../../partner/su-dung.md#ket-noi-lan-thu-hai-tro-di)`.`Thông tin base\_url của [Partner](../../partner/tai-khoan.md)
{% endhint %}

**Request:**

```json
curl --location '$BASE_URL.OA/UploadFile' \
--header 'Authorization: Bearer $API_KEY' \
--form 'type="image"' \
--form 'oa_id="<int64>"' \
--form 'file=@"/path/to/file"'
```

**Response:**

```bison
{
    "token": "string"
}
```

**Cấu trúc body của request**

| Tham số | Kiểu dữ liệu | Mô tả        |
| ------- | ------------ | ------------ |
| type    | string       | kiểu dữ liệu |
| oa\_id  | int64        | ID của OA    |

**Cấu trúc thuộc tính dữ liệu trả về**

| Tham số | Kiểu dữ liệu | Mô tả                                                               |
| ------- | ------------ | ------------------------------------------------------------------- |
| token   | string       | Token của file/hình ảnh, sử dụng cho API gửi tin dạng file/hình ảnh |
