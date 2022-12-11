# Daftar isi : 
- [Registrasi Akun](#registrasi-akun)
- [Login Akun](#login-akun)
- [Pemesanan Tiket](#pemesanantiket)
- [Pembayaran Tiket](#pembayaran-tiket-kai)

# Registrasi akun 

Endpoint : `POST {{KAI}}api/register` <br>
Body Request : member_email, member_nama, member_nohp, member_notandapengenal, member_pass1, member_pass2, member_tandapengenal, member_tanggallahir<br>
Authorization : -

Contoh payload: 
```json
{
    "member_email": "test@gmail.com",
    "member_nama": "testing",
    "member_nohp": "123",
    "member_notandapengenal": "321",
    "member_pass1": "123456",
    "member_pass2": "123456",
    "member_tandapengenal": "ktp",
    "member_tanggallahir": "09-Desember-2022"
}
```

Respon :
```json
{
    "message": "Register successfully !!",
    "username": "rosfandy",
    "status": 200
}
```

# Login akun

Endpoint : `POST {{KAI}}api/login` <br>
Body Request : email, password <br>
Authorization : -

Contoh payload :
```json
{
    "email":"abcd@gmail.com",
    "password":"123abc"
}
```
Respon : 
```json 
{
    "message" : "Login Successfull",
    "status" : "200"
}
```



# PemesananTiket

Endpoint : `POST {{KAI}}`
<br>
Body Request : "Title, name, TipeIdentitas, NoIdentitas, noTelp, email, Alamat,"
<br>
Authorization : -

Contoh payload:
```json 
{
    "Title" : "Tuan"
    "name" : "fairuzazkamaulana"
    "TipeIdentitas" : "KTP"
    "NoIdentitas" : "314123456789012"
    "noTelp" : "085869696969"
    "email" : "fairuzazkamaulana@gmail.com"
    "Alamat" : "Jakarta"
}
```

Respon: 
```json
{
    "message" : "Ticket Order Successfull"
}
```

# Pembayaran Tiket KAI

Endpoint : `POST {{KAI}}`
<br>
Body Request : "KodePemesanan, KodePembayaran"
<br>
Authorization : -

Contoh payload : 
```json
{
    "KodePemesanan" : "X9XX9X9",
    "KodePembayaran" : "1234567890123"
}
```

Respon :
```json
{
    "message" : "Kode Pembayaran Telah Dikirimkan"
}
```

