# Arsitektur Application Sistem:

## **a.	Application Communication Diagram artifact** <br>
Tujuan dari Application Communication Diagram adalah untuk menggambarkan interkoneksi dan komunikasi antara aplikasi dan komponen aplikasi dari system. Berdasarkan konsep TOGAF maka application component merupakan jantung dari model ini. <br>
Komponen-komponen tersebut mempunyai layanan (services) yang memungkinkan terjadinya pertukaran antar komponen. Information service dapat berupa realisasi business service. Pertukaran message berisi data dari business entity. <br>
Application Communication Diagram (KAI Access) <br>
<img src="https://raw.githubusercontent.com/ilhamsakti27/FP-AIS/main/images/Arsitektur%20Application%20Sistem/application-communication-kai-access.png" width="500"> <br>
Application Communication Diagram (Jenius BTPN) <br>
<img src="https://raw.githubusercontent.com/ilhamsakti27/FP-AIS/main/images/Arsitektur%20Application%20Sistem/application-communication-jenius.png" width="500"><br>

## **b.	Application Migration Diagram artifact** <br>
Application Migration Diagram melakukan identifikasi migrasi aplikasi dari kondisi terkini ke target komponen. Diagram ini bermanfaat dalam melakukan estimasi biaya migrasi dengan lebih presisi karena mempertimbangkan aplikasi dan antarmuka yang dibutuhkan secara bertahap. <br>
Diagram migrasi aplikasi bertujuan untuk menelusuri versi SI sekarang dan yang akan datang secara bertahap. Ini bermanfaat dalam memperlihatkan komponen yang sama yang terdapat di beberapa versi dari aplikasi dan hubungan antar komponen yang ada. <br>
<img src="https://raw.githubusercontent.com/ilhamsakti27/FP-AIS/main/images/Arsitektur%20Application%20Sistem/application-migration.png" width="500">

## **c.	Application and User Location Diagram artifact** <br>
Application and User Location Diagram menunjukkan distribusi geografis aplikasi. Diagram ini dapat digunakan untuk menunjukkan dimana aplikasi digunakan, dan pengguna mana yang menggunakan. Diagram ini mengindikasi dimana aplikasi akan diimplementasikan, dites, dan di-deploy. <br>
Tujuan diagram ini adalah merepresentasikan business location dengan jelas, di mana aplikasi dan user saling berinterasksi, begitu juga dengan infrastruktur lokasi. Dalam visualisasi-nya, diagram ini biasanya menampilkan di mana server berlokasi dan di mana aplikasi dijalankan. <br>
<img src="https://raw.githubusercontent.com/ilhamsakti27/FP-AIS/main/images/Arsitektur%20Application%20Sistem/application-and-user-location.png" width="400">

## **d.	System Use Case Diagram artifact** <br>
System Use Case Diagram menampilkan hubungan antara konsumen dan penyedia layanan aplikasi. Layanan aplikasi dikonsumsi oleh aktor atau layanan aplikasi lainnya dan diagram kasus penggunaan aplikasi memberikan kekayaan tambahan dalam menggambarkan fungsionalitas aplikasi dengan mengilustrasikan bagaimana dan kapan fungsionalitas itu digunakan. <br>
Tujuan dari System Use Case Diagram adalah untuk membantu menggambarkan dan memvalidasi interaksi antara aktor dan peran mereka dengan aplikasi. Seiring perkembangan arsitektur, use case dapat berkembang dari informasi fungsional untuk memasukkan detail realisasi teknis. Kasus penggunaan sistem arsitektur juga dapat digunakan kembali dalam pekerjaan desain sistem yang lebih rinci. <br>
<img src="https://raw.githubusercontent.com/ilhamsakti27/FP-AIS/main/images/Arsitektur%20Application%20Sistem/system-use-case.png" width="400">

## **e.	Process System Realization Diagram artifact** <br>
Process System Realization Diagram bertujuan menggambarkan dengan jelas urutan kejadian ketika beberapa aplikasi terlibat dalam pelaksanaan proses bisnis. Hal ini dapat meningkatkan diagram komunikasi aplikasi dengan menambahkan batasan pengurutan dan titik penyerahan antara batch dan pemrosesan waktu nyata. <br>
Diagram ini biasa digunakan apabila sebuah perusahaan ingin mengidentifikasi urutan kompleks yang dapat disederhanakan, dan mengidentifikasi kemungkinan titik rasionalisasi dalam arsitektur untuk memberikan informasi yang lebih tepat waktu kepada pengguna bisnis. Ini juga dapat mengidentifikasi peningkatan efisiensi proses yang dapat mengurangi lalu lintas interaksi antar aplikasi. <br>
### Process System Realization Diagram (Pemesanan Tiket) <br>
<img src="https://raw.githubusercontent.com/ilhamsakti27/FP-AIS/main/images/Arsitektur%20Application%20Sistem/process-system-realization-pemesanan-tiket.png" width="400"> <br>
### Process System Realization Diagram (Pencarian Jadwal Perjalanan) <br>
<img src="https://raw.githubusercontent.com/ilhamsakti27/FP-AIS/main/images/Arsitektur%20Application%20Sistem/process-system-realization-pencarian-jadwal-perjalanan.png" width="400"> <br>
### Process System Realization Diagram (Invoicing) <br>
<img src="https://raw.githubusercontent.com/ilhamsakti27/FP-AIS/main/images/Arsitektur%20Application%20Sistem/process-system-realization-pemesanan-invoicing.png" width="400"> <br>
### Process System Realization Diagram (Pembayaran) <br>
<img src="" width="400"> <br>
### Process System Realization Diagram (Verifikasi) <br>
<img src="" width="400"> <br>
### Process System Realization Diagram (Reschedule) <br>
<img src="" width="400"> <br>
### Sequence Diagram (Pemesanan Tiket) <br>
<img src="" width="400"> <br>
### Sequence Diagram (Pembayaran) <br>
<img src="" width="400"> <br>
### Sequence Diagram (Reschedule) <br>
<img src="" width="400"> <br>

## **f.	Enterprise Manageability Diagram artifact** <br>
## **g.	Data Architecture Diagram artifact** <br>

<br>

# Arsitektur Teknologi Sistem:
## **a.	Environment and Location Diagram artifact** <br>
## **b.	Processing Diagram artifact** <br>
## **c.	Network Computing Hardware Diagram artifact** <br>
