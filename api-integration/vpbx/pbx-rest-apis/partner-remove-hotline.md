---
description: This API allows Partner to remove hotline from the system.
---

# Partner Remove Hotline

{% hint style="info" %}
Note

* For APIs used for Shop, the API key is: \<shop\_key>. The base\_url information of the [Partner](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/partner/account).
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger.json" path="$BASE_URL.CMCtelecom/PartnerRemoveHotline" method="post" %}
[swagger.json](../../../.gitbook/assets/swagger.json)
{% endopenapi %}

**Request:**

```json
curl --location '/$BASE_URL.CMCtelecom/PartnerRemoveHotline' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "id": "<string>"
}'
```

**Response:**

```json
{
  "removed": 0
}
```

**Structure of body request:**

<table><thead><tr><th width="161">Parameters</th><th> Data type</th><th>Describe</th></tr></thead><tbody><tr><td><p>id require </p><p><mark style="color:red;">require</mark></p></td><td>string</td><td>ID hotline</td></tr></tbody></table>

