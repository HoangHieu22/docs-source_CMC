# Remove User Of Extension

{% hint style="info" %}
**Note:**

* For APIs used for Shop, the API key is: \<api\_key>. The base\_url information of the [Shop](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/shop/account).
* For APIs used for Shop, the API key is: \<shop\_key>. The base\_url information of the [Partner](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/partner/account).
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger.json" path="$BASE_URL.CMCtelecom/RemoveUserOfExtension" method="post" %}
[swagger.json](../../../.gitbook/assets/swagger.json)
{% endopenapi %}

**Request:**

```json
curl --location '$BASE_URL.CMCtelecom/RemoveUserOfExtension' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "extension_id": "<int64>",
  "user_id": "<int64>"
}'
```

**Response:**

```json
{
  "updated": 0
}
```

**Request body structure:**

| School name   | Data type |  Describe    |
| ------------- | --------- | ------------ |
| extension\_id | int64     | Extension ID |
| user\_id      | int64     | Employee ID  |

**Return data attribute structure:**

| School name |  Data type | Describe                                                                                                  |
| ----------- | ---------- | --------------------------------------------------------------------------------------------------------- |
| updated     | int        | <p>Status <br><strong><code>0</code></strong>: Failed <br><strong><code>1</code></strong>: Successful</p> |

