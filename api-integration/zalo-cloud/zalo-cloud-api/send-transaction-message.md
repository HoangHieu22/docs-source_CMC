# Send transaction message

{% hint style="info" %}
**Note:**

* For APIs used for Shops, [the Shop](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan) 's base\_url information`API key:`[`<api_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan#api-key)`.`
* For APIs used for Partners, [the Partner](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/tai-khoan) 's base\_url information`API key:`[`<shop_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/su-dung#ket-noi-lan-thu-hai-tro-di)`.`
{% endhint %}

{% openapi src="../../../.gitbook/assets/SendZNSTxn__swagger.json" path="$BASE_URL.Zalo/SendZNSTxn" method="post" %}
[SendZNSTxn__swagger.json](../../../.gitbook/assets/SendZNSTxn__swagger.json)
{% endopenapi %}

**Request:**

```json
curl --location 'BASE_URL.Zalo/SendZNSTxn' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "language": "unknown",
  "message": {
    "buttons": [
      {
        "image_icon": "string",
        "payload": {
          "url": "string"
        },
        "title": "string",
        "type": "unknown"
      }
    ],
    "content_banner": {
      "attachment_id": "string"
    },
    "content_header": {
      "align": "string",
      "content": "string"
    },
    "content_table": [
      {
        "key": "string",
        "style": "string",
        "value": "string"
      }
    ],
    "content_text": {
      "align": "string",
      "content": "string"
    }
  },
  "oa_id": "string",
  "recipient": {
    "user_id": "string"
  },
  "template_type": "unknown"
}'
```

**Response:**

```json
{
  "message_id": "string"
}
```

**Request body structure**

