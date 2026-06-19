# Get list of permission requests

{% hint style="info" %}
**Note:**

* For APIs used for Shops, [the Shop](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan) 's base\_url information`API key:`[`<api_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan#api-key)`.`
* For APIs used for Partners, [the Partner](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/tai-khoan) 's base\_url information`API key:`[`<shop_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/su-dung#ket-noi-lan-thu-hai-tro-di)`.`
{% endhint %}

{% openapi src="../../../.gitbook/assets/Zalo-API.json" path="/v1/shop.Zalo/ListRequestConsent" method="post" %}
[Zalo-API.json](../../../.gitbook/assets/Zalo-API.json)
{% endopenapi %}

**Request:**

```
curl --location '$BASE_URL.Zalo/ListRequestConsent' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API-KEY' \
--data '{
  "filter": {
    "call_type": "audio",
    "date_from": "<dateTime>",
    "date_to": "<dateTime>",
    "is_charged": "<boolean>",
    "oa_id": "<int64>",
    "phone": "<string>",
    "reason_code": "flight_announcement",
    "reply_status": "S",
    "status": "P",
    "user_id": "<int64>"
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
  "consents": [
    {
      "call_type": "unknown",
      "created_at": "2019-08-24T14:15:22Z",
      "delivery_status": "unknown",
      "delivery_time": "2019-08-24T14:15:22Z",
      "error_code": 0,
      "error_message": "string",
      "expires_at": "2019-08-24T14:15:22Z",
      "id": "string",
      "is_charged": true,
      "oa_id": "string",
      "phone": "string",
      "reason_code": "unknown",
      "reply_status": "Z",
      "shop_id": "string",
      "status": "Z",
      "updated_at": "2019-08-24T14:15:22Z",
      "user_id": "string"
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

| Parameters    | Data type          | Describe                                                                                                                                                                                                                                                                                                                                                                               |
| ------------- | ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| call\_type    | string             | <ul><li><strong>audio:</strong> Voice call</li><li><strong>video:</strong> Video Call</li><li><strong>audio_and_video:</strong> Both voice and video calls</li></ul>                                                                                                                                                                                                                   |
| id            | int64              | OA ID                                                                                                                                                                                                                                                                                                                                                                                  |
| phone         | string             | Recipient phone number                                                                                                                                                                                                                                                                                                                                                                 |
| reason\_code  | string             | <ul><li><strong>product_service_consulting :</strong> Product / service consulting</li><li><strong>order_appointment_confirmation :</strong> Order / appointment confirmation</li><li><strong>delivery_notification :</strong> Delivery notification</li><li><strong>flight_announcement :</strong> Flight announcement</li><li><strong>update_order :</strong> Update order</li></ul> |
| reply\_status | string             | <p>Status</p><p><strong><code>S</code></strong>: Waiting for response</p><p><strong><code>NS</code></strong>: No response </p><p><strong><code>P</code></strong>: Agree </p><p><strong><code>N</code></strong>: Reject</p>                                                                                                                                                             |
| is\_charged   | boolean            | <p><strong><code>True</code></strong>: Paid news</p><p><strong><code>False</code></strong>: News is not charged</p>                                                                                                                                                                                                                                                                    |
| status        | string             | <p>Status </p><p><strong><code>P</code></strong>: Success </p><p><strong><code>N</code></strong>: Failure</p>                                                                                                                                                                                                                                                                          |
| date\_from    | string\<date-time> | Start date                                                                                                                                                                                                                                                                                                                                                                             |
| date\_to      | string\<date-time> | End date                                                                                                                                                                                                                                                                                                                                                                               |

**Return data attribute structure**

| Parameters       | Data type          | Describe                                                                                                                                                                                                                   |
| ---------------- | ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| id               | int64              | Message ID on CMC Telecom system                                                                                                                                                                                           |
| shop\_id         | int64              | Store ID on CMC Telecom system                                                                                                                                                                                             |
| user\_id         | int64              | Sender ID on CMC Telecom system                                                                                                                                                                                            |
| id               | int64              | OA ID                                                                                                                                                                                                                      |
| call\_type       | string             | <ul><li><strong>audio:</strong> Voice call</li><li><strong>video:</strong> Video Call</li><li><strong>audio_and_video:</strong> Both voice and video calls</li></ul>                                                       |
| error\_code      | int                | Error code                                                                                                                                                                                                                 |
| error\_message   | string             | Error message                                                                                                                                                                                                              |
| is\_charged      | boolean            | <p><strong><code>True</code></strong>: Paid news</p><p><strong><code>False</code></strong>: News is not charged</p>                                                                                                        |
| reply\_status    | string             | <p>Status</p><p><strong><code>S</code></strong>: Waiting for response</p><p><strong><code>NS</code></strong>: No response </p><p><strong><code>P</code></strong>: Agree </p><p><strong><code>N</code></strong>: Reject</p> |
| status           | string             | <p>Status </p><p><strong><code>P</code></strong>: Success </p><p><strong><code>N</code></strong>: Failure</p>                                                                                                              |
| phone            | string             | Recipient phone number                                                                                                                                                                                                     |
| delivery\_status | string             | <p><strong><code>Unkown</code></strong>: Unknown</p><p><strong><code>Received</code></strong>: Received </p><p><strong><code>Seen</code></strong>: Viewed</p>                                                              |
| delivery\_time   | string\<date-time> |  Time the user's device receives the notification                                                                                                                                                                          |
| updated\_at      | ring\<date-time>   | Update date                                                                                                                                                                                                                |
| created\_at      | ring\<date-time>   | Date created                                                                                                                                                                                                               |

