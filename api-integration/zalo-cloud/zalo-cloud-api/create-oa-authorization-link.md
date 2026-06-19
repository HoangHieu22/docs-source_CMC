---
description: This API is used to get the OA authorization path for the application (app).
---

# Create OA authorization link

{% hint style="info" %}
**Note:**

* For APIs used for Shops, [the Shop](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan) 's base\_url information`API key:`[`<api_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan#api-key)`.`
* For APIs used for Partners, [the Partner](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/tai-khoan) 's base\_url information`API key:`[`<shop_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/su-dung#ket-noi-lan-thu-hai-tro-di)`.`
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger.json" path="/v1/partner.Zalo/AuthorizeOA" method="post" %}
[swagger.json](../../../.gitbook/assets/swagger.json)
{% endopenapi %}

**Request:**

```
curl --location '$BASE_URL.Zalo/AuthorizeOA' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "app_id": "int64",
  "app_secret": "string",
  "redirect_uri": "string"
}'
```

**Response:**

```
{
  "url": "string"
}
```

**Request body structure**

| Parameters  | Data type | Describe                                                                                                                                 |
| ----------- | --------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| app\_id     | int64     | Application ID                                                                                                                           |
| app\_secret | string    | Application secret key                                                                                                                   |
| redirects   | string    | The callback URL is set in "Official Account Callback Url" on the app [https://developers.zalo.me/apps](https://developers.zalo.me/apps) |

**Return data attribute structure**

| Parameters |  Data type | Describe                                  |
| ---------- | ---------- | ----------------------------------------- |
| url        | string     | OA authorization link for the application |

