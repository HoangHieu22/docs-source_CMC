# Get Driver Config

{% hint style="info" %}
**Note:**

* For APIs used for Shop, the API key is: \<api\_key>. The base\_url information of the [Shop](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/shop/account).
* For APIs used for Shop, the API key is: \<shop\_key>. The base\_url information of the [Partner](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/partner/account).
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger.json" path="$BASE_URL.CMCtelecom/GetDriverConfig" method="post" %}
[swagger.json](../../../.gitbook/assets/swagger.json)
{% endopenapi %}

**Request:**

```json
curl --location '$BASE_URL.CMCtelecom/GetDriverConfig' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API-KEY' \
--data '{}'
```

**Response:**

```json
{
  "connection_id": "string",
  "push_head": "string",
  "push_id": "string",
  "sip_domain": "string",
  "sip_port": 0,
  "transport": "string",
  "version": "string",
  "websocket_url": "string"
}
```

**Return data attribute structure:**

<table><thead><tr><th width="166">Parameters</th><th width="110">Data type</th><th>Describe</th></tr></thead><tbody><tr><td>connection_id</td><td>string</td><td>Session ID</td></tr><tr><td>push_head</td><td>string</td><td>Push notification method</td></tr><tr><td>push_id</td><td>string</td><td>Push notification ID</td></tr><tr><td>sip_domain</td><td>string</td><td>Switchboard domain</td></tr><tr><td>sip_port</td><td>int64</td><td>Switchboard port</td></tr><tr><td>transport</td><td>string</td><td>Connection port information</td></tr><tr><td>version</td><td>string</td><td>Switchboard version</td></tr><tr><td>websocket_url</td><td>string</td><td>Websocket connection link</td></tr></tbody></table>

