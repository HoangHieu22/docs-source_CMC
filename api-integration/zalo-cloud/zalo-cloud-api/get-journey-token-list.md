# Get Journey Token List

{% hint style="info" %}
**Note:**

* For APIs used for Shops, [the Shop](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan) 's base\_url information`API key:`[`<api_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan#api-key)`.`
* For APIs used for Partners, [the Partner](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/tai-khoan) 's base\_url information`API key:`[`<shop_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/su-dung#ket-noi-lan-thu-hai-tro-di)`.`
{% endhint %}

{% openapi src="../../../.gitbook/assets/Zalo-API.json" path="/v1/shop.Zalo/ListJourneys" method="post" %}
[Zalo-API.json](../../../.gitbook/assets/Zalo-API.json)
{% endopenapi %}

**Request:**

```
curl --location '$BASE_URL.Zalo/ListJourneys' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "filter": {
    "date_from": "<dateTime>",
    "date_to": "<dateTime>",
    "journey_id": "<string>",
    "phone": "<string>"
  },
  "paging": {
    "after": "<string>",
    "before": "<string>",
    "limit": "<integer>",
    "sort": "<string>"
  }
}'
```

**Response:**

```
{
  "journeys": [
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
  ],
  "paging": {
    "after": "string",
    "before": "string",
    "limit": 0,
    "next": "string",
    "prev": "string",
    "sort": "string"
  }
}
```

**Request body structure**

| Parameters  | Data type          | Describe                                                                                                                                                           |
| ----------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| id          | int64              | OA ID                                                                                                                                                              |
| journey\_id | int64              | Journey ID                                                                                                                                                         |
| phone       | string             | Recipient phone number                                                                                                                                             |
| is\_charged | bool               | Charge or not                                                                                                                                                      |
| status      | string             | <p>Status </p><p><strong><code>Z</code></strong>: Newly created </p><p><strong><code>P</code></strong>: Enable </p><p><strong><code>N</code></strong>: Disable</p> |
| date\_from  | string\<date-time> | Start date                                                                                                                                                         |
| date\_to    | string\<date-time> | End date                                                                                                                                                           |

**Return data attribute structure**

| Parameters     | Data type          |  Describe                                                                                                                                                          |
| -------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| id             | int64              | Journey ID on CMC Telecom system                                                                                                                                   |
| journey\_id    | string             | Journey ID                                                                                                                                                         |
| journey\_token | string             | Trip code activated                                                                                                                                                |
| phone          | string             | Recipient phone number                                                                                                                                             |
| status         | string             | <p>Status </p><p><strong><code>Z</code></strong>: Newly created </p><p><strong><code>P</code></strong>: Enable </p><p><strong><code>N</code></strong>: Disable</p> |
| is\_charged    | bool               | Charge or not                                                                                                                                                      |
| expires\_at    | string\<date-time> | Expiration time                                                                                                                                                    |
| updated\_at    | string\<date-time> | Update time                                                                                                                                                        |
| created\_at    | string\<date-time> | Creation time                                                                                                                                                      |

