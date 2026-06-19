---
description: After making a call, use the following api to get the call history list
---

# Get call history

{% hint style="info" %}
**Note:**

* For APIs used for Shop, the API key is: \<api\_key>. The base\_url information of the [Shop](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/shop/account).
* For APIs used for Shop, the API key is: \<shop\_key>. The base\_url information of the [Partner](https://zns-zcc-cmctelecom.gitbook.io/te-t/english/api-integration/partner/account).
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger.json" path="$BASE_URL.CMCtelecom/ListCallLogs" method="post" %}
[swagger.json](../../../.gitbook/assets/swagger.json)
{% endopenapi %}

**Request**

```json
curl --request POST \
  --url $BASE_URL.CMCtelecom/ListCallLogs \
  --header 'Content-Type: application/json' \
  --header 'Authorization: Bearer $API_KEY' \
  --data '{
    "extension_ids": ["101"]
}'
```

**Request Sample**

```json
{
  "filter": {
    "call_number": "string",
    "call_state": "unknown",
    "date_from": "string",
    "date_to": "string",
    "direction": "unknown",
    "extension_ids": [
      "string"
    ],
    "hotline_ids": [
      "string"
    ],
    "external_id": "string",
    "external_session_id": "string"
  },
  "paging": {
    "after": "string",
    "before": "string",
    "limit": 0,
    "sort": "string"
  }
}
```

<table><thead><tr><th width="196">School name</th><th width="126">Data type</th><th></th></tr></thead><tbody><tr><td>extension_ids</td><td>string[]</td><td>List of extensions</td></tr><tr><td>call_number</td><td>string</td><td>Calling number</td></tr><tr><td>hotline_ids</td><td>string[]</td><td>Hotline list</td></tr><tr><td>call_state</td><td>enum</td><td>Call status ( <code>unknown</code> <code>answered</code> <code>not_answered</code>)</td></tr><tr><td>date_from</td><td>string</td><td>Start date (eg: "2021-03-10T17:07:19+07:00")</td></tr><tr><td>date_to</td><td>string</td><td>End date (eg: "2021-03-10T17:07:19+07:00")</td></tr><tr><td>external_id</td><td>string</td><td>Get it when making a call on web/mobile</td></tr><tr><td>external_session_id</td><td>string</td><td>Get it when making a call on web/mobile</td></tr></tbody></table>

**Response Sample**

```
{
  "call_logs": [
    {
      "call_state": "unknown",
      "call_status": "Z",
      "call_targets": [
        {
          "add_time": "2019-08-24T14:15:22Z",
          "answered_time": "2019-08-24T14:15:22Z",
          "end_reason": "string",
          "ended_time": "2019-08-24T14:15:22Z",
          "fail_code": 0,
          "ring_duration": 0,
          "ring_time": "2019-08-24T14:15:22Z",
          "status": "string",
          "target_number": "string",
          "trunk_name": "string"
        }
      ],
      "callee": "string",
      "caller": "string",
      "contact_id": "string",
      "created_at": "2019-08-24T14:15:22Z",
      "direction": "unknown",
      "duration": 0,
      "ended_at": "2019-08-24T14:15:22Z",
      "extension_id": "string",
      "external_session_id": "string",
      "id": "string",
      "note": "string",
      "recording_urls": [
        "string"
      ],
      "started_at": "2019-08-24T14:15:22Z",
      "updated_at": "2019-08-24T14:15:22Z",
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

* Explanation of some fields in the returned results

| School name     | Data type | Describe                                                        |
| --------------- | --------- | --------------------------------------------------------------- |
| extension\_id   | string    | Extension Id                                                    |
| silence         | string    | Recipient phone number                                          |
| caller          | string    | Caller phone number                                             |
| direction       | enum      | Call direction ( `unknown` `in` `out` `ext` `ext_in` `ext_out`) |
| call\_targets   | array     | List of related extensions                                      |
| recording\_urls | array     | Recording file                                                  |

**Note** :

* Response is returned in paginated fashion. Typically: `100`elements (call logs) / pages sorted by newest, pass `limit`if changes are desired.
* The response returned will be accompanied by`paging`
* Passing `next`the query string `after`in the above request will get the next page, conversely passing `prev`the query string `after`in the above request will get the previous page (if any).
