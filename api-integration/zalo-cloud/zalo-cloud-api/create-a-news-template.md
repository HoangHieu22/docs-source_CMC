# Create a news template

{% hint style="info" %}
**Note:**

* For APIs used for Shops, [the Shop](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan) 's base\_url information`API key:`[`<api_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan#api-key)`.`
* For APIs used for Partners, [the Partner](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/tai-khoan) 's base\_url information`API key:`[`<shop_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/su-dung#ket-noi-lan-thu-hai-tro-di)`.`
{% endhint %}

{% openapi src="../../../.gitbook/assets/Zalo-API.json" path="/v1/shop.Zalo/CreateTemplate" method="post" %}
[Zalo-API.json](../../../.gitbook/assets/Zalo-API.json)
{% endopenapi %}

**Request:**

```
curl --location '$BASE_URL.Zalo/CreateTemplate' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
"oa_id": "<int64>",
"template_id": "<integer>",
"type": "<string>"
}'
```

**Response:**

```
{
  "apply_template_quota": true,
  "created_at": "2019-08-24T14:15:22Z",
  "price": 0,
  "template_daily_quota": 0,
  "template_id": 0,
  "template_name": "string",
  "template_params": [
    {
      "accept_null": true,
      "max_length": 0,
      "min_length": 0,
      "name": "string",
      "require": true,
      "type": "string"
    }
  ],
  "template_quality": "unknown",
  "template_remaining_quota": 0,
  "template_status": "unknown",
  "template_tag": "unknown",
  "timeout": 0,
  "type": "unknown",
  "updated_at": "2019-08-24T14:15:22Z"
}
```

**Request body structure**

| Parameters   |  Data type | Describe                                          |
| ------------ | ---------- | ------------------------------------------------- |
| id           | int64      | OA ID                                             |
| template\_id | integer    | ID of the message                                 |
| type         | string     | Enum: **"unknown" "text" "otp" "table" "rating"** |

**Return data attribute structure**

| Parameters                 | Data type          |  Describe                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| -------------------------- | ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| template\_id               | integer            | ID of the message                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| template\_name             | string             | Name of the message                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| price                      | integer            | Unit price of the ad                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| timeout                    | integer            | Sample charge time                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| apply\_template\_quota     | boolean            | <p><strong><code>True</code></strong></p><p><strong><code>False</code></strong></p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| template\_daily\_quota     | integer            | Number of messages ZNS can send in 1 day                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| template\_quality          | string             | <p><br><strong><code>unknown</code></strong>: Unknown</p><p><strong><code>UNDEFINED</code></strong>: OA quality level not determined (in case OA does not send any ZNS notification within the assessment time frame) <strong><code>LOW</code></strong>: Poor quality level</p><p><strong><code>MEDIUM</code></strong>: Medium quality level </p><p><strong><code>HIGH</code></strong>: High quality level</p>                                                                                                                                                                                                             |
| template\_remaining\_quota | integer            | Number of messages ZNS can send remaining in 1 day                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| template\_status           | string             | <p>Message status </p><p><strong><code>unknown</code></strong>: Unknown <strong><code>PENDING_REVIEW</code></strong>: In progress </p><p><strong><code>DISABLE</code></strong>: Locked </p><p><strong><code>ENABLE</code></strong>: Approved <strong><code>REJECT</code></strong>: Rejected</p><p><br></p>                                                                                                                                                                                                                                                                                                                 |
| template\_tag              | string             | <p>Message level <strong><code>unknown</code></strong>: Unknown</p><p><strong><code>OTP</code></strong>: Tin OTP (member 0)</p><p><strong><code>IN_TRANSACTION</code></strong>: Confirm/Update transaction information (Tag 1)</p><p><strong><code>POST_TRANSACTION</code></strong>: Support related services after transaction (Tag 2)</p><p><strong><code>ACCOUNT_UPDATE</code></strong>: Update account information (Tag 3)</p><p><strong><code>GENERAL_UPDATE</code></strong>: Change service information (Tag 4)</p><p><strong><code>FOLLOW_UP</code></strong>: Promotional announcement to old customers (Tag 5)</p> |
| template\_params           | array object       | List of record attributes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| updated\_at                | string\<date-time> | Update time                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| created\_at                | string\<date-time> | Creation time                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |

