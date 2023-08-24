# Endpoints

## User
### Create a new user
```
Method: POST
PATH: /api/user/
Success Status Code: 201
```
Body Example:
```json
{
 "name": "John Wiker",
 "email": "john_wiker@gmail.com",
 "password": "12345x67890",
 "cpf": "95348560022"
}
```
Body Response:
```json
{
 "id": 1,
 "name": "John Wiker",
 "email": "john_wiker@gmail.com",
 "password": "12345x67890",
 "cpf": "95348560022",
 "balance": 0.0,
 "active": true,
 "created_at": "2023-08-24 14:40:00",
 "updated_at": null
}
```
### Find a user
```
Method: GET
PATH: /api/user/{id}
Success Status Code: 200
```
Body Response:
```json
{
 "id": 1,
 "name": "John Wiker",
 "email": "john_wiker@gmail.com",
 "password": "12345x67890",
 "cpf": "95348560022",
 "balance": 0.0,
 "active": true,
 "created_at": "2023-08-24 14:40:00",
 "updated_at": null
}
```

### Update a user
```
Method: PUT
PATH: /api/user/{id}
Success Status Code: 200
```
Body Example:
```json
{
 "name": "John Wiker",
 "email": "john_wiker2@gmail.com",
 "password": "12345x67890",
 "cpf": "95348560022",
 "balance" 200.0
}
```
Body Response:
```json
{
 "id": 1,
 "name": "John Wiker",
 "email": "john_wiker2@gmail.com",
 "password": "12345x67890",
 "cpf": "95348560022",
 "balance": 200.0,
 "active": true,
 "created_at": "2023-08-24 14:40:00",
 "updated_at": "2023-08-24 15:05:00"
}
```

### Delete a user
```
Method: DELETE
PATH: /api/user/{id}
Success Status Code: 204
```
Body Response: **No Content**

-----------------------------------------------------------------------------
## Store
### Create a new store
```
Method: POST
PATH: /api/store/
Success Status Code: 201
```
Body Example:
```json
{
 "name": "Walmart Inc.",
 "email": "administration@walmart.com",
 "password": "W4MarT123",
 "cnpj": "07060492000150"
}
```
Body Response:
```json
{
 "id": 1,
 "name": "Walmart Inc.",
 "email": "administration@walmart.com",
 "password": "W4MarT123",
 "cnpj": "07060492000150",
 "balance": 0.0,
 "active": true,
 "created_at": "2023-08-24 15:02:00",
 "updated_at": "2023-08-24 15:02:00"
}
```
### Find a store
```
Method: GET
PATH: /api/store/{id}
Success Status Code: 200
```
Body Response:
```json
{
 "id": 1,
 "name": "Walmart Inc.",
 "email": "administration@walmart.com",
 "password": "W4MarT123",
 "cnpj": "07060492000150",
 "balance": 0.0,
 "active": true,
 "created_at": "2023-08-24 15:02:00",
 "updated_at": "2023-08-24 15:02:00"
}
```

### Update a store
```
Method: PUT
PATH: /api/store/{id}
Success Status Code: 200
```
Body Example:
```json
{
 "name": "Walmart Inc.",
 "email": "administration@walmart.com",
 "password": "W4MarT123",
 "cnpj": "07060492000150",
 "balance": 1000.0
}
```
Body Response:
```json
{
 "id": 1,
 "name": "Walmart Inc.",
 "email": "administration@walmart.com",
 "password": "W4MarT123",
 "cnpj": "07060492000150",
 "balance": 1000.0,
 "active": true,
 "created_at": "2023-08-24 15:02:00",
 "updated_at": "2023-08-24 15:17:00"
}
```

### Delete a store
```
Method: DELETE
PATH: /api/store/{id}
Success Status Code: 204
```
Body Response: **No Content**

--------------------------------------------------------------------------
## Transfer 
### Execute a transfer between users
```
Method: POST
PATH: /api/transfer/
Success Status Code: 201
```
Body Example:
```json
{
 "sender_id": 1,
 "recipient_id": 5,
 "value": 200.0,
}
```
Body Response:
```json
{
 "id": 1,
 "sender_id": 1,
 "recipient_id": 5,
 "value": 200.0,
 "sender_balance": 200.0,
 "recipient_balance": 0.0,
 "created_at": "2023-08-24 14:40:00",
 "updated_at": null
}
```
--------------------------------------------------------------------------
## Purchase
### Execute a purchase between a user and a store
```
Method: POST
PATH: /api/purchase/
Success Status Code: 201
```
Body Example:
```json
{
 "sender_id": 5,
 "recipient_id": 10,
 "value": 150.0,
}
```
Body Response:
```json
{
 "id": 1,
 "sender_id": 5,
 "recipient_id": 10,
 "value": 150.0,
 "sender_balance": 200.0,
 "recipient_balance": 1000.0,
 "created_at": "2023-08-24 14:40:00",
 "updated_at": null
}
```

