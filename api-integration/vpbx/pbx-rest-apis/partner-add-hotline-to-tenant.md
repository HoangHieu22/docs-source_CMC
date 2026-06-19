---
description: This API allows Partners to assign hotlines to the switchboard.
---

# Partner Add Hotline To Tenant

{% hint style="info" %}
Note

* For APIs used for Shop, the API key is: \<shop\_key>. The base\_url information of the [Partner](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/partner/account).
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger.json" path="$BASE_URL.CMCtelecom/PartnerAddHotlineToTenant" method="post" %}
[swagger.json](../../../.gitbook/assets/swagger.json)
{% endopenapi %}

**Request:**

```json
curl --location '/$BASE_URL.CMCtelecom/PartnerAddHotlineToTenant' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "hotline_id": "<string>",
  "tenant_id": "<string>"
}'
```

**Response:**

```json
{
  "updated": 0
}
```

**Structure of body request:**

<table><thead><tr><th width="183">Parameters</th><th width="145">Data type</th><th>Describe</th></tr></thead><tbody><tr><td>hotline_id require <br><mark style="color:red;">require</mark></td><td>string</td><td>ID hotline</td></tr><tr><td><p>tenant_id require </p><p><mark style="color:red;">require</mark></p></td><td>string</td><td>Call center ID</td></tr></tbody></table>