<table><thead><tr><th width="154">Parameters</th><th width="115">Data type</th><th>Describe</th></tr></thead><tbody><tr><td>language</td><td>string</td><td><p>Language used for the message Input value:</p><ul><li><code>language</code> = <strong>WE</strong></li></ul><p>or</p><ul><li><code>language</code> = <strong>IN</strong></li></ul><p>When selecting a language, the default content of the message will switch to the corresponding language.</p></td></tr><tr><td>buttons</td><td>array</td><td>CTA buttons (optional, up to 4 buttons)</td></tr><tr><td>image_icon</td><td>string</td><td><p>Can transmit:</p><ul><li>image url of the image</li><li>attachment_id after using image upload API</li><li>leave blank or “default”: to use Zalo's default icon image</li></ul><p>Note: Optimal image size: 100px * 100px</p></td></tr><tr><td>payload</td><td>object (mrButtonPayload)</td><td><p><mark style="color:red;"><strong>content</strong></mark> </p><p><mark style="color:red;"><strong>phone_code url</strong></mark></p></td></tr><tr><td>title</td><td>string</td><td><p>Button Title</p><p>Note: Title cannot exceed 35 characters</p></td></tr><tr><td>type</td><td>string (thTemplateTxnButtonType)</td><td><p></p><p>Type of action that will be performed when the interested person clicks <mark style="color:red;"><strong><code>oa.open.url</code></strong></mark><strong>:</strong> Data is a Url that will be opened in the Zalo application when the interested person clicks the button. For example:</p><pre><code>{
    "image_icon": "string",
    "payload": {
        "url": "string"
    },
    "title": "string",
    "type": "unknown"
}
</code></pre><ul><li><strong>Note:</strong> The limit for the "title" attribute is 100 characters.</li></ul><p><mark style="color:red;"><strong><code>oa.query.show</code></strong></mark>: Data is a string of characters, for example “#callback_data”. When the interested person clicks the button, the system will send a message containing the content in the data from the interested person to the Official Account. This message will appear in the chat window on the interested person's computer.</p><ul><li><p><strong>Attention:</strong></p><ul><li>The limit for the "title" attribute is 100 characters.</li><li>The limit for the "payload" attribute is 1000 characters.</li></ul></li></ul><p><mark style="color:red;"><strong><code>oa.query.hide</code></strong></mark>: Data is a string of characters, for example “#callback_data”. When the interested person clicks the button, the system will send a message containing the content in the data from the interested person to the Official Account. This message will be hidden in the chat window on the interested person's computer.</p><ul><li><p><strong>Attention:</strong></p><ul><li>The limit for the "title" attribute is 100 characters.</li><li>The limit for the "payload" attribute is 1000 characters.</li></ul></li></ul><p><strong><code>oa.open.sms</code></strong>: The json object data contains 2 properties “content” and “phoneCode”. For example:</p><pre><code>{
    "payload": {
        "content": "sting",
        "phone_code": "string"
    },
    "title": "OPEN SMS",
    "type": "oa.open.sms"
}
</code></pre><p>When the interested person clicks on the button, the SMS window on the interested person's phone will open with 2 available information: phone code and message content in data.</p><ul><li><p><strong>Attention:</strong></p><ul><li>The limit for the "title" attribute is 100 characters.</li><li>The "content" attribute has a limit of 160 characters.</li></ul></li></ul><p><mark style="color:red;"><strong><code>oa.open.phone</code></strong></mark>: Phone number data will be entered when turning on the calling application, for example:</p><pre><code>{
    "payload": {
        "phone_code": "string"
    },
    "title": "OPEN PHONE",
    "type": "oa.open.phone"
}
</code></pre><p>When the interested person clicks on the button, the call window on the interested person's phone will open with the available information as the phone number in the data.</p><ul><li><strong>Note:</strong> The limit for the "title" attribute is 100 characters.</li></ul></td></tr><tr><td>content_banner</td><td>object (mrContentBanner)</td><td><p><mark style="color:red;"><strong><code>attachment_id</code></strong></mark>: ID of the image you want to use (received via the file upload API) </p><p><mark style="color:red;"><strong><code>image_url</code></strong></mark>: Path to the image Supported image formats: jpg and png</p><p>Maximum size: 1MB Image aspect ratio (height : width): from 1:5 to 1:1 (square image)</p><p><em>Note: only use 1 of the 2 variables image_url or attachment_id</em></p></td></tr><tr><td>content_header</td><td>object (mrContentHeader)</td><td><p><mark style="color:red;"><strong><code>content</code></strong></mark>: The content of the header, up to 100 characters.</p><p><mark style="color:red;"><strong><code>align</code></strong></mark>: Accepts 3 values</p><ul><li>left (or blank): left margin</li><li>center: center margin</li><li>right: right margin</li></ul></td></tr><tr><td>content_table</td><td>Array</td><td><p></p><p><strong>The structure of an element in a table is:</strong></p><pre><code>{
  "key": "key value", // maxlength = 35
  "value": "value of value" // maxlength = 100
}
</code></pre><ul><li><p>In which must have 1 of the 2 following elements:</p><ul><li><p>VN:</p><pre><code>{
  "key": "Mã...", // bắt đầu là "Mã", dùng định danh người nhận
  "value": "Giá trị tự do"
}
</code></pre><p>EN:</p><pre><code>{
  "key": "...Code...", // must contain "Code" in key 
  "value": "Free value"
}
</code></pre></li></ul><p>or</p><ul><li><p>VN:</p><pre><code>{
  "key": "Tên khách hàng", // key có giá trị cố định "Tên khách hàng"
  "value": "Giá trị tự do"
}
</code></pre><p>EN:</p><pre><code>{
  "key": "Customer Name", // key has fixed value "Customer Name"
  "value": "Free value"
}
</code></pre></li></ul></li><li><p>The "Status" key is the only key currently allowed to use the "Style" parameter:</p><ul><li><p>VN:</p><pre><code>{
   "key": "Trạng thái" // key có giá trị cố định "Trạng thái"
   "value": "Giá trị tự do"
   "style": "yellow" // Giá trị hợp lệ: green, blue, yellow, red, grey
}
</code></pre><p>EN:</p><pre><code>{
   "key": "Status" // key has fixed value "Status"
   "value": "Free value"
   "style": "yellow" // Valid values: green, blue, yellow, red, grey
}
</code></pre></li><li>Values ​​of  "style": <strong>green, blue, yellow, red, grey</strong></li></ul></li><li>In addition to the system elements specified above, the developer can declare up to 5 additional arbitrary elements.</li></ul></td></tr><tr><td>content_text</td><td>object (mrContentText)</td><td><p><mark style="color:red;"><strong><code>content</code></strong></mark>: The content of the header, up to 100 characters. <mark style="color:red;"><strong><code>align</code></strong></mark>: Accepts 3 values</p><ul><li>left (or blank): left margin</li><li>center: margin</li></ul></td></tr><tr><td>id</td><td>string</td><td>OA ID</td></tr><tr><td>recipient</td><td>object (mrRecipient)</td><td><mark style="color:red;"><strong><code>user_id</code></strong></mark>: Zalo user ID</td></tr><tr><td>template_type</td><td>string</td><td>pWeBZrthMGeu-CTqeVUhCmM64</td></tr></tbody></table>

| Template                 | News type (VN) | Message Type (EN) | Applicable industry    |
| ------------------------ | -------------- | ----------------- | ---------------------- |
| transaction\_billing     | Bill           | Billing           | All                    |
| transaction\_order       | Order          | Order             | All                    |
| transaction\_reward      | Earn points    | Reward            | All                    |
| transaction\_contract    | Contract       | Contract          | All                    |
| transaction\_booking     | Appointment    | Booking           | All                    |
| transaction\_membership  | Member         | Membership        | All                    |
| transaction\_event       | Event          | Event             | All                    |
| transaction\_transaction | Transaction    | Transaction       | All                    |
| transaction\_account     | Account        | Account           | All                    |
| transaction\_internal    | Internal       | Internal          | All                    |
| transaction\_partnership | Partner        | Partnership       | All                    |
| transaction\_education   | Education      | Education         | Education and training |
| transaction\_rating      | Evaluate       | Rating            | All                    |

**Return data attribute structure**

| Parameters |  Data type | Describe        |
| ---------- | ---------- | --------------- |
| msg\_id    | string     | Notification ID |
