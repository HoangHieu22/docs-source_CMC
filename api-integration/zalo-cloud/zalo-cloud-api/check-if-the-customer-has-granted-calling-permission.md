# Check if the customer has granted calling permission

{% hint style="info" %}
**Note:**

* For APIs used for Shops, [the Shop](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan) 's base\_url information`API key:`[`<api_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan#api-key)`.`
* For APIs used for Partners, [the Partner](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/tai-khoan) 's base\_url information`API key:`[`<shop_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/su-dung#ket-noi-lan-thu-hai-tro-di)`.`
{% endhint %}

{% openapi src="../../../.gitbook/assets/Zalo-API.json" path="/v1/shop.Zalo/CheckConsent" method="post" %}
[Zalo-API.json](../../../.gitbook/assets/Zalo-API.json)
{% endopenapi %}

**Request:**

```
curl --location '$BASE_URL.Zalo/CheckConsent' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API-KEY' \
--data '{
  "oa_id": "<int64>",
  "phone": "<string>"
}'
```

**Response:**

```
{
  "error": 0,
  "expired_time": "2019-08-24T14:15:22Z",
  "message": "string"
}
```

**Request body structure**

| Parameters | Data type | Describe               |
| ---------- | --------- | ---------------------- |
| id         | int64     | OA ID                  |
| phone      | string    | Recipient phone number |

**Return data attribute structure**

| Parameters    | Data type          | Describe        |
| ------------- | ------------------ | --------------- |
| error\_code   | int                | Error code      |
| message       | string             | Error message   |
| expired\_time | string\<date-time> | Expiration date |

