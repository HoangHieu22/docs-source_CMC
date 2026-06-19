# Update Webhook for OA

{% hint style="info" %}
**Note:**

* For APIs used for Shops, [the Shop](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan) 's base\_url information`API key:`[`<api_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan#api-key)`.`
* For APIs used for Partners, [the Partner](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/tai-khoan) 's base\_url information`API key:`[`<shop_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/su-dung#ket-noi-lan-thu-hai-tro-di)`.`
{% endhint %}

{% openapi src="../../../.gitbook/assets/Zalo-API.json" path="/v1/shop.Zalo/UpdateShopOA" method="post" %}
[Zalo-API.json](../../../.gitbook/assets/Zalo-API.json)
{% endopenapi %}

**Request:**

```
curl --location '$BASE_URL.Zalo/UpdateShopOA' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "oa_id": "string",
  "webhook_url": "string"
}'
```

**Response:**

```
{
  "app_id": "string",
  "avatar": "string",
  "connection_id": "string",
  "connection_method": "unknown",
  "cover": "string",
  "created_at": "2019-08-24T14:15:22Z",
  "current_quality": "unknown",
  "daily_quota": 0,
  "description": "string",
  "expires_at": "2019-08-24T14:15:22Z",
  "is_verified": true,
  "last_week_quality": "unknown",
  "name": "string",
  "oa_id": "string",
  "onwer_id": "string",
  "remaining_quota": 0,
  "shop_id": "string",
  "status": "Z",
  "updated_at": "2019-08-24T14:15:22Z",
  "webhook_url": "string"
}
```

**Request body structure**

| Parameters   | Data type | Describe                                         |
| ------------ | --------- | ------------------------------------------------ |
| id           | int64     | OA ID                                            |
| webhook\_url | string    | Webhook URL that you want to receive events from |

**Return data attribute structure**

| Parameters          | Data type          | Describe                                                                                                                                                                                                                                                                                                                                                                                                      |
| ------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| app\_id             | int64              | Application ID                                                                                                                                                                                                                                                                                                                                                                                                |
| avatar              | string             | Link to OA cover photo                                                                                                                                                                                                                                                                                                                                                                                        |
| connection\_id      | int64              | Connection ID                                                                                                                                                                                                                                                                                                                                                                                                 |
| connection\_method  |  string            | <p>Connection method</p><p><strong><code>unknown</code></strong> <strong><code>builtin</code></strong> <strong><code>direct</code></strong></p>                                                                                                                                                                                                                                                               |
| description         | string             | Describe                                                                                                                                                                                                                                                                                                                                                                                                      |
| is\_verified        | boolean            | <p><strong><code>True</code></strong>: OA verified</p><p><strong><code>False</code></strong>: OA not verified</p>                                                                                                                                                                                                                                                                                             |
| name                | string             | OA Name                                                                                                                                                                                                                                                                                                                                                                                                       |
| id                  | int64              | OA ID                                                                                                                                                                                                                                                                                                                                                                                                         |
| owner\_id           | int64              | Shop owner ID on CMC Telecom system                                                                                                                                                                                                                                                                                                                                                                           |
| shop\_id            | int64              | Shop ID on CMC Telecom system                                                                                                                                                                                                                                                                                                                                                                                 |
| status              | string             | <p>Status</p><p><strong><code>P</code></strong>: Connecting</p><p><strong><code>N</code></strong>: Disconnect</p>                                                                                                                                                                                                                                                                                             |
| current\_quality    | string             | <p>OA's ZNS notification delivery quality in the last 48 hours.</p><ul><li><strong>HIGH</strong> - Good quality level</li><li><strong>MEDIUM</strong> - Medium quality level</li><li><strong>LOW</strong> - Low quality level</li><li><strong>UNDEFINED</strong> - OA quality level not determined (in case OA did not send any ZNS notification within the evaluation timeframe)</li></ul>                   |
| last\_week\_quality | string             | <p>OA's ZNS notification sending quality in the last 7 days.</p><p>Return values:</p><ul><li><strong>HIGH</strong> - Good quality level</li><li><strong>MEDIUM</strong> - Medium quality level</li><li><strong>LOW</strong> - Low quality level</li><li><strong>UNDEFINED</strong> - OA quality level not determined (in case OA did not send any ZNS notification within the evaluation timeframe)</li></ul> |
| daily\_quota        | int                | Number of ZNS OA notifications sent in 1 day.                                                                                                                                                                                                                                                                                                                                                                 |
| remaining\_quota    | int                | Number of ZNS OA notifications sent in the remaining day.                                                                                                                                                                                                                                                                                                                                                     |
| expires\_at         | string\<date-time> | Refresh token expiration time                                                                                                                                                                                                                                                                                                                                                                                 |
| updated\_at         | string\<date-time> | Update date                                                                                                                                                                                                                                                                                                                                                                                                   |
| created\_at         | string\<date-time> | Date created                                                                                                                                                                                                                                                                                                                                                                                                  |
| webhook\_url        | string             | Webhook URL that you want to receive events from                                                                                                                                                                                                                                                                                                                                                              |

