# Send request for calling permission

{% hint style="info" %}
**Note:**

* For APIs used for Shops, [the Shop](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan) 's base\_url information`API key:`[`<api_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan#api-key)`.`
* For APIs used for Partners, [the Partner](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/tai-khoan) 's base\_url information`API key:`[`<shop_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/su-dung#ket-noi-lan-thu-hai-tro-di)`.`
{% endhint %}

{% openapi src="../../../.gitbook/assets/Zalo-API.json" path="/v1/shop.Zalo/RequestConsent" method="post" %}
[Zalo-API.json](../../../.gitbook/assets/Zalo-API.json)
{% endopenapi %}

**Request:**

```
curl --location '$BASE_URL.Zalo/RequestConsent' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API-KEY' \
--data '{
  "call_type": "video",
  "oa_id": "<int64>",
  "phone": "<string>",
  "reason_code": "product_service_consulting"
}'
```

**Response:**

```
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
```

**Request body structure**

| Parameters   | Data type | Describe                                                                                                                                                                                                                                                                                                                                                                               |
| ------------ | --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| call\_type   | string    | <ul><li><strong>audio:</strong> Voice call</li><li><strong>video:</strong> Video Call</li><li><strong>audio_and_video:</strong> Both voice and video calls</li></ul>                                                                                                                                                                                                                   |
| id           | int64     | OA ID                                                                                                                                                                                                                                                                                                                                                                                  |
| phone        | string    | Recipient phone number                                                                                                                                                                                                                                                                                                                                                                 |
| reason\_code | string    | <ul><li><strong>product_service_consulting :</strong> Product / service consulting</li><li><strong>order_appointment_confirmation :</strong> Order / appointment confirmation</li><li><strong>delivery_notification :</strong> Delivery notification</li><li><strong>flight_announcement :</strong> Flight announcement</li><li><strong>update_order :</strong> Update order</li></ul> |

**Return data attribute structure**

| Parameters       | Data type          | Describe                                                                                                                                                             |
| ---------------- | ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| id               | int64              | Message ID on CMC Telecom system                                                                                                                                     |
| shop\_id         | int64              | Store ID on CMC Telecom system                                                                                                                                       |
| user\_id         | int64              | Sender ID on CMC Telecom system                                                                                                                                      |
| id               | int64              |  OA ID                                                                                                                                                               |
| call\_type       | string             | <ul><li><strong>audio:</strong> Voice call</li><li><strong>video:</strong> Video Call</li><li><strong>audio_and_video:</strong> Both voice and video calls</li></ul> |
| error\_code      | int                | Error code                                                                                                                                                           |
| error\_message   | string             | Error message                                                                                                                                                        |
| is\_charged      | boolean            | <p><strong><code>True</code></strong>: Paid news</p><p><strong><code>False</code></strong>: News is not charged</p>                                                  |
| status           | string             | <p>Status </p><p><strong><code>P</code></strong>: Success </p><p><strong><code>N</code></strong>: Failure</p>                                                        |
| phone            | string             | Recipient phone number                                                                                                                                               |
| delivery\_status | string             | <p><strong><code>Unkown</code></strong>: Unknown</p><p><strong><code>Received</code></strong>: Received </p><p><strong><code>Seen</code></strong>: Viewed</p>        |
| delivery\_time   | string\<date-time> | Time the user's device receives the notification                                                                                                                     |
| updated\_at      | string\<date-time> |                                                                                                                                                                      |
| created\_at      | string\<date-time> |                                                                                                                                                                      |

