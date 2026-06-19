# Upload file

{% hint style="info" %}
**Note:**

* For APIs used for Shops, [the Shop](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan) 's base\_url information`API key:`[`<api_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan#api-key)`.`
* For APIs used for Partners, [the Partner](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/tai-khoan) 's base\_url information`API key:`[`<shop_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/su-dung#ket-noi-lan-thu-hai-tro-di)`.`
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

```json
{
    "token": "string"
}
```

**Request body structure**

| Parameters | Data type | Describe  |
| ---------- | --------- | --------- |
| type       | string    | data type |
| id         | int64     | OA ID     |

**Return data attribute structure**

| Parameters |  Data type | Describe                                                   |
| ---------- | ---------- | ---------------------------------------------------------- |
| token      | string     | File/image token, used for API sending file/image messages |

