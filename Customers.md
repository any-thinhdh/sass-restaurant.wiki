# API example

### Endpoint Example

###  Create Customer

```ruby
Request: /v1/customers
Method: POST
Params: 
{
  "customer": {
    "name": "quang12", 
    "phone": "123456789", 
    "number_of_visits": 0, 
    "last_visited_date": "2020/1/1", 
    "customer_type": "individual",
    "name_kana": "name_kana", 
    "postcode": "000000", 
    "prefecture": "prefecture", 
    "municipality": "municipality", 
    "address": "address", 
    "building_address": "building_address", 
    "date_of_birth": "2020/1/1", 
    "is_male": true, 
    "email": "email@vn.com", 
    "remarks": "remarks", 
    "company_name": "company_name"
  }
}

```

```ruby
Response:
{
  "data": {
    "id": 5,
    "type": "customer",
    "attributes": {
      "id": 5,
      "name": "quang12",
      "phone": "123456789",
      "numberOfVisits": 0,
      "lastVisitedDate": "2020-01-01T00:00:00.000Z",
      "customerType": "individual",
      "createdAt": "2022-02-10T04:08:44.708Z",
      "updatedAt": "2022-02-10T04:08:44.708Z",
      "discardedAt": null,
      "nameKana": "name_kana",
      "postcode": "000000",
      "prefecture": "prefecture",
      "municipality": "municipality",
      "address": "address",
      "buildingAddress": "building_address",
      "dateOfBirth": "2020-01-01",
      "isMale": true,
      "email": "email@vn.com",
      "remarks": "remarks",
      "companyName": "company_name"
    }
  },
  "success": true,
  "message": null,
  "errors": null,
  "code": 200
}
```

###  Update Customer

```ruby
Request: /v1/customers/:id
Method: PUT
Params: 
{
  "customer": {
    "name": "quang12", 
    "phone": "123456789", 
    "number_of_visits": 0, 
    "last_visited_date": "2020/1/1", 
    "customer_type": "individual",
    "name_kana": "name_kana", 
    "postcode": "000000", 
    "prefecture": "prefecture", 
    "municipality": "municipality", 
    "address": "address", 
    "building_address": "building_address", 
    "date_of_birth": "2020/1/1", 
    "is_male": true, 
    "email": "email@vn.com", 
    "remarks": "remarks", 
    "company_name": "company_name"
  }
}

```

```ruby
Response:
{
  "data": {
    "id": 5,
    "type": "customer",
    "attributes": {
      "id": 5,
      "name": "quang12",
      "phone": "123456789",
      "numberOfVisits": 0,
      "lastVisitedDate": "2020-01-01T00:00:00.000Z",
      "customerType": "individual",
      "createdAt": "2022-02-10T04:08:44.708Z",
      "updatedAt": "2022-02-10T04:08:44.708Z",
      "discardedAt": null,
      "nameKana": "name_kana",
      "postcode": "000000",
      "prefecture": "prefecture",
      "municipality": "municipality",
      "address": "address",
      "buildingAddress": "building_address",
      "dateOfBirth": "2020-01-01",
      "isMale": true,
      "email": "email@vn.com",
      "remarks": "remarks",
      "companyName": "company_name"
    }
  },
  "success": true,
  "message": null,
  "errors": null,
  "code": 200
}
```

###  Show Customer

```ruby
Request: /v1/customers/:id
Method: GET
Params: 
{

}

```

```ruby
Response:
{
  "data": {
    "id": 5,
    "type": "customer",
    "attributes": {
      "id": 5,
      "name": "quang12",
      "phone": "123456789",
      "numberOfVisits": 0,
      "lastVisitedDate": "2020-01-01T00:00:00.000Z",
      "customerType": "individual",
      "createdAt": "2022-02-10T04:08:44.708Z",
      "updatedAt": "2022-02-10T04:08:44.708Z",
      "discardedAt": null,
      "nameKana": "name_kana",
      "postcode": "000000",
      "prefecture": "prefecture",
      "municipality": "municipality",
      "address": "address",
      "buildingAddress": "building_address",
      "dateOfBirth": "2020-01-01",
      "isMale": true,
      "email": "email@vn.com",
      "remarks": "remarks",
      "companyName": "company_name"
    }
  },
  "success": true,
  "message": null,
  "errors": null,
  "code": 200
}
```
