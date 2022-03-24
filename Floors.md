# API example

### Endpoint Example

###  List Floors

```ruby
Request: /v1/floors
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
    "floors": [
      {
        "id": 1,
        "type": "floor",
        "attributes": {
          "id": 1,
          "name": "Floor #11",
          "createdAt": "2022-03-21T04:56:39.301Z",
          "updatedAt": "2022-03-21T04:57:32.212Z"
        }
      }
    ]
  },
  "success": true,
  "message": null,
  "errors": null,
  "code": 200
}
```

###  Create Floor

```ruby
Request: /v1/floors
Method: POST
Header: 
 X-Restaurant-Tenant-Id: thinhdo1
 access-token: HqSKk-Kuc0naEk1Qlbqn_Q
 client: VV0EC-_xmDwur54rDXpQGA
 uid: thinhdh.uit2@gmail.com
 Content-Type: application/json
Body params: 
{
  "floor": {
    "name": "Floor #1",
    "table_attributes": [
      {
        "name": "Table #1",
        "customerCapacity": 100,
        "properties": "{\"foo\":\"bar\"}",
        "state": "available"
      }
    ]
  }
}

```

```ruby
Response:
{
  "data": {
    "id": 2,
    "type": "floor",
    "attributes": {
      "id": 2,
      "name": "Floor #1",
      "createdAt": "2022-03-21T06:22:42.892Z",
      "updatedAt": "2022-03-21T06:22:42.892Z"
    },
    "tables": [
      {
        "id": 3,
        "type": "table",
        "attributes": {
          "id": 3,
          "name": "Table #1",
          "customerCapacity": 100,
          "properties": "{\"foo\":\"bar\"}",
          "state": "available",
          "floorId": 2,
          "createdAt": "2022-03-21T06:22:42.906Z",
          "updatedAt": "2022-03-21T06:22:42.906Z"
        }
      }
    ]
  },
  "success": true,
  "message": null,
  "errors": null,
  "code": 200
}
```

###  Update Floor

```ruby
Request: /v1/floors/:id
Method: PUT
Header: 
 X-Restaurant-Tenant-Id: thinhdo1
 access-token: HqSKk-Kuc0naEk1Qlbqn_Q
 client: VV0EC-_xmDwur54rDXpQGA
 uid: thinhdh.uit2@gmail.com
 Content-Type: application/json
Body params: 
{
  "floor": {
    "id": 1,
    "name": "Floor #11",
    "table_attributes": [
      {
        "id": 1,
        "name": "Table #1",
        "customerCapacity": 100,
        "properties": "{\"foo\":\"bar\"}",
        "state": "available",
        "_destroy": false
      }
    ]
  }
}

```

```ruby
Response:
{
  "data": {
    "id": 1,
    "type": "floor",
    "attributes": {
      "id": 1,
      "name": "Floor #11",
      "createdAt": "2022-03-21T04:56:39.301Z",
      "updatedAt": "2022-03-21T04:57:32.212Z"
    },
    "tables": [
      {
        "id": 1,
        "type": "table",
        "attributes": {
          "id": 1,
          "name": "Table #1",
          "customerCapacity": null,
          "properties": "{\"foo\":\"bar\"}",
          "state": null,
          "floorId": 1,
          "createdAt": "2022-03-21T04:56:39.339Z",
          "updatedAt": "2022-03-21T04:56:39.339Z"
        }
      },
      {
        "id": 2,
        "type": "table",
        "attributes": {
          "id": 2,
          "name": "Table #1",
          "customerCapacity": 100,
          "properties": null,
          "state": null,
          "floorId": 1,
          "createdAt": "2022-03-21T04:57:32.252Z",
          "updatedAt": "2022-03-21T04:57:32.252Z"
        }
      }
    ]
  },
  "success": true,
  "message": null,
  "errors": null,
  "code": 200
}
```

###  Show Floor

```ruby
Request: /v1/floors/:id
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
    "id": 1,
    "type": "floor",
    "attributes": {
      "id": 1,
      "name": "Floor #11",
      "createdAt": "2022-03-21T04:56:39.301Z",
      "updatedAt": "2022-03-21T04:57:32.212Z"
    },
    "tables": [
      {
        "id": 1,
        "type": "table",
        "attributes": {
          "id": 1,
          "name": "Table #1",
          "customerCapacity": null,
          "properties": "{\"foo\":\"bar\"}",
          "state": null,
          "floorId": 1,
          "createdAt": "2022-03-21T04:56:39.339Z",
          "updatedAt": "2022-03-21T04:56:39.339Z"
        }
      },
      {
        "id": 2,
        "type": "table",
        "attributes": {
          "id": 2,
          "name": "Table #1",
          "customerCapacity": 100,
          "properties": "{\"foo\":\"bar\"}",
          "state": null,
          "floorId": 1,
          "createdAt": "2022-03-21T04:57:32.252Z",
          "updatedAt": "2022-03-21T04:57:32.252Z"
        }
      }
    ]
  },
  "success": true,
  "message": null,
  "errors": null,
  "code": 200
}
```

###  Delete Floor

```ruby
Request: /v1/floors/:id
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
