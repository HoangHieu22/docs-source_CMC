---
description: This API is used to get a list of previously created employees.
---

# Get List User

{% hint style="info" %}
**Note:**

* For APIs used for Shop, the API key is: \<api\_key>. The base\_url information of the [Shop](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/shop/account).
* For APIs used for Shop, the API key is: \<shop\_key>. The base\_url information of the [Partner](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/partner/account).
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger.json" path="/v1/partner.Shop/GetAccountUsers" method="post" %}
[swagger.json](../../../.gitbook/assets/swagger.json)
{% endopenapi %}

**Request:**

```json
curl --location '$BASE_URL.Shop/GetAccountUsers' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API-KEY' \
--data '{
  "filter": {
    "extension_number": "<string>",
    "has_extension": "<boolean>",
    "name": "<string>",
    "phone": "<string>",
    "user_ids": [
      "<int64>",
      "<int64>"
    ]
  },
  "paging": {
    "after": "<string>",
    "before": "<string>",
    "limit": "<integer>",
    "sort": "<string>"
  }
}'
```

**Response:**

```json
{
  "account_users": [
    {
      "account_id": "string",
      "deleted": true,
      "department_id": "string",
      "email": "string",
      "full_name": "string",
      "permissions": [
        "string"
      ],
      "phone": "string",
      "position": "string",
      "roles": [
        "string"
      ],
      "short_name": "string",
      "user_id": "string"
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

**Request body structure:**

<table><thead><tr><th width="183">Name</th><th width="133">Data type</th><th> Describe</th></tr></thead><tbody><tr><td>extension_number</td><td>string</td><td>Extension number</td></tr><tr><td>has_extension</td><td>boolean</td><td><p><strong><code>True</code></strong></p><p><strong><code>False</code></strong></p></td></tr><tr><td>name</td><td>string</td><td>Employee ID assigned to extension</td></tr><tr><td>phone</td><td>string</td><td>Employee phone number</td></tr><tr><td>user_ids</td><td>array of int64</td><td>Employee ID</td></tr></tbody></table>

**Return data attribute structure:**

| Parameters  |  Data type | Describe                                                                            |
| ----------- | ---------- | ----------------------------------------------------------------------------------- |
| account\_id | int64      | Shop owner account ID                                                               |
| deleted     | boolean    | <p><strong><code>True</code></strong></p><p><strong><code>False</code></strong></p> |
| email       | string     | Email address                                                                       |
| full\_name  | string     | Employee Name                                                                       |
| phone       | string     | Employee phone number                                                               |
| user\_id    | int64      | Employee ID                                                                         |

