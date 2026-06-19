# Get extension list

{% hint style="info" %}
**Note:**

* For APIs used for Shop, the API key is: \<api\_key>. The base\_url information of the [Shop](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/shop/account).
* For APIs used for Shop, the API key is: \<shop\_key>. The base\_url information of the [Partner](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/partner/account).
{% endhint %}

API used to get the list of initialized extensions

{% openapi src="../../../.gitbook/assets/swagger.json" path="$BASE_URL.CMCtelecom/GetExtensions" method="post" %}
[swagger.json](../../../.gitbook/assets/swagger.json)
{% endopenapi %}

**Request**

```json
curl --request POST \
  --url $BASE_URL.CMCtelecom/GetExtensions \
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
    "extensions": [
        {
            "id": "1341774216891066117",
            "user_id": "0",
            "account_id": "1259583697949455745",
            "extension_number": "107",
            "extension_password": "",
            "tenant_id": "1259585067728984007",
            "tenant_domain": "",
            "hotline_id": "1296512517170432451",
            "created_at": "2024-05-07T07:58:29.843654Z",
            "updated_at": "2024-05-07T07:58:29.843654Z",
            "expires_at": "2024-06-06T07:58:29.811713Z",
            "subscription_id": "1341774216823025419",
            "state": "Z"
        }
    ],
    "paging": {
        "before": "",
        "after": ".",
        "limit": 1,
        "sort": "",
        "prev": "Ep7wio6R5wUBAAYX2I03Msb7",
        "next": "Ep7wio6R5wUBAAYX2I03Msb7"
    }
}
```

* Explanation of some fields in the returned results:

<table><thead><tr><th width="199">School name</th><th width="134">Data type</th><th> Describe</th></tr></thead><tbody><tr><td>id</td><td>string</td><td>Extension ID</td></tr><tr><td>extension_number</td><td>string</td><td>Extension number</td></tr><tr><td>extension_password</td><td>string</td><td>Extension password</td></tr><tr><td>tenant_domain</td><td>string</td><td>Switchboard domain</td></tr><tr><td>hotline_id</td><td>string</td><td>Hotline ID assigned to extension</td></tr><tr><td>created_at</td><td>string</td><td>Extension creation date</td></tr><tr><td>expires_at</td><td>string</td><td>Extension Expiration Date (eg: "2021-03-10T17:07:19+07:00")</td></tr></tbody></table>

