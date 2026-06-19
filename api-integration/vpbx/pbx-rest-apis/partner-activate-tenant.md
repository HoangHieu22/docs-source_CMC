---
description: >-
  To attach a hotline or add a new extension, the switchboard needs to be
  activated. This API allows the Partner to activate the switchboard.
---

# Partner Activate Tenant

{% hint style="info" %}
Note

* For APIs used for Shop, the API key is: \<shop\_key>. The base\_url information of the [Partner](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/partner/account).
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger.json" path="$BASE_URL.CMCtelecom/PartnerActivateTenant" method="post" %}
[swagger.json](../../../.gitbook/assets/swagger.json)
{% endopenapi %}

Request:

```json
curl --location '/$BASE_URL.CMCtelecom/PartnerActivateTenant' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "hotline_id": "<string>",
  "connection_id": "<string>",
  "owner_id": "<string>",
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

<table><thead><tr><th width="213">Parameters</th><th width="135">Data type</th><th> Describe</th></tr></thead><tbody><tr><td><p>connection_id require</p><p><mark style="color:red;">require</mark></p></td><td>string</td><td>Session ID (this information is obtained during the switchboard creation step or the API to get the switchboard list)</td></tr><tr><td>hotline_id</td><td>string</td><td>ID hotline</td></tr><tr><td><p>owner_id require </p><p><mark style="color:red;">require</mark></p></td><td>string</td><td>Manager ID (this information is obtained during the switchboard creation step or the API to get the switchboard list)</td></tr><tr><td><p>tenant_id require </p><p><mark style="color:red;">require</mark></p></td><td>string</td><td>Call center ID (this information is obtained in the call center creation step or the API to get the list of call centers)</td></tr></tbody></table>

