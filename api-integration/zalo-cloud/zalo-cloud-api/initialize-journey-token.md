# Initialize Journey token

{% hint style="info" %}
**Note:**

* For APIs used for Shops, [the Shop](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan) 's base\_url information`API key:`[`<api_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan#api-key)`.`
* For APIs used for Partners, [the Partner](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/tai-khoan) 's base\_url information`API key:`[`<shop_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/su-dung#ket-noi-lan-thu-hai-tro-di)`.`
{% endhint %}

{% openapi src="../../../.gitbook/assets/Zalo-API.json" path="/v1/shop.Zalo/CreateJourney" method="post" %}
[Zalo-API.json](../../../.gitbook/assets/Zalo-API.json)
{% endopenapi %}

**Request:**

```
curl --location '$BASE_URL.Zalo/CreateJourney' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
    "oa_id": "<int64>",
    "phone": "<string>"
}'
```

**Response:**

```
{
  "created_at": "2019-08-24T14:15:22Z",
  "error_code": 0,
  "error_message": "string",
  "expired_at": "2019-08-24T14:15:22Z",
  "id": "string",
  "is_charged": true,
  "journey_id": "string",
  "journey_token": "string",
  "phone": "string",
  "status": "Z",
  "updated_at": "2019-08-24T14:15:22Z"
}
```

**Request body structure**

| Parameters | Data type |  Describe                                                                                |
| ---------- | --------- | ---------------------------------------------------------------------------------------- |
| id         | int64     | OA ID                                                                                    |
| phone      | string    | <p>Recipient's phone number.</p><p>Note: Phone number must be linked to Zalo account</p> |

**Return data attribute structure**

| Parameters     | Data type          |  Describe                                                                                                                                                          |
| -------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| id             | int64              | Journey ID on CMC Telecom system                                                                                                                                   |
| journey\_id    | string             | Journey ID                                                                                                                                                         |
| journey\_token | string             | Trip code activated                                                                                                                                                |
| expires\_at    | string\<date-time> | Expiration time                                                                                                                                                    |
| phone          | string             | Recipient phone number                                                                                                                                             |
| status         | string             | <p>Status </p><p><strong><code>Z</code></strong>: Newly created </p><p><strong><code>P</code></strong>: Enable </p><p><strong><code>N</code></strong>: Disable</p> |
| error\_code    | int                | Error code                                                                                                                                                         |
| error\_message | string             | Error information                                                                                                                                                  |
| is\_charged    | bool               | To charge or not to charge                                                                                                                                         |
| updated\_at    | string\<date-time> | Update time                                                                                                                                                        |
| created\_at    | string             | Creation time                                                                                                                                                      |

