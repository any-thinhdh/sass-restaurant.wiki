# API example

### Endpoint Example

###  List Prefectures

```ruby
Request: /v1/prefectures
Method: GET
Header: 
 Content-Type: application/json
```

```ruby
Response:
{
  "data": {
    "prefectures": [
      "北海道",
      ...
    ]
  },
  "success": true,
  "message": null,
  "errors": null,
  "code": 200
}
```