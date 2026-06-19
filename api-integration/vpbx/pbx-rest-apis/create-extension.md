---
description: API to create extension
---

# Create extension

{% hint style="info" %}
**Note:**

* For APIs used for Shop, the API key is: \<api\_key>. The base\_url information of the [Shop](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/shop/account).
* For APIs used for Shop, the API key is: \<shop\_key>. The base\_url information of the [Partner](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/partner/account).
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger.json" path="$BASE_URL.CMCtelecom/CreateExtension" method="post" %}
[swagger.json](../../../.gitbook/assets/swagger.json)
{% endopenapi %}

**Request:**

```json
curl --location '$BASE_URL.CMCtelecom/CreateExtension' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "extension_number": 101,
  "hotline_id": "1296121461794938793"
}'
```

**Response Sample:**

```json
{
    "id": "string",
    "user_id": "0",
    "account_id": "string",
    "extension_number": "string",
    "extension_password": "string",
    "tenant_id": "string",
    "tenant_domain": "string",
    "hotline_id": "string",
    "created_at": "2023-08-15T14:42:20.175908+07:00",
    "updated_at": "2023-08-15T14:42:20.326398+07:00",
    "expires_at": "0001-01-01T00:00:00Z",
    "subscription_id": "string",
    "state": "Z"
}
```

<table><thead><tr><th width="204">Name</th><th width="146">Data type</th><th>Describe</th></tr></thead><tbody><tr><td>id</td><td>string</td><td>Extension ID</td></tr><tr><td>extension_number</td><td>string</td><td>Extension number</td></tr><tr><td>extension_password</td><td>string</td><td>Extension password</td></tr><tr><td>tenant_id</td><td>string</td><td>ID tenant</td></tr><tr><td>tenant_domain</td><td>string</td><td>Domain tenant</td></tr><tr><td>hotline_id</td><td>string</td><td>Hotline ID</td></tr><tr><td>created_at</td><td>string</td><td>Extension creation time</td></tr><tr><td>updated_at</td><td>string</td><td>Update time</td></tr><tr><td>expires_at</td><td>string</td><td>Expiration time</td></tr><tr><td>state</td><td>string</td><td><p>Status</p><p><strong><code>Z</code></strong>: Newly created <br><strong><code>P</code></strong>: Valid </p><p><strong><code>N</code></strong>: Expired</p></td></tr></tbody></table>
