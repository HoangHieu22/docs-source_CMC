# Sử dụng

## Mô hình kết nối <a href="#voip-sdk" id="voip-sdk"></a>

<figure><img src="../../.gitbook/assets/Partner_cmctelecom-Page-2.png" alt=""><figcaption></figcaption></figure>

## Cấu hình <a href="#cau-hinh" id="cau-hinh"></a>

Sử dụng `api_key` được cung cấp và cấu hình như sau:

```
export API_KEY=<AuthToken>
export API_HOST=<base_url>
```

Hướng dẫn sử dụng các lệnh `export` và `curl` được cung cấp sẵn khi chạy bằng terminal trên hệ điều hành Linux hoặc Mac. Trong trường hợp bạn sử dụng môi trường khác, vui lòng thay thế bằng các thao tác tương đương.

## Cấu trúc API <a href="#cau-truc-api" id="cau-truc-api"></a>

**Request**

Một lời gọi API tiêu biểu như sau:

```json
curl --location '$BASE_URL.Misc/CurrentAccount \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $API_KEY" \
  -d '{}'
```

Tất cả request sử dụng giao thức HTTPS, method POST và truyền giá trị bằng body sử dụng định dạng dữ liệu `application/json`. Các header bắt buộc là `Content-Type` và `Authorization`.

**Response**

Response sử dụng định dạng dữ liệu `application/json` được set trong header `Content-Type`. Nếu request thành công, HTTP status code là `200`. Nếu request lỗi, HTTP status code có thể là `4xx` hoặc `5xx` với cấu trúc tương tự như sau:

```json
{
  "code": "invalid_argument",
  "msg": "..."
}
```

## Kết nối tài khoản shop <a href="#ket-noi-tai-khoan-shop" id="ket-noi-tai-khoan-shop"></a>

{% openapi src="../../.gitbook/assets/swagger_partner_v2.json" path="$BASE_URL.Shop/AuthorizeShop" method="post" %}
[swagger_partner_v2.json](../../.gitbook/assets/swagger_partner_v2.json)
{% endopenapi %}

**Request:**

```json
curl --location '$BASE_URL.Shop/AuthorizeShop' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $API_KEY' \
--data '{
  "shop_id": "<int64>",
  "redirect_url": "<string>"
}'
```

**Response**

```
{
    "auth_token": "string",
    "auth_url": "string",
    "code": "string",
    "expires_in": 0,
    "meta": {
        "property1": "string",
        "property2": "string"
    },
    "msg": "string",
    "type": "string"
}
```



**Cấu trúc body của request:**

| Tham số       | Kiểu dữ liệu | Mô tả                                      |
| ------------- | ------------ | ------------------------------------------ |
| shop\_id      | string       | ID của shop                                |
| redirect\_url | string       | Redirect sau khi shop đăng nhập thành công |

**Cấu trúc thuộc tính dữ liệu trả về:**

| Tham số     | Kiểu dữ liệu | Mô tả                              |
| ----------- | ------------ | ---------------------------------- |
| auth\_token | string       | Mã ủy quyền                        |
| auth\_url   | string       | Đường dẫn ủy quyền                 |
| code        | string       | Trạng thái thành công hay thất bại |
| expires\_in | int          | Thời gian hết hạn                  |
| meta        | object       | Thuộc tính nếu có                  |
| msg         | string       | Mô tả api                          |

Việc kết nối được thực hiện theo mô hình redirect. Đối tác cần chuẩn bị một địa chỉ url để nhận redirect sau khi shop đăng nhập thành công:

```
export REDIRECT_URL="https://example.com/redirect?token=87209412&shop_id=12414"
```

Đối tác nên đính kèm token hoặc thông tin shop của đối tác trong `redirect_url` để xác định được shop tương ứng khi nhận redirect.

Quá trình kết nối với shop:

1. Gửi request đến .Shop/AuthorizeShop.
2. Redirect đến địa chỉ url được cung cấp bởi `auth_url`, chờ shop xác thực tài khoản và nhận redirect từ CMC Telecom.
3. Gửi lại request với `shop_id` nhận được.
4. Lưu `shop_id` và `auth_token` để sử dụng trong các API khác.

### Kết nối lần đầu <a href="#ket-noi-lan-dau" id="ket-noi-lan-dau"></a>

Trường hợp shop của đối tác đã từng kết nối với CMC Telecom và đối tác đã có thông tin `shop_id` thì bỏ qua bước này. Trong trường hợp shop của đối tác chưa từng kết nối với CMC Telecom, đối tác có thể gửi request như sau:

```json
# Mặc định
curl $BASE_URL.Shop/AuthorizeShop \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer $API_KEY" \
    -d '{
        "shop_id": "<id của shop do CMC Telecom cung cấp>"
        "redirect_url": "'$REDIRECT_URL'"
    }'

# Hoặc cung cấp thông tin sẵn có (các mục là không bắt buộc)
curl $BASE_URL.Shop/AuthorizeShop \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer $API_KEY" \
    -d '{
        "email": "<địa chỉ email>",
        "phone": "<số điện thoại>",
        "name": "<tên>",
        "redirect_url": "'$REDIRECT_URL'"
    }'
```

### Kết nối lần thứ hai trở đi <a href="#ket-noi-lan-thu-hai-tro-di" id="ket-noi-lan-thu-hai-tro-di"></a>

Trong trường hợp shop của đối tác đã từng kết nối với CMC Telecom, đối tác cần có thông tin `shop_id`. Gửi request như sau:

