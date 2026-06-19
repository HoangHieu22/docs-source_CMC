---
description: This API allows Partners to retrieve previously created hotline lists.
---

# Partner Get Hotline List

{% hint style="info" %}
Note

* For APIs used for Shop, the API key is: \<shop\_key>. The base\_url information of the [Partner](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/partner/account).
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger.json" path="$BASE_URL.CMCtelecom/GetPartnerHotlineList" method="post" %}
[swagger.json](../../../.gitbook/assets/swagger.json)
{% endopenapi %}

**Request:**

```
curl --location '/$BASE_URL.CMCtelecom/GetPartnerHotlineList' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "paging": {
    "after": "<string>",
    "before": "<string>",
    "limit": 0,
    "sort": "<string>"
  }
}'
```

**Response:**

```
{
  "hotlines": [
    {
      "connection_id": "string",
      "connection_method": "unknown",
      "created_at": "2019-08-24T14:15:22Z",
      "description": "string",
      "hotline": "string",
      "id": "string",
      "is_free_charge": true,
      "name": "string",
      "network": "unknown",
      "owner_id": "string",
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

**Return data attribute structure:**

<table><thead><tr><th width="197">Parameters</th><th width="206">Data type</th><th>Describe</th></tr></thead><tbody><tr><td>connection_id</td><td>string&#x3C;int64></td><td>Session ID</td></tr><tr><td>connection_method</td><td>string</td><td>Connection method</td></tr><tr><td>created_at</td><td>string&#x3C;date-time></td><td>Initialization time</td></tr><tr><td>description</td><td>string</td><td>Hotline description</td></tr><tr><td>hotline</td><td>string&#x3C;int64></td><td>Hotline number</td></tr><tr><td>id</td><td>string&#x3C;int64></td><td>Hotline ID</td></tr><tr><td>is_free_charge</td><td>boolean</td><td><p><strong><code>true</code></strong>: no balance check when calling</p><p><strong><code>false</code></strong>: check balance when calling</p></td></tr><tr><td>name</td><td>string</td><td>Hotline name</td></tr><tr><td>network</td><td>string</td><td>Network<strong><code>unknown</code></strong> <strong><code>mobifone</code></strong> <strong><code>vinaphone</code></strong> <strong><code>viettel</code></strong> <strong><code>other</code></strong></td></tr><tr><td>owner_id</td><td>string&#x3C;int64></td><td>Manager ID</td></tr><tr><td>status</td><td>string</td><td><p>Status</p><p><strong><code>Z</code></strong>: Newly created</p><p><strong><code>P</code></strong>: Enable</p><p><strong><code>N</code></strong>: Disable</p></td></tr><tr><td>updated_at</td><td>string&#x3C;date-time></td><td>Update date</td></tr></tbody></table>

