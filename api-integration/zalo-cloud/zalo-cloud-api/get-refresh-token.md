---
description: >-
  This API is used to get refresh token, you need to re-authorize OA for the
  application (app). Then call API "Connect OA".
---

# Get refresh token

{% hint style="info" %}
**Note:**

* For APIs used for Shops, [the Shop](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan) 's base\_url information`API key:`[`<api_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan#api-key)`.`
* For APIs used for Partners, [the Partner](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/tai-khoan) 's base\_url information`API key:`[`<shop_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/su-dung#ket-noi-lan-thu-hai-tro-di)`.`
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger.json" path="/v1/partner.Zalo/RefreshToken" method="post" %}
[swagger.json](../../../.gitbook/assets/swagger.json)
{% endopenapi %}

**Request:**

```
curl --location '$BASE_URL.Zalo/RefreshToken' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
    "oa_id": "int64"
}'
```

**Response**

```
{
  "url": "string"
}
```

**Request body structure**

| Parameters | Data type | Describe |
| ---------- | --------- | -------- |
| id         | int64     | OA ID    |

**Return data attribute structure**

|     |        |                               |
| --- | ------ | ----------------------------- |
| url | string | OA authorization link for app |

