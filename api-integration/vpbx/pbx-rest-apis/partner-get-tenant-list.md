---
description: This API allows Partner to get previously created switchboard list
---

# Partner Get Tenant List

{% hint style="info" %}
Note

* For APIs used for Shop, the API key is: \<shop\_key>. The base\_url information of the [Partner](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/partner/account).
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger.json" path="$BASE_URL.CMCtelecom/GetPartnerTenantList" method="post" %}
[swagger.json](../../../.gitbook/assets/swagger.json)
{% endopenapi %}

Request

```json
curl --location '/$BASE_URL.CMCtelecom/GetPartnerTenantList' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--data '{
  "filter": {
    "name": "<string>",
    "owner_id": "<int64>"
  },
  "paging": {
    "after": "<string>",
    "before": "<string>",
    "limit": "<integer>",
    "sort": "<string>"
  }
}'
```

Response

```json
{
"paging": {
 "after": "string",
 "before": "string",
 "limit": 0,
 "next": "string",
 "prev": "string",
 "sort": "string"
},
"tenants": [
{
 "connection_id": "string",
 "connection_method": "unknown",
 "created_at": "2019-08-24T14:15:22Z",
 "domain": "string",
 "id": "string",
 "name": "string",
 "owner_id": "string",
 "status": "Z",
 "updated_at": "2019-08-24T14:15:22Z"
}
]
}
```

**Return data attribute structure:**

<table><thead><tr><th width="197">Parameters</th><th width="175">Data type</th><th>Describe</th></tr></thead><tbody><tr><td>connection_id</td><td>string &#x3C;int64></td><td>Session ID</td></tr><tr><td>connection_method</td><td>string</td><td>Connection method</td></tr><tr><td>created_at</td><td>string &#x3C;date-time></td><td>Initialization time</td></tr><tr><td>domain</td><td>string</td><td>Domain of the switchboard</td></tr><tr><td>id</td><td>string</td><td>Call center ID</td></tr><tr><td>name</td><td>string &#x3C;int64></td><td>Name of the switchboard</td></tr><tr><td>owner_id</td><td>string</td><td>Manager ID</td></tr><tr><td>status</td><td>string&#x3C;int64></td><td><p>Status</p><p><strong><code>Z</code></strong>: Newly created</p><p><strong><code>P</code></strong>: Enable</p><p><strong><code>N</code></strong>: Disable</p></td></tr><tr><td>updated_at</td><td>string</td><td>Update date</td></tr></tbody></table>

