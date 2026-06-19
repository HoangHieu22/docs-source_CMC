---
description: Sau khi thực hiện cuộc gọi, sử dụng api sau để lấy danh sách lịch sử cuộc gọi
---

# Lấy lịch sử cuộc gọi

{% hint style="info" %}
**Lưu ý:**

* Đối với các API sử dụng cho Shop thì `API key:`[`<api_key>`](../../shop/tai-khoan.md#api-key)`.`Thông tin base\_url của [Shop](../../shop/tai-khoan.md)
* Đối với các API sử dụng cho Partner thì `API key:`[`<shop_key>`](../../partner/su-dung.md#ket-noi-lan-thu-hai-tro-di)`.`Thông tin base\_url của [Partner](../../partner/tai-khoan.md)
{% endhint %}

{% openapi src="../../../.gitbook/assets/swagger_partner_v2.json" path="$BASE_URL.CMCtelecom/ListCallLogs" method="post" %}
[swagger_partner_v2.json](../../../.gitbook/assets/swagger_partner_v2.json)
{% endopenapi %}

**Headers**

| Name            | Type   | Description      |
| --------------- | ------ | ---------------- |
| Content-Type\*  |        | application/json |
| Authorization\* | String | Bearer $API\_KEY |

**Request Body**

| Name             | Type  | Description |
| ---------------- | ----- | ----------- |
| extension\_ids\* | array | \["101"]    |

200: OK

```json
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

| Tên trường            | Kiểu dữ liệu | Mô tả                                                     |
| --------------------- | ------------ | --------------------------------------------------------- |
| extension\_ids        | string\[]    | Danh sách máy nhánh                                       |
| call\_number          | string       | Số gọi                                                    |
| hotline\_ids          | string\[]    | Danh sách hotline                                         |
| call\_state           | enum         | Trạng thái cuộc gọi (`unknown` `answered` `not_answered`) |
| date\_from            | string       | Ngày bắt đầu (VD: "2021-03-10T17:07:19+07:00")            |
| date\_to              | string       | Ngày kết thúc (VD: "2021-03-10T17:07:19+07:00")           |
| external\_id          | string       | Lấy được khi thực hiện cuộc gọi ở web/mobile              |
| external\_session\_id | string       | Lấy được khi thực hiện cuộc gọi ở web/mobile              |

**Response Sample**

```json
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

* Giải thích một số fields ở kết quả trả về

| Tên trường      | Kiểu dữ liệu | Mô tả                                                          |
| --------------- | ------------ | -------------------------------------------------------------- |
| extension\_id   | string       | Id của máy nhánh                                               |
| callee          | string       | Số điện thoại người nhận                                       |
| caller          | string       | Số điện thoại người gọi                                        |
| direction       | enum         | Hướng cuộc gọi (`unknown` `in` `out` `ext` `ext_in` `ext_out`) |
| call\_targets   | array        | Danh sách các máy nhánh liên quan                              |
| recording\_urls | array        | File ghi âm                                                    |

**Lưu ý**:

* Response trả về theo kiểu phân trang. Thông thường: `100` phần tử (call logs) / trang sắp xếp theo thứ tự mới nhất, truyền `limit` nếu muốn thay đổi.
* Response trả về sẽ kèm theo `paging`
* Truyền `next` vào query string `after` ở request trên sẽ lấy được trang tiếp theo, ngược lại truyền `prev` vào query string `after` ở request trên sẽ lấy được trang trước (nếu có).
