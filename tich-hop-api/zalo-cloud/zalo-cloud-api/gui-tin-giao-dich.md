# Gửi tin giao dịch

{% hint style="info" %}
**Lưu ý:**

* Đối với các API sử dụng cho Shop thì `API key:`[`<api_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan#api-key)`.`Thông tin base\_url của [Shop](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/shop/tai-khoan)
* Đối với các API sử dụng cho Partner thì `API key:`[`<shop_key>`](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/su-dung#ket-noi-lan-thu-hai-tro-di)`.`Thông tin base\_url của [Partner](https://zns-zcc-cmctelecom.gitbook.io/api-cmc-telecom/tich-hop-api/partner/tai-khoan)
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

**Cấu trúc body của request**

<table><thead><tr><th width="178.33333333333331">Tham số</th><th width="220">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>language</td><td>string</td><td><p>Ngôn ngữ sử dụng của tin<br>Giá trị nhận vào:</p><ul><li><code>language</code> = <strong>VI</strong></li></ul><p>hoặc</p><ul><li><code>language</code> = <strong>EN</strong></li></ul><p>Khi chọn ngôn ngữ các nội dung mặc định của mẫu tin sẽ chuyển sang ngôn ngữ tương ứng</p></td></tr><tr><td>buttons</td><td>array</td><td>Các nút nhấn CTA (tùy chọn có hoặc không, tối đa 4 button) </td></tr><tr><td>image_icon</td><td>string</td><td><p>Có thể tryền:</p><ul><li>image url của hình ảnh</li><li>attachment_id sau khi sử dụng API upload hình ảnh</li><li>để trống hoặc “default”: để sử dụng imaeg icon mặc định của Zalo</li></ul><p>Lưu ý: Kích thước hình ảnh tối ưu: 100px * 100px</p></td></tr><tr><td>payload</td><td>object (mrButtonPayload)</td><td><mark style="color:red;"><strong><code>content</code></strong></mark><br><mark style="color:red;"><strong><code>phone_code</code></strong></mark><br><mark style="color:red;"><strong><code>url</code></strong></mark></td></tr><tr><td>title</td><td>string</td><td><p>Tiêu đề của button</p><p>Lưu ý: Tiêu đề không được vượt quá 35 ký tự</p></td></tr><tr><td>type</td><td>string (thTemplateTxnButtonType)</td><td><p>Loại action sẽ thực hiện khi người quan tâm bấm vào<br><mark style="color:red;"><strong><code>oa.open.url</code></strong></mark><strong>:</strong> Data là một Url sẽ được mở trong ứng dụng Zalo khi người quan tâm bấm vào button. Ví dụ:</p><pre class="language-json"><code class="lang-json">{
    "image_icon": "string",
    "payload": {
        "url": "string"
    },
    "title": "string",
    "type": "unknown"
}
</code></pre><ul><li><strong>Chú ý:</strong> Giới hạn cho thuộc tính "title" là 100 kí tự.</li></ul><p><mark style="color:red;"><strong><code>oa.query.show</code></strong></mark>: Data là một chuỗi ký tự ví dụ “#callback_data”. Khi người quan tâm bấm vào button, hệ thống sẽ gửi một tin nhắn có nội dung chứa trong data từ người quan tâm đến Official Account. Tin nhắn này sẽ hiện trên cửa sổ chat trên máy của người quan tâm. </p><ul><li><p><strong>Chú ý:</strong>  </p><ul><li>Giới hạn cho thuộc tính "title" là 100 kí tự.</li><li>Giới hạn cho thuộc tính "payload" là 1000 kí tự.</li></ul></li></ul><p><mark style="color:red;"><strong><code>oa.query.hide</code></strong></mark>: Data là một chuỗi ký tự ví dụ “#callback_data”. Khi người quan tâm bấm vào button, hệ thống sẽ gửi một tin nhắn có nội dung chứa trong data từ người quan tâm đến Official Account. Tin nhắn này sẽ bị ẩn trên cửa sổ chat trên máy của người quan tâm.</p><ul><li><p><strong>Chú ý:</strong>  </p><ul><li>Giới hạn cho thuộc tính "title" là 100 kí tự.</li><li>Giới hạn cho thuộc tính "payload" là 1000 kí tự.</li></ul></li></ul><p><mark style="color:red;"><strong><code>oa.open.sms</code></strong></mark>: Data đối tượng json chứa 2 thuộc tính “content” và “phoneCode”. Ví dụ:</p><pre class="language-json"><code class="lang-json">{
    "payload": {
        "content": "sting",
        "phone_code": "string"
    },
    "title": "OPEN SMS",
    "type": "oa.open.sms"
}
</code></pre><p>Khi người quan tâm click vào button, cửa sổ sms trên điện thoại của người quan tâm sẽ được mở với 2 thông tin sẵn có là phone code và nội dung tin nhắn trong data.</p><ul><li><p><strong>Chú ý:</strong></p><ul><li>Giới hạn cho thuộc tính "title" là 100 kí tự.</li><li>Thuộc tính "content" có giới hạn là 160 kí tự.</li></ul></li></ul><p><mark style="color:red;"><strong><code>oa.open.phone</code></strong></mark>: Data số điện thoại sẽ nhập vào khi bật ứng dụng gọi điện, ví dụ:</p><pre class="language-json"><code class="lang-json">{
    "payload": {
        "phone_code": "string"
    },
    "title": "OPEN PHONE",
    "type": "oa.open.phone"
}
</code></pre><p>Khi người quan tâm click vào button, cửa sổ call trên điện thoại của người quan tâm sẽ được mở với thông tin sẵn có là phone number trong data.</p><ul><li><strong>Chú ý:</strong>  Giới hạn cho thuộc tính "title" là 100 kí tự.</li></ul></td></tr><tr><td>content_banner</td><td>object (mrContentBanner)</td><td><p><mark style="color:red;"><strong><code>attachment_id</code></strong></mark>: ID của ảnh bạn muốn sử dụng (nhận được thông qua API upload file)<br><mark style="color:red;"><strong><code>image_url</code></strong></mark>: Đường dẫn đến ảnh<br>Các định dạng ảnh hỗ trợ: jpg và png </p><p>Dung lượng tối đa: 1MB Tỉ lệ kích thước ảnh (height :width): từ 1:5 đến 1:1 (ảnh vuông)</p><p><em>Lưu ý: chỉ sử dụng 1 trong 2 biến image_url hoặc attachment_id</em></p></td></tr><tr><td>content_header</td><td>object (mrContentHeader)</td><td><p><mark style="color:red;"><strong><code>content</code></strong></mark>: Nội dung của header, tối đa 100 ký tự.<br><mark style="color:red;"><strong><code>align</code></strong></mark>: Chấp nhận 3 giá trị</p><ul><li>left (hoặc để trống): canh lề bên trái</li><li>center: canh lề giữa</li><li>right: canh lề bên phải</li></ul></td></tr><tr><td>content_table</td><td>Array</td><td><p></p><p><strong>Cấu trúc 1 phần tử trong table là:</strong></p><pre><code>{
  "key": "giá trị của key", // maxlength = 35
  "value": "giá trị của value" // maxlength = 100
}
</code></pre><ul><li><p>Trong đó bắt buộc phải có 1 trong 2 phần tử dưới đây:</p><ul><li><p>VN:</p><pre><code>{
  "key": "Mã...", // bắt đầu là "Mã", dùng định danh người nhận
  "value": "Giá trị tự do"
}
</code></pre><p>EN:</p><pre><code>{
  "key": "...Code...", // bắt buộc có chứa "Code" trong key
  "value": "Giá trị tự do"
}
</code></pre></li></ul><p>hoặc</p><ul><li><p>VN:</p><pre><code>{
  "key": "Tên khách hàng", // key có giá trị cố định "Tên khách hàng"
  "value": "Giá trị tự do"
}
</code></pre><p>EN:</p><pre><code>{
  "key": "Customer Name", // key có giá trị cố định "Customer Name"
  "value": "Giá trị tự do"
}
</code></pre></li></ul></li><li><p>Key "Trạng thái" / "Status" là key duy nhất hiện tại được phép sử dụng tham số "Style":</p><ul><li><p>VN:</p><pre><code>{
   "key": "Trạng thái" // key có giá trị cố định "Trạng thái"
   "value": "Giá trị tự do"
   "style": "yellow" // Giá trị hợp lệ: green, blue, yellow, red, grey
}
</code></pre><p>EN:</p><pre><code>{
   "key": "Status" // key có giá trị cố định "Status"
   "value": "Giá trị tự do"
   "style": "yellow" // Giá trị hợp lệ: green, blue, yellow, red, grey
}
</code></pre></li><li>Các giá trị của "style": <strong>green, blue, yellow, red, grey</strong></li></ul></li><li>Ngoài các phần tử hệ thống quy định như trên, nhà phát triển có thể khai báo thêm tối đa 5 phần tử tùy ý.</li></ul></td></tr><tr><td>content_text</td><td>object (mrContentText)</td><td><p><mark style="color:red;"><strong><code>content</code></strong></mark>: Nội dung của header, tối đa 100 ký tự.<br><mark style="color:red;"><strong><code>align</code></strong></mark>: Chấp nhận 3 giá trị</p><ul><li>left (hoặc để trống): canh lề bên trái</li><li>center: canh lề gi</li></ul></td></tr><tr><td>oa_id</td><td>string</td><td>ID của OA</td></tr><tr><td>recipient</td><td>object (mrRecipient)</td><td><mark style="color:red;"><strong><code>user_id</code></strong></mark>:  ID của người dùng Zalo</td></tr><tr><td>template_type</td><td>string</td><td></td></tr></tbody></table>

| Mã template              | Loại tin (VN) | Message Type (EN) | Ngành áp dụng       |
| ------------------------ | ------------- | ----------------- | ------------------- |
| transaction\_billing     | Hóa đơn       | Billing           | Tất cả              |
| transaction\_order       | Đơn hàng      | Order             | Tất cả              |
| transaction\_reward      | Tích điểm     | Reward            | Tất cả              |
| transaction\_contract    | Hợp đồng      | Contract          | Tất cả              |
| transaction\_booking     | Lịch hẹn      | Booking           | Tất cả              |
| transaction\_membership  | Thành viên    | Membership        | Tất cả              |
| transaction\_event       | Sự kiện       | Event             | Tất cả              |
| transaction\_transaction | Giao dịch     | Transaction       | Tất cả              |
| transaction\_account     | Tài khoản     | Account           | Tất cả              |
| transaction\_internal    | Nội bộ        | Internal          | Tất cả              |
| transaction\_partnership | Đối tác       | Partnership       | Tất cả              |
| transaction\_education   | Học vụ        | Education         | Giáo dục và đào tạo |
| transaction\_rating      | Đánh giá      | Rating            | Tất cả              |

**Cấu trúc thuộc tính dữ liệu trả về**

<table><thead><tr><th width="234.33333333333331">Tham số</th><th width="201">Kiểu dữ liệu</th><th>Mô tả</th></tr></thead><tbody><tr><td>msg_id</td><td>string</td><td>ID của thông báo</td></tr></tbody></table>
