# API example

### Endpoint Example

### Zipcode Detail

```ruby
Request: /v1/zipcodes/:id
Method: GET
Header: 
 Content-Type: application/json
```

```ruby
Response:
{
  "data": {
    "prefecture": "東京都",
    "prefectureKana": "トウキョウト",
    "prefectureCode": 13,
    "city": "世田谷区",
    "cityKana": "セタガヤク",
    "town": "上馬",
    "townKana": "カミウマ",
    "street": null,
    "officeName": null,
    "officeNameKana": null
  },
  "success": true,
  "message": null,
  "errors": null,
  "code": 200
}
```