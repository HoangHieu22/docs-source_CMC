---
description: This API is used to add new employees to the Shop.
---

# Create Account User

{% hint style="info" %}
**Note:**

* For APIs used for Shop, the API key is: \<api\_key>. The base\_url information of the [Shop](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/shop/account).
* For APIs used for Shop, the API key is: \<shop\_key>. The base\_url information of the [Partner](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/partner/account).
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger.json" path="/v1/partner.Shop/CreateAccountUser" method="post" %}
[swagger.json](../../../.gitbook/assets/swagger.json)
{% endopenapi %}

**Request:**

```json
curl --location '$BASE_URL.Shop/CreateAccountUser' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API-KEY' \
--data '{
  "full_name": "<string>",
  "password": "<string>",
  "phone": "<string>"
}'
```

**Response:**

```json
{
  "block_reason": "string",
  "blocked_at": "2019-08-24T14:15:22Z",
  "created_at": "2019-08-24T14:15:22Z",
  "email": "string",
  "email_verification_sent_at": "2019-08-24T14:15:22Z",
  "email_verified_at": "2019-08-24T14:15:22Z",
  "full_name": "string",
  "id": "string",
  "is_blocked": true,
  "phone": "string",
  "phone_verification_sent_at": "2019-08-24T14:15:22Z",
  "phone_verified_at": "2019-08-24T14:15:22Z",
  "ref_aff": "string",
  "ref_sale": "string",
  "short_name": "string",
  "source": "unknown",
  "total_shop": 0,
  "updated_at": "2019-08-24T14:15:22Z"
}
```

**Request body structure:**

| Parameters | Data type | Describe       |
| ---------- | --------- | -------------- |
| full\_name | string    | Employee Name  |
| password   | string    | Login Password |
| phone      | string    | Phone number   |

**Return data attribute structure:**

| Parameters                    | Data type          | Describe                                                                                                  |
| ----------------------------- | ------------------ | --------------------------------------------------------------------------------------------------------- |
| block\_reason                 | string             | Reason for Blocking                                                                                       |
| blocked\_at                   | string\<date-time> | Time blocked                                                                                              |
| created\_at                   | string\<date-time> | Initialization time                                                                                       |
| email                         | boolean            | Email address                                                                                             |
| email\_verification\_sent\_at | string\<date-time  | Time to send verification email                                                                           |
| email\_verified\_at           | string\<date-time  | Email verification time                                                                                   |
| full\_name                    | string             | Employee Name                                                                                             |
| id                            | string             | Employee ID                                                                                               |
| is\_blocked                   | boolean            | <p>Blocked status </p><p><strong><code>True</code></strong></p><p><strong><code>False</code></strong></p> |
| phone                         | string             | Phone number                                                                                              |
| phone\_verification\_sent\_at | tring\<date-time>  | Phone number verification sending time                                                                    |
| phone\_verified\_at           | tring\<date-time>  | Phone number verification time                                                                            |
| short\_name                   | string             | Short name                                                                                                |
| total\_shop                   | int                | Total number of shops owned                                                                               |
| updated\_at                   | string\<date-time> | Update time                                                                                               |