```json
# Sử dụng shop_id (bắt buộc)
curl $BASE_URL.Shop/AuthorizeShop \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer $API_KEY" \
    -d '{
        "shop_id": "<id của shop do CMC Telecom cung cấp>",
        "redirect_url": "'$REDIRECT_URL'"
    }'
```

Đối tác vẫn cần cung cấp `redirect_url` vì có thể xảy ra tình huống shop cần đăng nhập lại. Lúc này `redirect_url` sẽ được sử dụng để CMC Telecom redirect về sau khi shop đăng nhập thành công.

### Xử lý kết quả <a href="#xu-ly-ket-qua" id="xu-ly-ket-qua"></a>

**200 OK `type=shop_request`**

```json
{
  "code": "ok",
  "msg": "",
  "type": "shop_request",
  "auth_token": "request:Ut8zhsaQp_kwKi2u2gEch_9R3yiQvpFUnB5mE_MRfks",
  "expires_in": 900,
  "auth_url": "https://partner-auth.cmctelecom.vn/login?token=request:Ut8zhsaQp_kwKi2u2gEch_9R3yiQvpFUnB5mE_MRfks"
}
```

Kết quả này nghĩa là shop sẽ được yêu cầu đăng nhập để xác nhận tài khoản. Kết quả trả về sẽ cung cấp một địa chỉ url bằng field `auth_url` để đối tác redirect shop đến và xác thực tài khoản.

Sau khi thực hiện xác thực tài khoản, CMC Telecom sẽ redirect về địa chỉ url đối tác cung cấp kèm với `shop_id`, theo cấu trúc: `$REDIRECT_URL?token=<token>&shop_id=<shop_id>`.

**200 OK `type=shop_key`**

```json
{
  "code": "ok",
  "msg": "",
  "type": "shop_key",
  "auth_token": "shop1052570182707778180:KgGTCsQHSzfKBt8la63c7E6NRqqnD5RVRMrb0aJwa8jZCEbGCmJ7Q01aVwyZeGeR",
  "expires_in": -1
}
```

Kết quả này nghĩa là đối tác đã có thể tạo tổng đài hoặc gửi zns với tư cách shop. Hãy lưu lại `auth_token` ứng với tài khoản của shop để sử dụng tiếp tục.

{% hint style="info" %}
**Lưu ý:** cần lưu ý rằng kể cả khi shop đã từng kết nối với CMC Telecom, nhưng shop vẫn có thể được yêu cầu đăng nhập lại. Tình huống này xảy ra khi shop đã gỡ liên kết với tài khoản của đối tác. Lúc này, response sẽ có `type=shop_request` và `auth_url` được trả về, đối tác cần redirect về địa chỉ này để shop đăng nhập lại.
{% endhint %}

### Kiểm tra `shop_key` <a href="#kiem-tra-shop-key" id="kiem-tra-shop-key"></a>

Để kiểm tra `shop_key` nhận được là đúng, đối tác có thể gửi request đến:

{% openapi src="../../.gitbook/assets/swagger_partner_v2.json" path="$BASE_URL.Shop/CurrentShop" method="post" %}
[swagger_partner_v2.json](../../.gitbook/assets/swagger_partner_v2.json)
{% endopenapi %}

**Request:**

```json
export API_KEY=<api_key>
curl $BASE_URL.Shop/CurrentShop \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer $SHOP_KEY" \
    -d '{}'
```

**Response:**

Copy

```
{
    "id": "string",
    "image_url": "string",
    "name": "string",
    "type": "unknown",
    "website": "string"
}
```

**Cấu trúc thuộc tính dữ liệu trả về:**

| Tham số | Kiểu dữ liệu | Mô tả                                                                                                                                 |
| ------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------- |
| id      | string       | ID của tài khoản                                                                                                                      |
| name    | string       | Tên tài khoản                                                                                                                         |
| type    | string       | <p>Loại tài khoản: <br><mark style="color:red;"><code>Partner</code></mark> <br><mark style="color:red;"><code>Shop</code></mark></p> |

## Các lỗi thường gặp <a href="#cac-loi-thuong-gap" id="cac-loi-thuong-gap"></a>

**400 Bad Request**

```json
{
  "code": "invalid_argument",
  "msg": "..."
}
```

Vui lòng kiểm tra lại các giá trị cung cấp.

**401 Unauthorized**

```json
{
  "code": "unauthenticated",
  "msg": "..."
}
```

Vui lòng kiểm tra lại request đã bao gồm header `Authorization: <api_key>` đúng.

**403 Forbidden**

```json
{
    "code": "permission_denied",
    "msg": "...",
    "meta": {
        "reason": "Chỉ có thể sử dụng shop_id nếu shop đã từng đăng nhập qua hệ thống của đối tác."
    }
}
```

Shop chưa bao giờ đăng nhập vào CMC Telecom thông qua hệ thống của đối tác. Hãy thử lại với request mà không bao gồm `shop_id`.

**Lưu ý**: trong trường hợp shop từng đăng nhập vào CMC Telecom thông qua hệ thống của đối tác, sau đó gỡ liên kết với đối tác, kết quả trả về vẫn là `200 OK` với yêu cầu shop đăng nhập và cấp quyền lại. Nên lỗi `permission_denied` chỉ xảy ra khi `shop_id` được cung cấp không chính xác.

**404 Not Found**

```json
{
    "code": "bad_route",
    "msg": "unexpected Content-Type: \"\""
}
```

Vui lòng kiểm tra lại path và header `Content-Type: application/json`.
