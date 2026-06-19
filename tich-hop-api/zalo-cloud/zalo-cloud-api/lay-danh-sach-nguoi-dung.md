---
description: API này dùng để lấy danh sách người dùng tương tác với OA
---

# Lấy danh sách người dùng

{% hint style="info" %}
**Lưu ý:**

* Đối với các API sử dụng cho Shop thì `API key:`[`<api_key>`](../../shop/tai-khoan.md#api-key)`.`Thông tin base\_url của [Shop](../../shop/tai-khoan.md)
* Đối với các API sử dụng cho Partner thì `API key:`[`<shop_key>`](../../partner/su-dung.md#ket-noi-lan-thu-hai-tro-di)`.`Thông tin base\_url của [Partner](../../partner/tai-khoan.md)
{% endhint %}

{% openapi src="../../../.gitbook/assets/Zalo__swagger .json" path="$BASE_URL.Zalo/ListFollowers" method="post" %}
[Zalo__swagger .json](<../../../.gitbook/assets/Zalo__swagger .json>)
{% endopenapi %}

**Request:**

```json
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

```json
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

**Cấu trúc body của request**

| Tham số            | Kiểu dữ liệu                | Mô tả                                                                                                                           |
| ------------------ | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| assigned\_user\_id | string                      | ID nhân viên được gán                                                                                                           |
| oa\_id             | int64                       | ID của OA                                                                                                                       |
| name               | string                      | Tên người dùng Zalo                                                                                                             |
| date\_from         | string\<date-time>          | Ngày bắt đầu                                                                                                                    |
| date\_to           | string\<date-time>          | Ngày kết thúc                                                                                                                   |
| gender             | string (pwGender) Enum      | Giới tính **"`unknown`" "`male`" "`female`" "`other`"**                                                                         |
| has\_conversation  | boolean                     | <p><strong><code>True</code></strong>: Có cuộc hội thoại</p><p><strong><code>False</code></strong>: Không có cuộc hội thoại</p> |
| phone              | string                      | Số điện thoại người dùng                                                                                                        |
| state              | string (gqFollowState) Enum | <p><strong><code>follow</code>:</strong> Đã quan tâm</p><p><strong><code>unfollow</code>:</strong> Chưa quan tâm</p>            |
| tags               | Array of strings            | Nhãn được gán cho người dùng                                                                                                    |
| zl\_user\_id       | string                      | ID người dùng Zalo                                                                                                              |

**Cấu trúc thuộc tính dữ liệu trả về**

| Tham số               | Kiểu dữ liệu                | Mô tả                                                                                                                           |
| --------------------- | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| assigned\_user\_id    | string                      | ID nhân viên được gán                                                                                                           |
| avatar                | string                      | Ảnh đại diện người dùng                                                                                                         |
| full\_name            | string                      | Tên người dùng                                                                                                                  |
| id                    | string                      | ID người dùng trên eTelecom                                                                                                     |
| oa\_id                | int64                       | ID của OA                                                                                                                       |
| shared\_info          | object (mrSharedInfo)       | Người dùng đồng ý chia sẻ thông tin                                                                                             |
| address               | string                      | Địa chỉ                                                                                                                         |
| city                  | string                      | Thành phố                                                                                                                       |
| district              | string                      | Quận, Huyện                                                                                                                     |
| ward                  | string                      | Phường                                                                                                                          |
| name                  | string                      | Tên người dùng Zalo                                                                                                             |
| created\_at           | string\<date-time>          | Thời điểm ghi nhận tương tác                                                                                                    |
| updated\_at           | string\<date-time>          | Thời điểm update                                                                                                                |
| gender                | string (pwGender) Enum      | Giới tính **"`unknown`" "`male`" "`female`" "`other`"**                                                                         |
| has\_conversation     | boolean                     | <p><strong><code>True</code></strong>: Có cuộc hội thoại</p><p><strong><code>False</code></strong>: Không có cuộc hội thoại</p> |
| phone                 | string                      | Số điện thoại người dùng                                                                                                        |
| shop\_id              | string                      | ID shop trên eTelecom                                                                                                           |
| state                 | string (gqFollowState) Enum | <p><strong><code>follow</code>:</strong> Đã quan tâm</p><p><strong><code>unfollow</code>:</strong> Chưa quan tâm</p>            |
| tags                  | Array of strings            | Nhãn được gán cho người dùng                                                                                                    |
| zl\_user\_id          | string                      | ID người dùng Zalo                                                                                                              |
| zl\_user\_id\_by\_app | string                      | ID người dùng Zalo theo app                                                                                                     |



