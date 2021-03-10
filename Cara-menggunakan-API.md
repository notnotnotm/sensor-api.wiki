# Untuk pengambilan data, gunakan request  
 
GET:` http://**alamat_api:PORT**/data/**nama_sensor**`

contoh: GET `http://localhost:3001/data/ultrasonik`

untuk query yang bisa digunakan antara lain: 
1. 'limit`
    untuk membatasi data yang akan diberi
    contoh:
         GET `http://localhost:3001/data/ultrasonik?limit=10`
        _akan membatasi jumlah data yang diberi menjadi 10_
2. 'time'
   
3. 'single'

Dalam pembuatan database mongoDB harus dibuat menggunakan database dengan nama **data**. Untuk perujukan installasi bisa dilihat [disini](https://docs.mongodb.com/manual/installation/). 




# Untuk pengiriman data, gunakan request
POST:` http://**alamat_api:PORT**/data

contoh: GET `https://localhost:3001/data`


