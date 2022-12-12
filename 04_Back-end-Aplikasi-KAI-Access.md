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

Endpoint : `POST {{KAI}}/api/booking`
<br>
Body Request : "Title, name, TipeIdentitas, NoIdentitas, noTelp, email, Alamat,"
<br>
Authorization : -

Contoh payload:
```json 
{
    "no_id" : "penumpang_notandapengenal",
    "no_hp" : "1321321",
    "nama" : "penumpang_nama",    
    "title": "penumpang_title",
    "email": "penumpang_email"
}
```

Respon: 
```json
{
    "message" : "Ticket Order Successfull",
    "kode_booking":"22a3bc8a-ee6f-770f-3be5-a58f287de6c7"
}
```

# Invoicing Tiket KAI

Endpoint : `POST {{KAI}}/api/order`
<br>
Body Request : "KodePemesanan, KodePembayaran"
<br>
Authorization : -

Contoh payload : 
```json
{
    "kode_booking" : "X9XX9X9",
    "kode_bayar" : "1234567890123"
}
```

Respon :
```json
{
    "message" : "Pembayaran diterima !"
}
```

