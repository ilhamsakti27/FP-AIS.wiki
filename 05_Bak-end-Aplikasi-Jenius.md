# Daftar isi : 
- [Registrasi Akun](#Registrasi-Akun-Jenius)
- [Login Akun](#Login-Akun-Jenius)

# Registrasi Akun Jenius

Endpoint : `POST {{../api/auth/signup}}`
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

# Login Akun Jenius

Endpoint : `POST {{../api/auth/signin}}`
<br>
Body Request : "no_hp, password"
<br>
Authorization : -

Contoh payload : 
```json
{
    "no_hp": "08123456789",
    "password": "test123"
}
```