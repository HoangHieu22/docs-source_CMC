# Create Tenant

{% hint style="info" %}
**Note:**

* For APIs used for Shop, the API key is: \<api\_key>. The base\_url information of the [Shop](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/shop/account).
* For APIs used for Shop, the API key is: \<shop\_key>. The base\_url information of the [Partner](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/partner/account).
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger.json" path="$BASE_URL.CMCtelecom/CreateTenant" method="post" %}
[swagger.json](../../../.gitbook/assets/swagger.json)
{% endopenapi %}

**Request:**

```json
curl --location '$BASE_URL.CMCtelecom/CreateTenant' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{}'
```

**Response:**

```json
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
```

**Return data attribute structure:**

<table><thead><tr><th width="196">Parameters</th><th width="178">Data type</th><th>Describe</th></tr></thead><tbody><tr><td>connection_id</td><td>int64</td><td>Session ID</td></tr><tr><td>connection_method</td><td>string</td><td>Connection method</td></tr><tr><td>created_at</td><td>string&#x3C;date-time></td><td>Initialization time</td></tr><tr><td>domain</td><td>string</td><td>Domain of the switchboard</td></tr><tr><td>id</td><td>int64</td><td>Call center ID</td></tr><tr><td>name</td><td>string</td><td>Name of the switchboard</td></tr><tr><td>owner_id</td><td>int64</td><td>Manager ID</td></tr><tr><td>status</td><td>string</td><td><p>Status </p><p><strong><code>Z</code></strong>: Newly created </p><p><strong><code>P</code></strong>: Enable </p><p><strong><code>N</code></strong>: Disable</p></td></tr><tr><td>updated_at</td><td>string&#x3C;date-string></td><td>Update date</td></tr></tbody></table>

