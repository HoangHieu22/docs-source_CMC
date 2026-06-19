# Usage

## Connection model

<figure><img src="../../.gitbook/assets/image (40).png" alt=""><figcaption></figcaption></figure>

### Configuration <a href="#cau-hinh" id="cau-hinh"></a>

The `api_key`following is provided and configured:

```
export API_KEY=<AuthToken>
export API_HOST=<base_url>
```

Instructions for using the commands `export`and `curl`are provided when running in terminal on Linux or Mac operating systems. In case you use another environment, please replace them with equivalent operations.

### API Structure <a href="#cau-truc-api" id="cau-truc-api"></a>

**Request**

A typical API call looks like this:

```
curl --location '$BASE_URL.Misc/CurrentAccount \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $API_KEY" \
  -d '{}'
```

All requests use HTTPS protocol, POST method and pass values ​​in body using data format `application/json`. Required headers are `Content-Type`and `Authorization`.

**Response**

The response uses the data format `application/json`set in the header `Content-Type`. If the request is successful, the HTTP status code is `200`. If the request fails, the HTTP status code can be . `4xx`or . `5xx`with a structure similar to the following:

```
{
  "code": "invalid_argument",
  "msg": "..."
}
```

### Connect shop account <a href="#ket-noi-tai-khoan-shop" id="ket-noi-tai-khoan-shop"></a>

{% openapi src="../../.gitbook/assets/swagger.json" path="/v1/partner.Shop/AuthorizeShop" method="post" %}
[swagger.json](../../.gitbook/assets/swagger.json)
{% endopenapi %}

**Request:**

```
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

**Request body structure:**

<table><thead><tr><th width="158">Parameters</th><th width="140">Data type</th><th> Describe</th></tr></thead><tbody><tr><td>shop_id</td><td>string</td><td>Shop ID</td></tr><tr><td>redirect_url</td><td>string</td><td>Redirect after shop successfully logged in</td></tr></tbody></table>

**Return data attribute structure:**

<table><thead><tr><th width="198">Parameters</th><th width="190">Data type</th><th>Describe</th></tr></thead><tbody><tr><td>auth_token</td><td>string</td><td>Authorization code</td></tr><tr><td>auth_url</td><td>string</td><td>Authorization Path</td></tr><tr><td>code</td><td>string</td><td>State of success or failure</td></tr><tr><td>expires_in</td><td>int</td><td>Expiration time</td></tr><tr><td>meta</td><td>object</td><td>Properties if any</td></tr><tr><td>msg</td><td>string</td><td>API Description</td></tr></tbody></table>

The connection is done according to the redirect model. The partner needs to prepare a url address to receive the redirect after the shop successfully logs in:

```
export REDIRECT_URL="https://example.com/redirect?token=87209412&shop_id=12414"
```

Partners should attach the partner's token or shop information `redirect_url`to identify the corresponding shop when receiving the redirect.

Process of connecting to the shop:

1. Send request to .Shop/AuthorizeShop.
2. Redirect to the url provided by `auth_url`, wait for the shop to verify the account and receive redirect from CMC Telecom.
3. Resend request with `shop_id`receipt.
4. Save `shop_id`and `auth_token`use in other APIs.

#### First connection <a href="#ket-noi-lan-dau" id="ket-noi-lan-dau"></a>

If the partner's shop has been connected to CMC Telecom and the partner already has information `shop_id`, skip this step. In case the partner's shop has never been connected to CMC Telecom, the partner can send a request as follows:

```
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

#### Second and subsequent connections <a href="#ket-noi-lan-thu-hai-tro-di" id="ket-noi-lan-thu-hai-tro-di"></a>

In case the partner's shop has ever connected to CMC Telecom, the partner needs information `shop_id`. Send a request as follows:

```
# Sử dụng shop_id (bắt buộc)
curl $BASE_URL.Shop/AuthorizeShop \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer $API_KEY" \
    -d '{
        "shop_id": "<id của shop do CMC Telecom cung cấp>",
        "redirect_url": "'$REDIRECT_URL'"
    }'
```

