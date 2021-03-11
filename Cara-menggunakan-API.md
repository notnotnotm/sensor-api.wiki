# Untuk pengambilan data
 
GET:` http://**alamat_api:PORT**/data/**nama_sensor**`

contoh: GET `http://localhost:3001/data/ultrasonik`

untuk query yang bisa digunakan antara lain: 
1. `limit`
    
    untuk membatasi data yang akan diberi sesuai dengan yang dicantumkan (besar tidak bisa 0 atau kurang dari 0)
   
    contoh:
         
    GET `http://localhost:3001/data/ultrasonik?limit=10`
***



2.  `time`
   
    untuk menyaring hasil berdasarkan waktu yang diberikan,

    format pencarian menggunakan String dan tidak dapat digunakan apabila ada kata yang terlewatkan atau tidak urut, untuk tiap spasi 
    berikan tanda '+'

    contoh:

    GET `http://localhost:3001/data/ultrasonik?time=Thu+Feb+05+2021+15:02` ✅
    
    GET `http://localhost:3001/data/ultrasonik?time=Feb+05+2021+15:02` ✅

    GET `http://localhost:3001/data/ultrasonik?time=15:02` ✅

    GET `http://localhost:3001/data/ultrasonik?time=Thu+2021+15:02` ❌

    GET `http://localhost:3001/data/ultrasonik?time=2021+15:02+Thu` ❌

***


3. 'single'

Dalam pembuatan database mongoDB harus dibuat menggunakan database dengan nama **data**. Untuk perujukan installasi bisa dilihat [disini](https://docs.mongodb.com/manual/installation/). 




# Untuk pengiriman data
POST:` http://**alamat_api:PORT**/data

contoh: GET `https://localhost:3001/data`


