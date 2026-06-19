---
description: >-
  This API is used to get OA information such as: Message sending quality, ZNS
  message quota, tag 3 message quota (after-sales),....
---

# Get OA information

{% hint style="info" %}
**Note:**

* For APIs used for Shops, [the Shop](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan) 's base\_url information`API key:`[`<api_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan#api-key)`.`
* For APIs used for Partners, [the Partner](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/tai-khoan) 's base\_url information`API key:`[`<shop_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/su-dung#ket-noi-lan-thu-hai-tro-di)`.`
{% endhint %}

{% openapi src="../../../.gitbook/assets/Zalo-API.json" path="/v1/shop.Zalo/GetShopOA" method="post" %}
[Zalo-API.json](../../../.gitbook/assets/Zalo-API.json)
{% endopenapi %}

Request:

```json
curl --location '/$BASE_URL.Zalo/GetShopOA' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--data '{
  "oa_id": "string"
}'
```

**Response:**

```json
{
  "app_id": "string",
  "avatar": "string",
  "connection_id": "string",
  "connection_method": "unknown",
  "cover": "string",
  "created_at": "2019-08-24T14:15:22Z",
  "current_quality": "unknown",
  "daily_quota": 0,
  "daily_quota_promotion": 0,
  "description": "string",
  "estimated_next_month_promotion_quota": 0,
  "expires_at": "2019-08-24T14:15:22Z",
  "is_verified": true,
  "last_week_quality": "unknown",
  "monthly_promotion_quota": 0,
  "name": "string",
  "oa_id": "string",
  "onwer_id": "string",
  "remaining_monthly_promotion_quota": 0,
  "remaining_quota": 0,
  "shop_id": "string",
  "status": "Z",
  "updated_at": "2019-08-24T14:15:22Z",
  "webhook_url": "string"
}
```

**Cấu trúc body của request**

| Parameter | Data type |  Description |
| --------- | --------- | ------------ |
| oa\_id    | int64     | OA ID        |

**Data attribute structure returns**

<table><thead><tr><th width="200">Parameter</th><th width="144"> Data type</th><th>Description</th></tr></thead><tbody><tr><td>app_id</td><td>int64</td><td>ID of the application</td></tr><tr><td>avatar</td><td>string</td><td>Path to cover photo of OA</td></tr><tr><td>connection_id</td><td>int64</td><td>Connection ID</td></tr><tr><td>connection_method</td><td>string</td><td><p>Connection method</p><p><strong><code>unknown</code></strong> <strong><code>builtin</code></strong> <strong><code>direct</code></strong></p></td></tr><tr><td>description</td><td>string</td><td>Description</td></tr><tr><td>is_verified</td><td>boolean</td><td><p><strong><code>True</code></strong>: OA is verify</p><p><strong><code>False</code></strong>: OA has not been verify</p></td></tr><tr><td>name</td><td>string</td><td>OA name</td></tr><tr><td>oa_id</td><td>int64</td><td>OA ID</td></tr><tr><td>owner_id</td><td>int64</td><td>The shop owner ID on the CMC Telecom system</td></tr><tr><td>shop_id</td><td>int64</td><td>The shop's ID on the CMC Telecom system</td></tr><tr><td>status</td><td>string</td><td><p>Status</p><p><strong><code>P</code></strong>: Connecting</p><p><strong><code>N</code></strong>: Disconnect</p></td></tr><tr><td>current_quality</td><td>string</td><td><p>Quality sends ZNS notifications in the nearest 48 hours of OA.</p><ul><li><strong>HIGH</strong> - Good quality level</li><li><strong>MEDIUM</strong> - Average quality level</li><li><strong>LOW</strong> - Poor quality level</li><li><strong>UNDEFINED</strong> - The level of OA quality has not been determined (where OA does not send any ZNS notifications within the evaluation time frame)</li></ul></td></tr><tr><td>las_week_quality</td><td>string</td><td><p>Quality sends ZNS notifications in the last 7 days of OA.</p><p>The values returned:</p><ul><li><strong>HIGH</strong> - Good quality level</li><li><strong>MEDIUM</strong> - Average quality level</li><li><strong>LOW</strong> - Poor quality level</li><li><strong>UNDEFINED</strong> - The level of OA quality has not been determined (where OA does not send any ZNS notifications within the evaluation time frame)</li></ul></td></tr><tr><td>daily_quota</td><td>int</td><td>ZNS OA notification number is sent in 1 day.</td></tr><tr><td>renmaining_quota</td><td>int</td><td>ZNS OA notification number is sent on the remaining day.</td></tr><tr><td>daily_quota_promotion</td><td>int</td><td>OA post-sales ZNS news is sent during the day. Note: From 1/11, this attribute will return null values</td></tr><tr><td>monthly_promotion_quota</td><td>int</td><td>OA aftermarket ZNS news is sent in the month.</td></tr><tr><td>remaining_monthly_promotion_quota</td><td>int</td><td>The remaining post-sales ZNS news number OA is sent in the month.</td></tr><tr><td>estimated_next_month_promotion_quota</td><td>int</td><td>Expected aftermarket ZNS news that OA can send in the next month.</td></tr><tr><td>expires_at</td><td>string&#x3C;date-time></td><td>Expiry time of refresh token</td></tr><tr><td>updated_at</td><td>string&#x3C;date-time></td><td>Updated date</td></tr><tr><td>created_at</td><td>string&#x3C;date-time></td><td>Created date</td></tr></tbody></table>

