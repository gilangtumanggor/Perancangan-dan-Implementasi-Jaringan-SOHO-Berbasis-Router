# Perancangan-dan-Implementasi-Jaringan-SOHO-Berbasis-Router
Langkah" Proyek tersebut
Memahami topologi jaringan dasar (Star Topology).

Mampu melakukan konfigurasi IP Address (Statik dan DHCP).

Mengimplementasikan keamanan nirkabel (Wi-Fi Password).

Melakukan pengujian konektivitas antar perangkat.

Alat dan Bahan

Hardware: 1 buah Router (bisa menggunakan router Wi-Fi rumahan), kabel LAN (RJ45), Laptop/PC, dan Smartphone.

Software: Browser (untuk akses menu admin router) atau aplikasi simulasi seperti Cisco Packet Tracer jika Anda tidak memiliki perangkat fisik.

Langkah-Langkah Proses Proyek
1. Perencanaan Topologi

Tentukan di mana router akan diletakkan dan perangkat apa saja yang akan terhubung.

Wired (Kabel): Untuk PC Desktop agar koneksi lebih stabil.

Wireless (Nirkabel): Untuk Laptop dan Smartphone agar fleksibel.

2. Konfigurasi Fisik

Hubungkan router ke sumber daya (listrik).

Jika ada modem internet, hubungkan kabel dari modem ke port WAN pada router.

Hubungkan PC ke port LAN router menggunakan kabel RJ45.

3. Masuk ke Dashboard Konfigurasi

Buka browser di PC, ketik alamat IP default router (biasanya 192.168.1.1 atau 192.168.0.1).

Masukkan username dan password admin (cek di stiker bawah router).

4. Pengaturan Local Area Network (LAN) & DHCP

Atur IP Address LAN (Contoh: 192.168.10.1).

Aktifkan fitur DHCP Server agar setiap perangkat yang terhubung otomatis mendapatkan IP dalam rentang 192.168.10.2 sampai 192.168.10.50.

5. Pengaturan Wireless (Wi-Fi)

Beri nama jaringan (SSID), contoh: "Kantor_Digital".

Pilih metode keamanan WPA2-PSK (paling umum dan aman).

Buat password yang kuat (minimal 8 karakter, kombinasi huruf dan angka).

6. Pengujian (Testing)

Cek Koneksi: Hubungkan smartphone ke Wi-Fi yang baru dibuat.

Ping Test: Buka Command Prompt (CMD) di PC, lalu ketik ping [IP_Smartphone]. Jika muncul tulisan "Reply from...", berarti perangkat sudah saling mengenali.

Laporan Hasil Proyek
Setelah selesai, buatlah tabel sederhana untuk mendokumentasikan hasil konfigurasi Anda:

Nama Perangkat	Tipe Koneksi	IP Address	Status
Router	Gateway	192.168.10.1	Aktif
PC Admin	Kabel LAN	192.168.10.2	Sukses Ping
Smartphone	Wi-Fi	192.168.10.3	Sukses Ping
