---
description: This API is used to get the list of users interacting with OA
---

# Get list of users

{% hint style="info" %}


**Note:**

* For APIs used for Shops, [the Shop](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan) 's base\_url information`API key:`[`<api_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan#api-key)`.`
* For APIs used for Partners, [the Partner](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/tai-khoan) 's base\_url information`API key:`[`<shop_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/su-dung#ket-noi-lan-thu-hai-tro-di)`.`
{% endhint %}

{% openapi src="../../../.gitbook/assets/Zalo-API.json" path="/v1/shop.Zalo/ListFollowers" method="post" %}
[Zalo-API.json](../../../.gitbook/assets/Zalo-API.json)
{% endopenapi %}

**Request:**

```
curl --location '$BASE_URL.Zalo/ListFollowers' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "filter": {
    "assigned_user_id": "string",
    "date_from": "2019-08-24T14:15:22Z",
    "date_to": "2019-08-24T14:15:22Z",
    "gender": "unknown",
    "has_conversation": true,
    "name": "string",
    "oa_id": "string",
    "phone": "string",
    "state": "follow",
    "tags": [
      "string"
    ],
    "zl_user_id": "string",
    "zl_user_ids": [
      "string"
    ]
  },
  "paging": {
    "after": "string",
    "before": "string",
    "limit": 0,
    "sort": "string"
  }
}'
```

**Response:**

```
{
  "followers": [
    {
      "assigned_user_id": "string",
      "avatar": "string",
      "avatars": {
        "120": "string",
        "240": "string"
      },
      "created_at": "2019-08-24T14:15:22Z",
      "full_name": "string",
      "gender": "unknown",
      "has_conversation": true,
      "id": "string",
      "oa_id": "string",
      "phone": "string",
      "shared_info": {
        "address": "string",
        "city": "string",
        "district": "string",
        "name": "string",
        "phone": "string",
        "ward": "string"
      },
      "shop_id": "string",
      "state": "follow",
      "tags_and_notes_info": {
        "notes": [
          "string"
        ],
        "tag_names": [
          "string"
        ]
      },
      "updated_at": "2019-08-24T14:15:22Z",
      "zl_user_id": "string",
      "zl_user_id_by_app": "string"
    }
  ],
  "paging": {
    "after": "string",
    "before": "string",
    "limit": 0,
    "next": "string",
    "prev": "string",
    "sort": "string"
  }
}
```

**Request body structure**

| Parameters         | Data type                   | Describe                                                                                                                  |
| ------------------ | --------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| assigned\_user\_id | string                      | Employee ID assigned                                                                                                      |
| id                 | int64                       | OA ID                                                                                                                     |
| name               | string                      | Zalo Username                                                                                                             |
| date\_from         | string\<date-time>          | Start date                                                                                                                |
| date\_to           | string\<date-time>          | End date                                                                                                                  |
| gender             | string (pwGender) Enum      | Gender **" `unknown`" " `male`" `female`" " `other`"**                                                                    |
| has\_conversation  | boolean                     | <p><strong><code>True</code></strong>: Have a conversation</p><p><strong><code>False</code></strong>: No conversation</p> |
| phone              | string                      | User phone number                                                                                                         |
| state              | string (gqFollowState) Enum | <p><strong><code>follow</code>:</strong> Interested</p><p><strong><code>unfollow</code>:</strong> Not interested</p>      |
| tags               | Array of strings            | Labels assigned to users                                                                                                  |
| zl\_user\_id       | string                      | Zalo User ID                                                                                                              |

**Return data attribute structure**

| Parameters            | Data type                   | Describe                                                                                                                  |
| --------------------- | --------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| assigned\_user\_id    | string                      | Employee ID assigned                                                                                                      |
| avatar                | string                      | User avatar                                                                                                               |
| full\_name            | string                      | User name                                                                                                                 |
| id                    | string                      | User ID on CMC Telecom                                                                                                    |
| id                    | int64                       | OA ID                                                                                                                     |
| shared\_info          | object (mrSharedInfo)       | User consents to share information                                                                                        |
| address               | string                      | Address                                                                                                                   |
| city                  | string                      | City                                                                                                                      |
| district              | string                      | District                                                                                                                  |
| ward                  | string                      | Ward                                                                                                                      |
| name                  | string                      | Zalo Username                                                                                                             |
| created\_at           | tring\<date-time>           | Time of recording interaction                                                                                             |
| updated\_at           | string\<date-time>          | Update time                                                                                                               |
| gender                | string (pwGender) Enum      | Gender **" `unknown`" " `male`" `female`" " `other`"**                                                                    |
| has\_conversation     | boolean                     | <p><strong><code>True</code></strong>: Have a conversation</p><p><strong><code>False</code></strong>: No conversation</p> |
| phone                 | string                      | User phone number                                                                                                         |
| shop\_id              | string                      | Shop ID on CMC Telecom                                                                                                    |
| state                 | string (gqFollowState) Enum | <p><strong><code>follow</code>:</strong> Interested</p><p><strong><code>unfollow</code>:</strong> Not interested</p>      |
| tags                  | Array of strings            | Labels assigned to users                                                                                                  |
| zl\_user\_id          | string                      | Zalo User ID                                                                                                              |
| zl\_user\_id\_by\_app | string                      | Zalo user ID by app                                                                                                       |

