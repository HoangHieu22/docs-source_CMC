---
description: API này hỗ trợ Partner, Shop tạo các Webhook để nhận sự kiện trả về
---

# API tạo Webhook

{% hint style="info" %}
**Lưu ý:**

* Đối với các API sử dụng cho Shop thì API\_KEY: [`<api_key>`](../shop/tai-khoan.md). Thông tin base\_url của [Shop](../shop/tai-khoan.md)
* Đối với các API sử dụng cho Partner thì API\_KEY: [`<api_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/tai-khoan) - Đây là api\_key của chính Partner. Thông tin base\_url của [Partner](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/tai-khoan)&#x20;
{% endhint %}

{% openapi-operation spec="101120251" path="$BASE_URL.Webhook/CreateWebhook" method="post" %}
[OpenAPI 101120251](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a17c779b2f95366e5b9a0776d75d59aaa452328b5aa135efc876a20a75d196b6.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=dce48141f43c0191a2ad043a6888781c%2F20260619%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20260619T123806Z&X-Amz-Expires=172800&X-Amz-Signature=5aaf77108f68badb1aef921a9b100487285326f7055f1c4712bc1f405debd8b6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

**Request:**

```json
curl --location '$BASE_URL.Webhook/CreateWebhook' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "entities": [
    "call_log"
  ],
  "url": "https://example.com/webhook"
}'
```

**Response:**

```json
{
    "id": "1415096549774721835",
    "entities": [
        "call_log"
    ],
    "fields": [],
    "url": "https://example.com/webhook",
    "metadata": "",
    "created_at": "2025-09-25T03:50:25Z",
    "states": {
        "state": "ok",
        "last_sent_at": null,
        "last_error": null
    }
}
```

**Tham số Request Body**

<table><thead><tr><th width="126.5999755859375">Tên trường</th><th width="129.199951171875">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>url<mark style="color:red;">*</mark></td><td>string</td><td>Địa chỉ endpoint nhận sự kiện</td></tr><tr><td>entities<mark style="color:red;">*</mark></td><td>array of string</td><td>Danh sách loại sự kiện đăng ký, hiện tại chỉ hỗ trợ loại sự kiện:<br><code>call_log</code>: Liên quan đến lịch sử cuộc gọi<br><code>zl_oa_message</code>: Liên quan đến tin nhắn ZNS</td></tr></tbody></table>

**Các trường trong Response**

<table><thead><tr><th width="128">Tên trường</th><th width="122.20001220703125">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>id</td><td>string</td><td>ID định danh duy nhất của webhook.</td></tr><tr><td>entities</td><td>array of string</td><td>Danh sách loại sự kiện mà webhook đăng ký (ví dụ: <code>call_log,zl_oa_message</code>).</td></tr><tr><td>fields</td><td>array</td><td>Danh sách các trường dữ liệu chi tiết (nếu có).</td></tr><tr><td>url</td><td>string</td><td>Địa chỉ endpoint webhook.</td></tr><tr><td>metadata</td><td>string</td><td>Thông tin metadata tùy chọn.</td></tr><tr><td>created_at</td><td>string</td><td>Thời gian webhook được tạo.</td></tr><tr><td>state</td><td>string</td><td>Trạng thái:<br><mark style="color:red;">"ok"</mark>: Gửi thành công, webhook hoạt động bình thường<br><mark style="color:red;">"retry"</mark>: Gửi thất bại và đang trong tiến trình retry theo backoff<br><mark style="color:red;">"stop"</mark>: Đã vượt quá cấp retry cuối cùng, webhook bị vô hiệu hóa</td></tr><tr><td>last_sent_at</td><td>string</td><td>Thời điểm gần nhất hệ thống đã gửi event.</td></tr><tr><td>last_error</td><td>string</td><td>Thông tin lỗi gần nhất.</td></tr></tbody></table>

