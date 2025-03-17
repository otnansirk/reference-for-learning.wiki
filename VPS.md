## Jika mengalami error SSL bisa coba cara dibawah.

1. Cek Konfigurasi SSL di Nginx
Pastikan hanya ada satu konfigurasi yang menangani formuslim.kirimna.com di /etc/nginx/conf.d/.
Gunakan perintah ini untuk mencari duplikasi:

`sh grep -r "server_name formuslim.kirimna.com" /etc/nginx/conf.d/`

Jika ada lebih dari satu file yang mendefinisikan server_name yang sama di port 443, hapus atau sesuaikan agar tidak ada konflik.