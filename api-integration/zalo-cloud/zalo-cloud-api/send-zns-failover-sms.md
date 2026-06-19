# Send ZNS Failover SMS

{% hint style="info" %}
**Note:**

* For APIs used for Shops, [the Shop](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan) 's base\_url information`API key:`[`<api_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan#api-key)`.`
* For APIs used for Partners, [the Partner](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/tai-khoan) 's base\_url information`API key:`[`<shop_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/su-dung#ket-noi-lan-thu-hai-tro-di)`.`
{% endhint %}

{% openapi src="../../../.gitbook/assets/Zalo-API.json" path="/v1/shop.Zalo/SendZNSFailoverSMS" method="post" %}
[Zalo-API.json](../../../.gitbook/assets/Zalo-API.json)
{% endopenapi %}

**Request:**

```
curl --location '$BASE_URL.Zalo/SendZNSFailoverSMS' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "oa_id": "<int64>",
  "phone": "<string>",
  "sms": {
    "brandname": "<string>",
    "message": "<string>",
    "unicode": "<boolean>"
  },
  "template_data": {
    "ad32": "<string>"
  },
  "template_id": "<integer>",
  "tracking_id": "<string>"
}'
```

**Response:**

```
{
    "campaign_id": "string",
    "created_at": "2019-08-24T14:15:22Z",
    "delivery_status": "unknown",
    "delivery_time": "2019-08-24T14:15:22Z",
    "enable_sms_on_zns_failure": true,
    "error_code": 0,
    "error_message": "string",
    "fee_main": 0,
    "fee_token": 0,
    "feedback": [
        "string"
    ],
    "id": "string",
    "is_charged": true,
    "journey_id": "string",
    "msg_id": "string",
    "note": "string",
    "oa_id": "string",
    "phone": "string",
    "rate": 0,
    "sent_time": "2019-08-24T14:15:22Z",
    "shop_id": "string",
    "sms": {
        "brandname": "string",
        "code": "string",
        "description": "string",
        "message": "string",
        "request_time": "2019-08-24T14:15:22Z",
        "send_time": "2019-08-24T14:15:22Z",
        "status": "string",
        "status_description": "string",
        "unicode": true
    },
    "status": "Z",
    "submit_time": "2019-08-24T14:15:22Z",
    "template_data": {
        "property1": "string",
        "property2": "string"
    },
    "template_id": 0,
    "timeout": 0,
    "tracking_id": "string",
    "type": "unknown",
    "updated_at": "2019-08-24T14:15:22Z",
    "user_id": "string",
    "zl_user_id": "string"
}
```

**Request body structure:**

| Parameters     | Data type | Describe                                                                                                                                             |
| -------------- | --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| id             | int64     | OA ID                                                                                                                                                |
| phone          | string    | Recipient phone number                                                                                                                               |
| sms            | object    | The properties of the message you have registered with the SMS network operator                                                                      |
|  brand name    | string    | Brand name                                                                                                                                           |
| message        | string    | Message content                                                                                                                                      |
| unicode        | boolean   | <p><strong><code>True</code></strong></p><p><strong><code>False</code></strong></p>                                                                  |
| template\_data | object    | <p>Properties of the message you registered with Zalo</p><p>Note: The template_data structure is specified separately for each message.</p>          |
| template\_id   | int       | ID of the message                                                                                                                                    |
| tracking\_id   | string    | Your API call tracking number, defined by you. You can use tracking\_id for reconciliation without depending on message\_id provided by CMC Telecom. |

**Return data attribute structure**

| Parameters                    | Data type          |  Describe                                                                                                                                                          |
| ----------------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| id                            | int64              | Message ID on CMC Telecom system                                                                                                                                   |
| id                            | string             | OA ID                                                                                                                                                              |
| shop\_id                      | int64              | Store ID on CMC Telecom system                                                                                                                                     |
| sms                           | object             | SMS message parameters                                                                                                                                             |
| zl\_user\_id                  | string             | zalo user id                                                                                                                                                       |
| user\_id                      | int64              | Sender ID on CMC Telecom system                                                                                                                                    |
| campaign\_id                  | int64              | Campaign ID                                                                                                                                                        |
| delivery\_status              | string             | <p><strong><code>Unkown</code></strong>: Unknown</p><p><strong><code>Received</code></strong>: Received</p>                                                        |
| delivery\_time                | string\<date-time> | Time the user's device receives the ZNS notification                                                                                                               |
| enable\_sms\_on\_zns\_failure | boolean            | Switch to SMS sending if previous ZNS message fails: `true` `false`                                                                                                |
| fee\_main                     | int                | Main fee                                                                                                                                                           |
| fee\_token                    | int                | Token Creation Fee                                                                                                                                                 |
| is\_charged                   | boolean            | <p><strong><code>True</code></strong>: ZNS News is charged</p><p><strong><code>False</code></strong>: ZNS news is free of charge</p>                               |
| journey\_id                   | string             | Journey ID                                                                                                                                                         |
| msg\_id                       | string             | ZNS message ID                                                                                                                                                     |
| type                          | string             | <p><strong><code>template</code></strong>: ZNS usually</p><p><strong><code>journey</code></strong>: ZNS journey</p>                                                |
| status                        | string             | <p>Status </p><p><strong><code>Z</code></strong>: Newly created </p><p><strong><code>P</code></strong>: Enable </p><p><strong><code>N</code></strong>: Disable</p> |
| rate                          | integer            | Number of stars rated by customers                                                                                                                                 |
| note                          | string             | Additional customer notes                                                                                                                                          |
| feedback                      | array              | Customer reviews section                                                                                                                                           |
| submit\_time                  | string\<date-time> | When customers submit reviews                                                                                                                                      |
| template\_data                | object             | ZNS message parameters                                                                                                                                             |
| phone                         | string             | Recipient phone number                                                                                                                                             |
| sent\_time                    | string\<date-time> | ZNS notification sending time                                                                                                                                      |
| template\_id                  | integer            | ID of the message                                                                                                                                                  |
| timeout                       | integer            | Maximum time required by the system to process the request                                                                                                         |
| tracking\_id                  | string             | Your API call tracking number, defined by you. You can use tracking\_id for reconciliation without depending on message\_id provided by CMC Telecom.               |
| updated\_at                   | string\<date-time> | Update date                                                                                                                                                        |
| created\_at                   | string\<date-time> | Date created                                                                                                                                                       |

