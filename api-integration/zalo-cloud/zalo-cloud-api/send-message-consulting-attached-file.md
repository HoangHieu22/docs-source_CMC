# Send message Consulting attached file

{% hint style="info" %}
**Note:**

* For APIs used for Shops, [the Shop](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan) 's base\_url information`API key:`[`<api_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan#api-key)`.`
* For APIs used for Partners, [the Partner](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/tai-khoan) 's base\_url information`API key:`[`<shop_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/su-dung#ket-noi-lan-thu-hai-tro-di)`.`
{% endhint %}

{% openapi src="../../../.gitbook/assets/Zalo-API.json" path="/v1/shop.Zalo/OASendFile" method="post" %}
[Zalo-API.json](../../../.gitbook/assets/Zalo-API.json)
{% endopenapi %}

**Request:**

```
curl --location 'BASE_URL.Zalo/OASendFile' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "message": {
    "token": "string"
  },
  "oa_id": "string",
  "recipient": {
    "user_id": "string"
  }
}'
```

**Response:**

```
{
  "direction": "in",
  "msg_id": "string",
  "oa_id": "string",
  "recipient_id": "string",
  "sender_id": "string",
  "shop_id": "string",
  "type": "unknown",
  "user_id": "string",
  "zl_user_id": "string"
}
```

**Request body structure**

| Parameters | Data type | Describe                                       |
| ---------- | --------- | ---------------------------------------------- |
| token      | string    | File token obtained when using file upload API |
| id         | int64     | OA ID                                          |
| user\_id   | string    | Zalo User ID                                   |

**Return data attribute structure**

| Parameters    |  Data type                  |  Describe                                                                                              |
| ------------- | --------------------------- | ------------------------------------------------------------------------------------------------------ |
| direction     | string (nzMessageDirection) | **`in`** **`out`**                                                                                     |
| msg\_id       | string                      | Notification ID                                                                                        |
| id            | string                      | OA ID                                                                                                  |
| recipient\_id | string                      | Recipient ID                                                                                           |
| sender\_id    | string                      | Sender ID                                                                                              |
| shop\_id      | string                      | Shop ID on CMC Telecom                                                                                 |
| type          | string (vqUIDType)          | **"unknown" "text" "audio" "video" "photo" "GIF" "link" "file" "sticker" "location" "business\_card"** |
| user\_id      | string                      | User ID on CMC Telecom                                                                                 |

