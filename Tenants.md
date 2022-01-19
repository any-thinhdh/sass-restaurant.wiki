# API example

### Endpoint Example

###  Create Tenant/Account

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
Header: X-Medical-Tenant-Id: "thinhdo"
```

###  Login

```ruby
Request: /v1/users/auth/sign_in
Method: POST
Params: 
{
	"email": "thinhdh.uit@gmail.com",
	"password": "123456"
}
Header: X-Restaurant-Tenant-Id: thinhdo
```
```ruby
Response:
{
	"data": {
		"email": "thinhdh.uit@gmail.com",
		"uid": "thinhdh.uit@gmail.com",
		"id": 1,
		"provider": "email",
		"allow_password_change": false,
		"name": "dohungthinh",
		"nickname": null,
		"image": null
	},
	"success": true,
	"message": "Logged in successfully",
	"errors": "",
	"code": 201
}
Header: 
 X-Medical-Tenant-Id: "thinhdo"
 uid: "thinhdh.uit@gmail.com"
 client: "5r_0koNJll6o8WdnQsiVfg"
 access-token: "uoZu4mqV_HG4sSKjELZ8sw"
```

###  Logout

```ruby
Request: /v1/users/auth/sign_out
Method: POST
Header: 

Content-Type: application/json
X-Restaurant-Tenant-Id: thinhdo
Content-Type: application/json; charset=utf-8
access-token: uoZu4mqV_HG4sSKjELZ8sw
client: 5r_0koNJll6o8WdnQsiVfg
uid: thinhdh.uit@gmail.com

```
```ruby
Response:
{
	"data": {},
	"success": true,
	"message": "Logged out successfully",
	"errors": "",
	"code": 200
}
```
