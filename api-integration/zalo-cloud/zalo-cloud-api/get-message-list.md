# Get message list

{% hint style="info" %}
**Note:**

* For APIs used for Shops, [the Shop](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan) 's base\_url information`API key:`[`<api_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan#api-key)`.`
* For APIs used for Partners, [the Partner](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/tai-khoan) 's base\_url information`API key:`[`<shop_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/su-dung#ket-noi-lan-thu-hai-tro-di)`.`
{% endhint %}

{% openapi src="../../../.gitbook/assets/(17-03-2025)__swagger.json" path="$BASE_URL.Zalo/ListMessages" method="post" %}
[(17-03-2025)__swagger.json](../../../.gitbook/assets/\(17-03-2025\)__swagger.json)
{% endopenapi %}

**Request:**

```
curl --location '$BASE_URL.Zalo/ListMessages' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "filter": {
   "date_from": "2023-08-02T14:15:22Z",
   "date_to": "2023-08-03T14:15:22Z",
   "enable_sms_on_zns_failure": boolean
  },
  "paging": {
    "limit": 50
  }
}'
```

**Response:**

```
{
  "messages": [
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
      "is_development": true,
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

<table><thead><tr><th width="150.81817626953125">Parameters</th><th width="104.9090576171875"> Data type</th><th>Describe</th></tr></thead><tbody><tr><td>campaign_id</td><td>string</td><td>Campaign ID</td></tr><tr><td>id</td><td>string</td><td>OA ID</td></tr><tr><td>template_id</td><td>integer</td><td>ID of the message</td></tr><tr><td>enable_sms_on_zns_failure</td><td>boolean</td><td>Switch to SMS sending if previous ZNS message fails: <code>true</code> <code>false</code></td></tr><tr><td>journey_id</td><td>int64</td><td>Journey ID</td></tr><tr><td>is_development</td><td>boolean</td><td><p><mark style="color:red;"><strong><code>True</code></strong></mark>: ZNS message in experimental development mode</p><p><mark style="color:red;"><strong><code>False</code></strong></mark>: ZNS message is not in beta development mode</p></td></tr><tr><td>msg_id</td><td>string</td><td>ZNS message ID</td></tr><tr><td>msg_type</td><td>string</td><td><strong>Enum: "unknown" "template" "journey" "uid"</strong></td></tr><tr><td>is_charged</td><td>bool</td><td> Charge or not</td></tr><tr><td>delivery_status</td><td>string</td><td><strong>Enum: "unknown" "received" "seen"</strong></td></tr><tr><td>phone</td><td>string</td><td>Recipient phone number</td></tr><tr><td>status</td><td>string</td><td><p>Status </p><p><strong><code>Z</code></strong>: Newly created </p><p><strong><code>P</code></strong>: Enable </p><p><strong><code>N</code></strong>: Disable</p></td></tr><tr><td>date_from</td><td>string&#x3C;date-time></td><td>Start date</td></tr><tr><td>date_to</td><td>string&#x3C;date-time></td><td>End date</td></tr><tr><td>tracking_id</td><td>string</td><td>Your API call tracking number, defined by you. You can use tracking_id for reconciliation without depending on message_id provided by CMC Telecom.</td></tr></tbody></table>

**Return data attribute structure**

<table><thead><tr><th width="139.9090576171875">Parameters</th><th width="165.18182373046875">Data type</th><th>Describe</th></tr></thead><tbody><tr><td>id</td><td>int64</td><td>Message ID on CMC Telecom system</td></tr><tr><td>shop_id</td><td>int64</td><td>Store ID on CMC Telecom system</td></tr><tr><td>user_id</td><td>int64</td><td>Sender ID on CMC Telecom system</td></tr><tr><td>campaign_id</td><td>int64</td><td>Campaign ID</td></tr><tr><td>delivery_status</td><td>string</td><td><p><strong><code>Unkown</code></strong>: Unknown</p><p><strong><code>Received</code></strong>: Received </p><p><strong><code>Seen</code></strong>: Viewed</p></td></tr><tr><td>delivery_time</td><td>string&#x3C;date-time></td><td>Time the user's device receives the ZNS notification</td></tr><tr><td>error_code</td><td>int</td><td>Error code</td></tr><tr><td>error_message</td><td>string</td><td>Error message</td></tr><tr><td>fee_main</td><td>int</td><td>Main fee</td></tr><tr><td>fee_token</td><td>int</td><td>Token Creation Fee</td></tr><tr><td>is_charged</td><td>boolean</td><td><p><strong><code>True</code></strong>: ZNS News is charged</p><p><strong><code>False</code></strong>: ZNS news is free of charge</p></td></tr><tr><td>is_development</td><td>boolean</td><td><p><strong><code>True</code></strong>: ZNS message in experimental development mode</p><p><strong><code>False</code></strong>: ZNS message is not in beta development mode</p></td></tr><tr><td>journey_id</td><td>string</td><td>Journey ID</td></tr><tr><td>msg_id</td><td>string</td><td>ZNS message ID</td></tr><tr><td>type</td><td>string</td><td><p><strong><code>template</code></strong>: ZNS usually</p><p><strong><code>journey</code></strong>: ZNS journey</p></td></tr><tr><td>status</td><td>string</td><td><p>Status </p><p><strong><code>Z</code></strong>: Newly created </p><p><strong><code>P</code></strong>: Enable </p><p><strong><code>N</code></strong>: Disable</p></td></tr><tr><td>rate</td><td>integer</td><td>Number of stars rated by customers</td></tr><tr><td>note</td><td>string</td><td>Additional customer notes</td></tr><tr><td>feedback</td><td>array</td><td>Customer reviews section</td></tr><tr><td>submit_time</td><td>string&#x3C;date-time></td><td>When customers submit reviews</td></tr><tr><td>template_data</td><td>object</td><td>Message parameters</td></tr><tr><td>phone</td><td>string</td><td>Recipient phone number</td></tr><tr><td>sent_time</td><td>string&#x3C;date-time></td><td>ZNS notification sending time</td></tr><tr><td>template_id</td><td>integer</td><td>ID of the message</td></tr><tr><td>timeout</td><td>integer</td><td>Maximum time required by the system to process the request</td></tr><tr><td>tracking_id</td><td>string</td><td>Your API call tracking number, defined by you. You can use tracking_id for reconciliation without depending on message_id provided by CMC Telecom.</td></tr><tr><td>updated_at</td><td>string</td><td>Update date</td></tr><tr><td>created_at</td><td>string</td><td>Date created</td></tr></tbody></table>

