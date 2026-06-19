---
description: This API allows Partners to remove hotlines from the switchboard.
---

# Partner Removed Hotline From Tenant

{% hint style="info" %}
Note

* For APIs used for Shop, the API key is: \<shop\_key>. The base\_url information of the [Partner](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/partner/account).
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger.json" path="$BASE_URL.CMCtelecom/PartnerRemoveHotlineFromTenant" method="post" %}
[swagger.json](../../../.gitbook/assets/swagger.json)
{% endopenapi %}

**Request:**

```json
curl --location '/$BASE_URL.CMCtelecom/PartnerRemoveHotlineFromTenant' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "hotline_id": "<string>",
  "owner_id": "<string>"
}'
```

**Response:**

```json
{
  "removed": 0
}
```

**Structure of body request:**

<table><thead><tr><th width="188">Parameters</th><th width="127">Data type</th><th>Describe</th></tr></thead><tbody><tr><td><p>hotline_id require </p><p><mark style="color:red;">require</mark></p></td><td>string</td><td>ID hotline</td></tr><tr><td><p>owner_id require </p><p><mark style="color:red;">require</mark></p></td><td>string</td><td>Manager ID</td></tr></tbody></table>

