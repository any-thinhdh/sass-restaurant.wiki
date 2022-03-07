# API example

### Endpoint Example

###  List Customers

```ruby
Request: /v1/customers
Method: GET
Header: 
 X-Restaurant-Tenant-Id: thinhdo1
 access-token: HqSKk-Kuc0naEk1Qlbqn_Q
 client: VV0EC-_xmDwur54rDXpQGA
 uid: thinhdh.uit2@gmail.com
 Content-Type: application/json
Params: 
{
  "name": "quang",
  "phone": "123",
  "customerType": "individual",
  "customerNumber": "1",
  "page": 1,
  "limit: 2
}
```

```ruby
Response:
{
  "data": {
    "customers": [
      {
        "id": 14,
        "type": "customer",
        "attributes": {
          "id": 14,
          "name": "quang12",
          "phone": "123456789",
          "numberOfVisits": 0,
          "lastVisitedDate": "2020-01-01T00:00:00.000Z",
          "customerType": "individual",
          "createdAt": "2022-02-14T07:31:43.025Z",
          "updatedAt": "2022-02-14T07:31:43.025Z",
          "discardedAt": null,
          "nameKana": "カーングsan",
          "postcode": "000000",
          "prefecture": "prefecture",
          "municipality": "municipality",
          "address": "address",
          "buildingAddress": "building_address",
          "dateOfBirth": "2020-01-01",
          "gender": "male",
          "email": "quang@mail.c",
          "remarks": "remarks",
          "companyName": "company_name"
        }
      },
      {
        "id": 13,
        "type": "customer",
        "attributes": {
          "id": 13,
          "name": "quang12",
          "phone": "123456789",
          "numberOfVisits": 0,
          "lastVisitedDate": "2020-01-01T00:00:00.000Z",
          "customerType": "individual",
          "createdAt": "2022-02-14T07:31:28.269Z",
          "updatedAt": "2022-02-14T07:31:28.269Z",
          "discardedAt": null,
          "nameKana": "カーングsan",
          "postcode": "000000",
          "prefecture": "prefecture",
          "municipality": "municipality",
          "address": "address",
          "buildingAddress": "building_address",
          "dateOfBirth": "2020-01-01",
          "gender": "male",
          "email": "quang@mail.c",
          "remarks": "remarks",
          "companyName": "company_name"
        }
      }
    ],
    "paging": {
      "total": 14,
      "page": 1,
      "limit": 2
    }
  },
  "success": true,
  "message": null,
  "errors": null,
  "code": 200
}
```

###  Create Customer

```ruby
Request: /v1/customers
Method: POST
Header: 
 X-Restaurant-Tenant-Id: thinhdo1
 access-token: HqSKk-Kuc0naEk1Qlbqn_Q
 client: VV0EC-_xmDwur54rDXpQGA
 uid: thinhdh.uit2@gmail.com
 Content-Type: application/json
Body params: 
{
  "customer": {
    "name": "quang12", 
    "phone": "123456789", 
    "number_of_visits": 0, 
    "last_visited_date": "2020/1/1", 
    "customer_type": "individual",
    "name_kana": "マリア", 
    "postcode": "000000", 
    "prefecture": "prefecture", 
    "municipality": "municipality", 
    "address": "address", 
    "building_address": "building_address", 
    "date_of_birth": "2020/1/1", 
    "gender": "male", 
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
      "nameKana": "マリア",
      "postcode": "000000",
      "prefecture": "prefecture",
      "municipality": "municipality",
      "address": "address",
      "buildingAddress": "building_address",
      "dateOfBirth": "2020-01-01",
      "gender": "male",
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
Header: 
 X-Restaurant-Tenant-Id: thinhdo1
 access-token: HqSKk-Kuc0naEk1Qlbqn_Q
 client: VV0EC-_xmDwur54rDXpQGA
 uid: thinhdh.uit2@gmail.com
 Content-Type: application/json
Body params: 
{
  "customer": {
    "name": "quang12", 
    "phone": "123456789", 
    "number_of_visits": 0, 
    "last_visited_date": "2020/1/1", 
    "customer_type": "individual",
    "name_kana": "マリア", 
    "postcode": "000000", 
    "prefecture": "prefecture", 
    "municipality": "municipality", 
    "address": "address", 
    "building_address": "building_address", 
    "date_of_birth": "2020/1/1", 
    "gender": "male", 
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
      "nameKana": "マリア",
      "postcode": "000000",
      "prefecture": "prefecture",
      "municipality": "municipality",
      "address": "address",
      "buildingAddress": "building_address",
      "dateOfBirth": "2020-01-01",
      "gender": "male",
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
Header: 
 X-Restaurant-Tenant-Id: thinhdo1
 access-token: HqSKk-Kuc0naEk1Qlbqn_Q
 client: VV0EC-_xmDwur54rDXpQGA
 uid: thinhdh.uit2@gmail.com
 Content-Type: application/json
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
      "nameKana": "マリア",
      "postcode": "000000",
      "prefecture": "prefecture",
      "municipality": "municipality",
      "address": "address",
      "buildingAddress": "building_address",
      "dateOfBirth": "2020-01-01",
      "gender": "male",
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

###  Delete Customer

```ruby
Request: /v1/customers/:id
Method: DELETE
Header: 
 X-Restaurant-Tenant-Id: thinhdo1
 access-token: HqSKk-Kuc0naEk1Qlbqn_Q
 client: VV0EC-_xmDwur54rDXpQGA
 uid: thinhdh.uit2@gmail.com
 Content-Type: application/json
```

```ruby
Response:
{
  "data": {},
  "success": true,
  "message": "success",
  "errors": null,
  "code": 200
}
```
