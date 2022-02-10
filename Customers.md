# API example

### Endpoint Example

###  Create Customer

```ruby
Request: /v1/accounts
Method: POST
Params: 
{
	"account": {
		"owner_email": "thinhdh.uit@gmail.com",
		"owner_name": "dohungthinh",
		"owner_password": "123456",
		"owner_password_confirmation": "123456",
		"company_name": "thinhdo"
	}
}


```

```ruby
Response:
{
	"data": {
		"id": 2,
		"subdomain": "thinhdo",
		"owner_id": 1,
		"company_name": "thinhdo",
		"created_at": "2022-01-18T15:30:56.365Z",
		"updated_at": "2022-01-18T15:30:56.956Z"
	},
	"success": true,
	"message": "Account created successfully",
	"errors": "",
	"code": 201
}
Header: X-Restaurant-Tenant-Id: "thinhdo"
```
