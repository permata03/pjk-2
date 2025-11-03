
<img width="800" alt="image" src="https://github.com/user-attachments/assets/eeae98b8-eb5a-49db-aff0-5ac98e7a8abc" />

Penjelasan:  
Pada tahap ini perangkat (PC, switch, dan router) sudah dihubungkan menggunakan kabel, tetapi koneksi antar-perangkat belum aktif.  
Warna merah pada kabel menunjukkan interface masih down — artinya belum ada konfigurasi IP atau port belum diaktifkan (`no shutdown` belum dijalankan).  
Biasanya ini terjadi karena router atau switch masih dalam kondisi default atau baru ditambahkan.

---


<img width="800" alt="image" src="https://github.com/user-attachments/assets/93cf57e4-ffa4-47e6-9ec3-76b42f86a87a" />

Penjelasan:  
Kabel berubah menjadi hijau menandakan bahwa interface antar-perangkat sudah aktif dan tersambung dengan benar.  
Hal ini terjadi setelah dilakukan konfigurasi seperti berikut:
R1(config)# interface g0/0/1
R1(config-if)# no shutdown

<img width="800" alt="image" src="https://github.com/user-attachments/assets/5b921cab-6f35-429d-9d2f-2d160a5b1f02" />

Penjelasan:  
Hasil perintah `ping 192.168.1.3` menunjukkan gagal (0%).  
Artinya perangkat belum bisa saling berkomunikasi.  
Kemungkinan penyebab:
- IP address belum dikonfigurasi dengan benar  
- Interface router belum aktif  
- Gateway pada PC belum diset  

Meskipun kabel sudah hijau, secara logika jaringan masih belum terhubung.

---

<img width="800" alt="image" src="https://github.com/user-attachments/assets/fdab9f8f-4136-4877-953d-9932700eed27" />

Penjelasan:  
Setelah konfigurasi diperbaiki (IP, interface diaktifkan, dan konfigurasi disimpan), hasil ping menunjukkan:

Success rate is 80 percent (4/5)

java
Copy code

Artinya koneksi sudah berhasil.  
PC kini bisa berkomunikasi dengan router.  
Kegagalan pada paket pertama biasanya disebabkan oleh proses ARP (pencarian alamat MAC).
