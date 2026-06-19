# Send ZNS with Journey Token

{% hint style="info" %}




**Note:**

* For APIs used for Shops, [the Shop](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan) 's base\_url information`API key:`[`<api_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan#api-key)`.`
* For APIs used for Partners, [the Partner](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/tai-khoan) 's base\_url information`API key:`[`<shop_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/su-dung#ket-noi-lan-thu-hai-tro-di)`.`
{% endhint %}

{% openapi src="../../../.gitbook/assets/Zalo-API.json" path="/v1/shop.Zalo/SendZNSJourney" method="post" %}
[Zalo-API.json](../../../.gitbook/assets/Zalo-API.json)
{% endopenapi %}

**Request:**

Copy

```
curl --location '$BASE_URL.Zalo/SendZNSJourney' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "journey_id": "<int64>",
  "oa_id": "<int64>",
  "phone": "<string>",
  "template_data": {
    "property1": "string",
    "property2": "string"
  },
  "template_id": "<int>",
  "tracking_id": "<string>"
}'
```

**Response:**

Copy

```
{
    "created_at": "<dateTime>",
    "delivery_time": "<dateTime>",
    "id": "<int64>",
    "is_charged": "<boolean>",
    "journey_id": "<string>",
    "msg_id": "<string>",
    "msg_type": "journey",
    "phone": "<string>",
    "price": "<integer>",
    "sent_time": "<dateTime>",
    "template_id": "<integer>",
    "timeout": "<integer>",
    "tracking_id": "<string>",
    "updated_at": "<dateTime>"
}
```

**Request body structure**

| Parameters     | Data type | Describe                                                                                                                                             |
| -------------- | --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| id             | int64     | OA ID                                                                                                                                                |
| journey\_id    | int64     | ID journey token                                                                                                                                     |
| template\_id   | int       | ID of the message                                                                                                                                    |
| phone          | string    | Recipient phone number                                                                                                                               |
| template\_data | object    | <p>Properties of the message you registered with Zalo</p><p>Note: The template_data structure is specified separately for each message.</p>          |
| tracking\_id   | string    | Your API call tracking number, defined by you. You can use tracking\_id for reconciliation without depending on message\_id provided by CMC Telecom. |

**Return data attribute structure**

| Parameters       | Data type          |  Describe                                                                                                                                                          |
| ---------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| id               | int64              | Message ID on CMC Telecom system                                                                                                                                   |
| shop\_id         | int64              | Store ID on CMC Telecom system                                                                                                                                     |
| user\_id         | int64              | Sender ID on CMC Telecom system                                                                                                                                    |
| campaign\_id     | int64              | Campaign ID                                                                                                                                                        |
| delivery\_status | string             | <p><strong><code>Unkown</code></strong>: Unknown</p><p><strong><code>Received</code></strong>: Received </p><p><strong><code>Seen</code></strong>: Viewed</p>      |
| delivery\_time   | string             | Time the user's device receives the ZNS notification                                                                                                               |
| error\_code      | int                | Error code                                                                                                                                                         |
| ffee\_main       | int                | Error message                                                                                                                                                      |
| fee\_token       | int                | Main fee                                                                                                                                                           |
| is\_charged      | boolean            | <p><strong><code>True</code></strong>: ZNS News is charged</p><p><strong><code>False</code></strong>: ZNS news is free of charge</p>                               |
| journey\_id      | string             | Journey ID                                                                                                                                                         |
| msg\_id          | string             | ZNS message ID                                                                                                                                                     |
| type             | string             | <p><strong><code>template</code></strong>: ZNS usually</p><p><strong><code>journey</code></strong>: ZNS journey</p>                                                |
| status           | string             | <p>Status </p><p><strong><code>Z</code></strong>: Newly created </p><p><strong><code>P</code></strong>: Enable </p><p><strong><code>N</code></strong>: Disable</p> |
| template\_data   | object             | Message parameters                                                                                                                                                 |
| phone            | string             | Recipient phone number                                                                                                                                             |
| sent\_time       | string\<date-time> | ZNS notification sending time                                                                                                                                      |
| template\_id     | integer            | ID of the message                                                                                                                                                  |
| timeout          | integer            | Maximum time required by the system to process the request                                                                                                         |
| tracking\_id     | string             | Your API call tracking number, defined by you. You can use tracking\_id for reconciliation without depending on message\_id provided by CMC Telecom.               |
| updated\_at      | string\<date-time> | Update date                                                                                                                                                        |
| created\_at      | string\<date-time> | Date created                                                                                                                                                       |

