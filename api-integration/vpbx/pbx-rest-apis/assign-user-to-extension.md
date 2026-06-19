---
description: >-
  In order for employees to be able to make calls on the system, it is necessary
  to assign extensions to employees.
---

# Assign User To Extension

{% hint style="info" %}
**Note:**

* For APIs used for Shop, the API key is: \<api\_key>. The base\_url information of the [Shop](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/shop/account).
* For APIs used for Shop, the API key is: \<shop\_key>. The base\_url information of the [Partner](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/partner/account).
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger.json" path="$BASE_URL.CMCtelecom/AssignUserToExtension" method="post" %}
[swagger.json](../../../.gitbook/assets/swagger.json)
{% endopenapi %}

**Request:**

```json
curl --location '$BASE_URL.CMCtelecom/AssignUserToExtension' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "extension_id": "<int64>",
  "user_id": "<int64>"
}'
```

**Response:**

```json
{
  "updated": 0
}
```

**Request body structure:**

| School name                                                      | Data type | Describe     |
| ---------------------------------------------------------------- | --------- | ------------ |
| <p>extension_id <br><mark style="color:red;">required</mark></p> | int64     | Extension ID |
| <p>user_id </p><p><mark style="color:red;">required</mark></p>   | int64     | Employee ID  |

**Return data attribute structure:**

| School name | Data type | Describe                                                                                                        |
| ----------- | --------- | --------------------------------------------------------------------------------------------------------------- |
| updated     | int       | <p>Status </p><p><strong><code>0</code></strong>: Failed </p><p><strong><code>1</code></strong>: Successful</p> |

