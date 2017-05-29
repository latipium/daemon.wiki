# Proxy Request
Sends a request to a website without any origin checking.  This API only
supports `GET` and `POST` requests.

### Request
```html
GET http://localhost:43475/network/https:!2F!2Flatipium.com!2F
```

### Response
```json
"<!DOCTYPE html><html>(...)</html>"
```
NOTE: there are quotes around the whole response content and the data is escaped
so it can still be parsed as JSON.