Partners still need to provide `redirect_url`because there may be situations where the shop needs to log in again. This `redirect_url`will be used for CMC Telecom to redirect after the shop successfully logs in.

#### Processing results <a href="#xu-ly-ket-qua" id="xu-ly-ket-qua"></a>

**200 OK `type=shop_request`**

```
{
  "code": "ok",
  "msg": "",
  "type": "shop_request",
  "auth_token": "request:Ut8zhsaQp_kwKi2u2gEch_9R3yiQvpFUnB5mE_MRfks",
  "expires_in": 900,
  "auth_url": "https://partner-auth.cmctelecom.vn/login?token=request:Ut8zhsaQp_kwKi2u2gEch_9R3yiQvpFUnB5mE_MRfks"
}
```

This result means that the shop will be asked to log in to verify the account. The returned result will provide a url address with the field `auth_url`for the partner to redirect the shop to and verify the account.

After performing account authentication, CMC Telecom will redirect to the partner's provided url address with `shop_id`the following structure: `$REDIRECT_URL?token=<token>&shop_id=<shop_id>`.

**200 OK`type=shop_key`**

```
{
  "code": "ok",
  "msg": "",
  "type": "shop_key",
  "auth_token": "shop1052570182707778180:KgGTCsQHSzfKBt8la63c7E6NRqqnD5RVRMrb0aJwa8jZCEbGCmJ7Q01aVwyZeGeR",
  "expires_in": -1
}
```

This result means that the partner can create a switchboard or send zns as a shop. Please save it `auth_token`with your shop account to continue using it.

**Note:** It should be noted that even if the shop has been connected to CMC Telecom, the shop may still be asked to log in again. This situation occurs when the shop has unlinked the partner's account. At this time, the response will be available `type=shop_request`and `auth_url`returned, the partner needs to redirect to this address for the shop to log in again.

#### Check`shop_key` <a href="#kiem-tra-shop-key" id="kiem-tra-shop-key"></a>

To check that `shop_key`the received information is correct, the partner can send a request to:

{% openapi src="../../.gitbook/assets/swagger.json" path="/v1/partner.Shop/CurrentShop" method="post" %}
[swagger.json](../../.gitbook/assets/swagger.json)
{% endopenapi %}

**Request:**

```
export API_KEY=<api_key>
curl $BASE_URL.Shop/CurrentShop \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer $SHOP_KEY" \
    -d '{}'
```

**Response:**

```
{
    "id": "string",
    "image_url": "string",
    "name": "string",
    "type": "unknown",
    "website": "string"
}
```

**Return data attribute structure:**

<table><thead><tr><th width="159">Parameters</th><th>Data type</th><th>Describe</th></tr></thead><tbody><tr><td>id</td><td>string</td><td>Account ID</td></tr><tr><td>name</td><td>string</td><td>Account Name</td></tr><tr><td>type</td><td>string</td><td>Account Type: <code>Partner</code> <code>Shop</code></td></tr></tbody></table>

### Common errors <a href="#cac-loi-thuong-gap" id="cac-loi-thuong-gap"></a>

**400 Bad Request**

```
{
  "code": "invalid_argument",
  "msg": "..."
}
```

Please double check the provided values.

**401 Unauthorized**

```
{
  "code": "unauthenticated",
  "msg": "..."
}
```

Please double check that the request includes the `Authorization: <api_key>`correct headers.

**403 Forbidden**

```
{
    "code": "permission_denied",
    "msg": "...",
    "meta": {
        "reason": "Chỉ có thể sử dụng shop_id nếu shop đã từng đăng nhập qua hệ thống của đối tác."
    }
}
```

The shop has never logged into CMC Telecom through the partner system. Please try again with a request that does not include `shop_id`.

**Note** : In case the shop has logged into CMC Telecom through the partner's system, then removed the link with the partner, the result is still `200 OK`with the request for the shop to log in and grant permission again. So the error `permission_denied`only occurs when `shop_id`the information provided is incorrect.

**404 Not Found**

```
{
    "code": "bad_route",
    "msg": "unexpected Content-Type: \"\""
}
```

Please check the path and header again `Content-Type: application/json`.
