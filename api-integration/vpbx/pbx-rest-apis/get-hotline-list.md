---
description: >-
  This API is used to get the list of hotlines that have been attached to the
  switchboard.
---

# Get hotline list

{% hint style="info" %}
**Note:**

* For APIs used for Shop, the API key is: \<api\_key>. The base\_url information of the [Shop](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/shop/account).
* For APIs used for Shop, the API key is: \<shop\_key>. The base\_url information of the [Partner](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/partner/account).
{% endhint %}

Support API to get list of hotlines initialized and assigned to tenant

{% openapi src="../../../.gitbook/assets/swagger.json" path="$BASE_URL.CMCtelecom/GetHotlines" method="post" %}
[swagger.json](../../../.gitbook/assets/swagger.json)
{% endopenapi %}

**Request**

```json
curl --request POST \
  --url $BASE_URL.CMCtelecom/GetHotlines \
  --header 'Content-Type: application/json' \
  --header 'Authorization: Bearer $API_KEY' \
  --data '{
    "paging": {
      "after": "",
      "before": "",
      "limit": 10,
      "sort": ""
    }
  }'
```

**Response**

```json
{
    "hotlines": [
        {
            "id": "1296512517170432451",
            "owner_id": "1259583699478577793",
            "name": "Hotline 1",
            "hotline": "0335830688",
            "network": "unknown",
            "connection_id": "1000632092361806111",
            "connection_method": "direct",
            "created_at": "2023-06-30T02:03:54.50533Z",
            "updated_at": "2023-08-03T02:28:26.75579Z",
            "status": "P",
            "description": "",
            "is_free_charge": true
        }
    ],
    "paging": {
        "before": "",
        "after": ".",
        "limit": 1,
        "sort": "",
        "prev": "Ef4jQ-DKicMBAAX_TzqeTHL7",
        "next": "Ef4jQ-DKicMBAAX_TzqeTHL7"
    }
}
```

* Explanation of some fields in the returned results:

<table><thead><tr><th width="138">Name</th><th width="125">Data type</th><th>Describe</th></tr></thead><tbody><tr><td>id</td><td>string</td><td>ID hotline</td></tr><tr><td>name</td><td>string</td><td>Hotline name</td></tr><tr><td>hotline</td><td>string</td><td>Hotline number</td></tr><tr><td>network</td><td>string</td><td>Network</td></tr><tr><td>created_at</td><td>string</td><td>Extension creation date</td></tr><tr><td>update_at</td><td>string</td><td>Last updated time</td></tr><tr><td>status</td><td>string</td><td><p>Status</p><p><strong><code>Z</code></strong>: Newly created</p><p><strong><code>P</code></strong>: Enable</p><p><strong><code>N</code></strong>: Disable</p></td></tr></tbody></table>

