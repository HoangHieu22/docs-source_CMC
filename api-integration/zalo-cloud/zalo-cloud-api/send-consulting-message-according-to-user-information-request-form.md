# Send Consulting message according to user information request form

{% hint style="info" %}
**Note:**

* For APIs used for Shops, [the Shop](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan) 's base\_url information`API key:`[`<api_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan#api-key)`.`
* For APIs used for Partners, [the Partner](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/tai-khoan) 's base\_url information`API key:`[`<shop_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/su-dung#ket-noi-lan-thu-hai-tro-di)`.`
{% endhint %}

{% openapi src="../../../.gitbook/assets/Zalo-API.json" path="/v1/shop.Zalo/RequestUserInfo" method="post" %}
[Zalo-API.json](../../../.gitbook/assets/Zalo-API.json)
{% endopenapi %}

**Request:**

```
curl --location 'BASE_URL.Zalo/RequestUserInfo' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "oa_id": "string",
  "zl_user_id": "string"
}'
```

**Response:**

```
{
  "updated": 0
}
```

**Request body structure**

| Parameters   | Data type | Describe     |
| ------------ | --------- | ------------ |
| id           | string    | OA ID        |
| zl\_user\_id | string    | Zalo User ID |

