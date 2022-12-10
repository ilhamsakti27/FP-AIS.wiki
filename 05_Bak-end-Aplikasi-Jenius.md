# Daftar isi : 
- [Registrasi](#Registrasi-Akun-Jenius)
- [Login](#Login-Akun-Jenius)
- [Top-Up](#Top-Up-Akun-Jenius)
- [Payment](#Payment-Akun-Jenius)

# Registrasi Akun Jenius

Endpoint : `POST {{Jenius}}/api/auth/signup`
<br>
Body Request : "no_hp, username, nik, pin, email, password, roles"
<br>
Authorization : -

Contoh payload : 
```json
{
    "no_hp": "08123456789",
    "username": "test",
    "nik": "317453267430001",
    "pin": "123456",
    "email": "test@gmail.com",
    "password": "test123",
    "roles": ["user"]
}
```
Response:
```json
{
    "message": "User registered successfully!"
}
```

# Login Akun Jenius

Endpoint : `POST {{Jenius}}/api/auth/signin` <br>
Body Request : "no_hp, password" <br>
Authorization : -

Contoh payload : 
```json
{
    "no_hp": "08123456789",
    "password": "test123"
}
```
Response:
```json
{
    "msg": "Logged in",
    "id": 1,
    "username": "bagusr",
    "email": "test@gmail.com",
    "saldo": 6000,
    "roles": [],
    "status": 200,
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MSwicGhvbmUiOiIwODEyMzIiLCJpYXQiOjE2NzA1OTI2NjcsImV4cCI6MTY3MDY3OTA2N30.0LjJC6k5JhAEORJok0fOgmfGvEXEy6EV0_HAu1v-jes"
}
```

# Top Up Akun Jenius

Endpoint : `POST {{Jenius}}api/auth/topup` <br>
Body Request : "no_hp, password, amount" <br>
Authorization : -

Contoh payload : 
```json
{
    "no_hp": "081232",
    "pin":"123456",
    "amount":2000
}
```
Response:
```json
{
    "status": 200,
    "msg": "Topup",
    "saldo": 6000,
    "topup": 8000
}
```

# Payment Akun Jenius

Endpoint : `POST {{Jenius}}api/auth/payment` <br>
Body Request : "no_hp, pin, amount" <br>
Authorization : -

Contoh payload : 
```json
{
    "no_hp": "081232",
    "pin":"123456",
    "amount":2000
}
```
Response:
```json
{
    "status": 200,
    "message": "Payment sukses !",
    "total": 0,
    "saldo": 0,
    "kode": "2b07b441-d29f-7c1e-457f-957ca3765de9"
}
```