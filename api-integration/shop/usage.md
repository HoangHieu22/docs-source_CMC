# Usage

## Configuration

The `api_key` is provided and configured as follows:

```json
export API_KEY=<api_key>
export API_HOST=<base_url>
```

> Instructions for using the `export` and `curl` commands are provided when running them via the terminal on Linux or Mac systems. If you are using a different environment, please replace these with equivalent commands.

## API Structure

**Request**

An API request is formatted as follows:

```bash
curl $BASE_URL.Misc/CurrentAccount \
-H "Content-Type: application/json" \
-H "Authorization: Bearer $API_KEY" \
-d '{}'
```

All requests use HTTPS protocol, the POST method, and pass the body with the data in the `application/json` format. The required headers are `Content-Type` and `Authorization`.

**Response**

The response uses the `application/json` data format set in the `Content-Type` header. If the request is successful, the HTTP status code will be `200`. If there is an error in the request, the HTTP status code could be `4xx` or `5xx` with the following structure:

```css
{
  "code": "invalid_argument",
  "msg": "..."
}
```

Common Errors

**400 Bad Request**

```json
{
  "code": "invalid_argument",
  "msg": "..."
}
```

Please check the provided values again.

**401 Unauthorized**

```json
{
  "code": "unauthenticated",
  "msg": "..."
}
```

Please check if the request includes the correct Authorization header: \<api\_key>.

**404 Not Found**

```json
{
    "code": "bad_route",
    "msg": "unexpected Content-Type: \"\""
}
```

Please check the path and the `Content-Type header: application/json`.
