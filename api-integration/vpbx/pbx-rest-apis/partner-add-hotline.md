---
description: This API allows Partners to add new hotlines to the system.
---

# Partner Add Hotline

{% hint style="info" %}
Note

* For APIs used for Shop, the API key is: \<shop\_key>. The base\_url information of the [Partner](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/partner/account).
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger.json" path="$BASE_URL.CMCtelecom/PartnerAddHotline" method="post" %}
[swagger.json](../../../.gitbook/assets/swagger.json)
{% endopenapi %}

Request:

```json
curl --location '/$BASE_URL.CMCtelecom/PartnerAddHotline' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "description": "<string>",
  "hotline": "<string>",
  "is_free_charge": true,
  "name": "<string>",
  "network": "mobifone",
  "owner_id": "<string>"
}'
```

**Response:**

```json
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
```

**Request body structure:**

<table><thead><tr><th width="172">Parameters</th><th width="266">Data type</th><th>Describe</th></tr></thead><tbody><tr><td>description</td><td>string</td><td>Hotline description</td></tr><tr><td>hotline <br><mark style="color:red;">require</mark></td><td>string</td><td>Hotline number to create</td></tr><tr><td>is_free_charge</td><td>boolean</td><td><strong><code>true</code></strong>: no balance check when calling <strong><code>false</code></strong>: balance check when calling</td></tr><tr><td>name <br><mark style="color:red;">required</mark></td><td>string</td><td>Hotline name</td></tr><tr><td>network</td><td>string (tcMobileNetwork) Enum</td><td>Network<strong><code>unknown</code></strong> <strong><code>mobifone</code></strong> <strong><code>vinaphone</code></strong> <strong><code>viettel</code></strong> <strong><code>other</code></strong></td></tr></tbody></table>

**Return data attribute structure:**

<table><thead><tr><th width="196">Parameters</th><th width="209">Data type</th><th>Describe</th></tr></thead><tbody><tr><td>connection_id</td><td>string&#x3C;string></td><td>Session ID</td></tr><tr><td>connection_method</td><td>string</td><td>Connection method</td></tr><tr><td>created_at</td><td>string&#x3C;date-time></td><td>Initialization time</td></tr><tr><td>description</td><td>string</td><td>Hotline description</td></tr><tr><td>hotline</td><td>string&#x3C;int64></td><td>Hotline number</td></tr><tr><td>id</td><td>string&#x3C;int64></td><td>Hotline ID</td></tr><tr><td>is_free_charge</td><td>boolean</td><td><p><strong><code>true</code></strong>: no balance check when calling</p><p><strong><code>false</code></strong>: check balance when calling</p></td></tr><tr><td>name</td><td>string</td><td>Hotline name</td></tr><tr><td>network</td><td>string </td><td>Network<strong><code>unknown</code></strong> <strong><code>mobifone</code></strong> <strong><code>vinaphone</code></strong> <strong><code>viettel</code></strong> <strong><code>other</code></strong></td></tr><tr><td>owner_id</td><td>string&#x3C;int64></td><td>Manager ID</td></tr><tr><td>status</td><td>string</td><td>Status <strong><code>Z</code></strong>: Newly created <strong><code>P</code></strong>: Enable <strong><code>N</code></strong>: Disable</td></tr><tr><td>updated_at</td><td>string&#x3C;date-time></td><td>Update date</td></tr></tbody></table>

