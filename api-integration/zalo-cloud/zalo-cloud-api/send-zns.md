# Send ZNS

{% hint style="info" %}
**Note:**

* For APIs used for Shops, [the Shop](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan) 's base\_url information`API key:`[`<api_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan#api-key)`.`
* For APIs used for Partners, [the Partner](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/tai-khoan) 's base\_url information`API key:`[`<shop_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/su-dung#ket-noi-lan-thu-hai-tro-di)`.`
{% endhint %}

{% openapi-operation spec="cmc-organiztion-api" path="$BASE_URL.Zalo/SendZNS" method="post" %}
[OpenAPI cmc-organiztion-api](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/8ef3077b07f7c17d11cef0b1581857aeb53feed1d6879df845019152499797e9.txt?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=dce48141f43c0191a2ad043a6888781c%2F20260619%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20260619T124549Z&X-Amz-Expires=172800&X-Amz-Signature=e50e25bb6ad0184888829e4e3962fa536d0dbb1b1ef5f1185d13415991bfc67e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

**Request:**

```
curl --location '$BASE_URL.Zalo/SendZNS' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "mode": "unknown",
  "oa_id": "string",
  "phone": "string",
  "sending_mode": "unknown",
  "template_data": {
    "property1": "string",
    "property2": "string"
  },
  "template_id": "<int>",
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
  "error_code": 0,
  "error_message": "string",
  "fee_main": 0,
  "fee_token": 0,
  "id": "string",
  "is_charged": true,
  "journey_id": "string",
  "is_development": true,
  "msg_id": "string",
  "oa_id": "string",
  "phone": "string",
  "sent_time": "2019-08-24T14:15:22Z",
  "sending_mode": "unknown",
  "shop_id": "string",
  "status": "Z",
  "template_data": {
    "property1": "string",
    "property2": "string"
  },
  "template_id": 0,
  "timeout": 0,
  "tracking_id": "string",
  "type": "unknown",
  "updated_at": "2019-08-24T14:15:22Z",
  "user_id": "string"
}
```

**Request body structure**

<table><thead><tr><th width="136.9090576171875">Parameters</th><th width="107.18194580078125">Data type</th><th>Describe</th></tr></thead><tbody><tr><td>mode</td><td>string</td><td><p><strong>Enum: "unknown" "development"</strong> <strong>development</strong> : When you need to send a ZNS sample for testing before sending it officially, you can call the ZNS API command in development mode. Development mode only supports sending a ZNS sample to the application administrator or OA administrator.</p><p>If the mode parameter is not passed, defaults <strong>to mode = unknown</strong></p></td></tr><tr><td>id</td><td>int64</td><td>OA ID</td></tr><tr><td>template_id</td><td>int</td><td>ID of the message</td></tr><tr><td>sending_mode</td><td>string</td><td>Send mode:</td></tr><tr><td>phone</td><td>string</td><td>Recipient phone number</td></tr><tr><td>template_data</td><td>object</td><td><p>Properties of the message you registered with Zalo</p><p>Note: The template_data structure is specified separately for each message.</p></td></tr><tr><td>tracking_id</td><td>string</td><td>Your API call tracking number, defined by you. You can use tracking_id for reconciliation without depending on message_id provided by CMC Telecom.</td></tr></tbody></table>

| Value     | Send mode name  | Describe                                                                                                                                                     |
| --------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| "unknown" | Unknown         | Unknown                                                                                                                                                      |
| "default" | Regular Send    | ZNS messages are sent in the usual manner.                                                                                                                   |
| "tag3"    | Send over limit | Mechanism to allow OA to send ZNS tag 3 messages exceeding the limit Note: Sending over limit mode (sending\_mode = "tag3") only applies to whitelisted OAs. |

**Return data attribute structure**

<table><thead><tr><th width="142.0909423828125">Parameters</th><th width="131.4544677734375">Data type</th><th> Describe</th></tr></thead><tbody><tr><td>id</td><td>int64</td><td>Message ID on CMC Telecom system</td></tr><tr><td>shop_id</td><td>int64</td><td>Store ID on CMC Telecom system</td></tr><tr><td>user_id</td><td>int64</td><td>Sender ID on CMC Telecom system</td></tr><tr><td>campaign_id</td><td>int64</td><td>Campaign ID</td></tr><tr><td><p>delivery_status</p><p><br></p></td><td>string</td><td><p><strong><code>Unkown</code></strong>: Unknown</p><p><strong><code>Received</code></strong>: Received </p><p><strong><code>Seen</code></strong>: Viewed</p></td></tr><tr><td>delivery_time</td><td>string&#x3C;date-time></td><td>Time the user's device receives the ZNS notification</td></tr><tr><td>error_code</td><td>int</td><td>Error code</td></tr><tr><td>error_message</td><td>string</td><td>Error message</td></tr><tr><td>fee_main</td><td>int</td><td>Main fee</td></tr><tr><td>fee_token</td><td>int</td><td>Token Creation Fee</td></tr><tr><td>is_charged</td><td>boolean</td><td><p><strong><code>True</code></strong>: ZNS News is charged</p><p><strong><code>False</code></strong>: ZNS news is free of charge</p></td></tr><tr><td>is_development</td><td>boolean</td><td><p><strong><code>True</code></strong>: ZNS message in experimental development mode</p><p><strong><code>False</code></strong>: ZNS message is not in beta development mode</p></td></tr><tr><td>journey_id</td><td>string</td><td>Journey ID</td></tr><tr><td>msg_id</td><td>string</td><td>ZNS message ID</td></tr><tr><td>type</td><td>string</td><td><p><strong><code>template</code></strong>: ZNS usually</p><p><strong><code>journey</code></strong>: ZNS journey</p></td></tr><tr><td>status</td><td>string</td><td><p>Status </p><p><strong><code>Z</code></strong>: Newly created </p><p><strong><code>P</code></strong>: Enable </p><p><strong><code>N</code></strong>: Disable</p></td></tr><tr><td>template_data</td><td>object</td><td>Message parameters</td></tr><tr><td>phone</td><td>string</td><td>Recipient phone number</td></tr><tr><td>sent_time</td><td>string&#x3C;date-time></td><td>ZNS notification sending time</td></tr><tr><td>sending_mode</td><td>string</td><td><p>Value included:</p><ul><li>"unknown": Unknown</li><li>"default": ZNS messages are sent in the usual way</li><li>"tag3": ZNS message sent by over-limit mechan</li></ul></td></tr><tr><td>template_id</td><td>integer</td><td>ID of the message</td></tr><tr><td>timeout</td><td>integer</td><td>Maximum time required by the system to process the request</td></tr><tr><td>tracking_id</td><td>string</td><td>Your API call tracking number, defined by you. You can use tracking_id for reconciliation without depending on message_id provided by CMC Telecom.</td></tr><tr><td>updated_at</td><td>string&#x3C;date-time></td><td>Update date</td></tr><tr><td>created_at</td><td>string&#x3C;date-time></td><td>Date created</td></tr></tbody></table>

