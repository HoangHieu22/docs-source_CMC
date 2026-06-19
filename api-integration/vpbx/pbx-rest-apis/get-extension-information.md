---
description: >-
  After successfully creating an extension, use the extension number
  (extension_number) to get the extension information (password, domain ...),
  for the purpose of logging in and making calls on this ex
---

# Get extension information

{% hint style="info" %}
**Note:**

* For APIs used for Shop, the API key is: \<api\_key>. The base\_url information of the [Shop](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/shop/account).
* For APIs used for Shop, the API key is: \<shop\_key>. The base\_url information of the [Partner](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/partner/account).
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger.json" path="$BASE_URL.CMCtelecom/GetExtensionInfo" method="post" %}
[swagger.json](../../../.gitbook/assets/swagger.json)
{% endopenapi %}

**Request**

```json
curl --request POST \
  --url $BASE_URL.CMCtelecom/GetExtensionInfo \
  --header 'Content-Type: application/json' \
  --header 'Authorization: Bearer $API_KEY' \
  --data '{
    "extension_number": "101"
}'
```

**Response**

```json
{
  "extension_number": "101",
  "extension_password": "",
  "tenant_domain": "",
  "expires_at": ""
}
```



<table><thead><tr><th width="203">School name</th><th width="104">Data type</th><th>Describe</th></tr></thead><tbody><tr><td>extension_number</td><td>string</td><td>Extension number</td></tr><tr><td>extension_password</td><td>string</td><td>Extension password</td></tr><tr><td>tenant_domain</td><td>string</td><td>Switchboard domain</td></tr><tr><td>expires_at</td><td>string</td><td>Extension Expiration Date (eg: "2021-03-10T17:07:19+07:00")</td></tr></tbody></table>

