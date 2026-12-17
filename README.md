# Server Kantor Mini - Tugas Besar Sistem Operasi

Dokumentasi proyek Tugas Besar Sistem Operasi: membangun satu server terintegrasi berbasis **Debian 13** di VMware Workstation untuk studi kasus **Hotel Melati Indah (Kelompok 07)**. Seluruh layanan dari Modul 1 sampai 5 (manajemen sistem, jaringan, penyimpanan, Docker, SSH, bash scripting, web server, DNS, mail server, dan firewall) telah terpasang, dikonfigurasi, dan berjalan bersamaan dengan firewall aktif.

## Anggota & Pembagian Tugas

| Nama | Peran | Cakupan | Tanggung Jawab | 
| ----- | ----- | ----- | ----- | 
| **Ifan Maulana Abi** | System Administrator | W-01 s.d. W-11 | Setup VM Debian 13, hostname, user & direktori `/data`, hak akses, jaringan (`ens33` & `ens37`), update repository, disk LVM + mount `/data`, Docker & container Nginx, serta manajemen snapshot VM. | 
| **Kanza Febryan Khoiri** | Network Service Engineer | W-18 s.d. W-22 | Konfigurasi Nginx (root custom & website statis Hotel Melati Indah), DNS BIND (forward & reverse zone, NS/A/MX/PTR), serta pengujian `nslookup` dari host. | 
| **Sanny Kurniawan** | Mail & Security Engineer | W-23 s.d. W-28 | Konfigurasi Postfix + Dovecot (IMAP & SASL), setup akun email Thunderbird (host & VM), skenario email antar divisi hotel, serta konfigurasi dan pengujian `firewalld`. | 
| **Mario Bagaskara** | Automation & Integration | W-12 s.d. W-17 | Konfigurasi SSH port `907` via PuTTY, pembuatan 3 bash script (`cek_layanan.sh`, `buat_user.sh`, `tagihan_kamar.sh`), serta koordinasi integrasi & uji reboot. | 

## Ringkasan Konfigurasi & Parameter (K07 - Hotel Melati Indah)

Berikut parameter unik Kelompok 07 yang digunakan di seluruh file konfigurasi dan pengujian:

* **Sistem Operasi:** Debian 13
* **Kelompok / Studi Kasus:** `K07` / **Hotel Melati Indah**
* **Hostname:** `srv-hotel-k07`
* **Domain Utama:** `hotel-k07.sisjarlab.io`
* **Host Web & Mail:** `www.hotel-k07.sisjarlab.io` & `mail.hotel-k07.sisjarlab.io`
* **Root Direktori Web:** `/usr/share/nginx/hotel-k07.sisjarlab.io/`
* **Port SSH:** `907` (non-default, menggantikan port 22)
* **Docker Container:** `hotel_k07` (port host `8007` → port `80` container)
* **IP Server (`ens37`):** `10.10.80.1/25` (Host-Only)
* **IP Host (Windows):** `10.10.80.2/25`
* **Partisi Data:** `/dev/sdb1` (`ext4`, tipe Linux LVM) di-mount ke `/data`
* **Divisi & User Linux / Email:**
  * `resepsionis` → `dimas` (`dimas@hotel-k07.sisjarlab.io`)
  * `housekeeping` → `eka` (`eka@hotel-k07.sisjarlab.io`)
  * `manajer` → `farah` (`farah@hotel-k07.sisjarlab.io`)

## Arsitektur & Layanan di Dalam Project

Proyek ini terdiri dari satu VM server **Debian 13** (`srv-hotel-k07`) yang terhubung ke internet via NAT (`ens33`) dan ke host Windows sebagai client via Host-Only (`ens37`):

* **Sistem Dasar & Storage:** User divisi hotel (`dimas`, `eka`, `farah`) dengan isolasi hak akses (`chown` & `chmod`) di bawah direktori `/data/resepsionis/`, `/data/housekeeping/`, dan `/data/manajer/` yang otomatis ter-mount saat boot melalui `/etc/fstab`.
* **Containerization:** Docker berjalan dengan container Nginx `hotel_k07` yang dapat diakses dari host melalui `http://10.10.80.1:8007`.
* **Remote Access & Otomasi:** SSH dipindahkan ke port `907` dengan akses awal menggunakan user divisi sebelum berpindah ke `root`. Tersedia 3 bash script executable di `/data/script/`: `cek_layanan.sh`, `buat_user.sh`, dan `tagihan_kamar.sh` (input tarif dan jumlah malam beberapa tamu untuk menghitung total tagihan).
* **Web & DNS Server:** Nginx menyajikan website statis **Hotel Melati Indah** (tipe kamar, fasilitas, dan tarif) pada `http://www.hotel-k07.sisjarlab.io`. BIND mengelola resolusi nama domain (forward zone `db.hotel-k07.sisjarlab.io` dengan record NS, A, MX) dan reverse lookup (`db.10.10.80` dengan record PTR).
* **Mail Server & Keamanan:** Postfix dan Dovecot melayani SMTP, IMAP, dan SASL untuk alur email internal hotel (resepsionis kirim daftar *check-in* ke housekeeping → housekeeping lapor ke manajer → manajer balas). `firewalld` aktif pada zona `public` dan hanya mengizinkan layanan `dns`, `http`, `smtp`, `imap`, port SSH `907/tcp`, serta port Docker `8007/tcp`.

## Status Implementasi (W-01 s.d. W-28)

Semua spesifikasi wajib telah selesai diimplementasikan dan diuji.

### 1. Sistem Dasar, Jaringan, Storage, & Docker (Ifan)

* [x] **W-01** Debian 13 terpasang di VMware dengan hostname `srv-hotel-k07`.
* [x] **W-02** Minimal 3 user Linux (`dimas`, `eka`, `farah`) dibuat dengan `useradd` dan `passwd`.
* [x] **W-03** Struktur direktori `/data/resepsionis/`, `/data/housekeeping/`, dan `/data/manajer/` berisi file contoh.
* [x] **W-04** Hak akses direktori diatur (`chown` & `chmod`); user divisi lain ditolak (*Permission denied*).
* [x] **W-05** Adapter `ens33` (NAT) aktif dan terhubung ke internet (`ping 8.8.8.8`).
* [x] **W-06** Adapter `ens37` diset manual ke `10.10.80.1/25` dan dapat di-ping dari host.
* [x] **W-07** Repository Debian (`apt`) terkonfigurasi dan sistem diperbarui.
* [x] **W-08** Virtual disk baru (min. 5 GB) dipartisi Linux LVM (`fdisk`) dan diformat `ext4`.
* [x] **W-09** Partisi di-mount ke `/data` dan terdaftar di `/etc/fstab` (persisten setelah reboot).
* [x] **W-10** Docker terpasang, berstatus `active` dan `enabled`.
* [x] **W-11** Container Nginx `hotel_k07` berjalan di port `8007`, bisa diakses di `http://10.10.80.1:8007`.

### 2. Remote Access & Bash Scripting (Mario)

* [x] **W-12** SSH berjalan di port `907` dan dapat diakses melalui PuTTY dari host.
* [x] **W-13** Login SSH dilakukan dengan user divisi, lalu berpindah ke root dengan `su -`.
* [x] **W-14** Script `cek_layanan.sh` (array layanan + `for` loop `systemctl is-active`).
* [x] **W-15** Script `buat_user.sh` (array user + loop `useradd` + ringkasan aritmatika).
* [x] **W-16** Script kasus `tagihan_kamar.sh` (input tarif & jumlah malam beberapa tamu, hitung total tagihan menggunakan `read`, variabel, aritmatika, dan loop).
* [x] **W-17** Semua script diberi `chmod +x`, disimpan di `/data/script/`, dan dilengkapi komentar.

### 3. Web Server & DNS Server (Kanza)

* [x] **W-18** Nginx terpasang, `active`, `enabled`, dengan `root /usr/share/nginx/hotel-k07.sisjarlab.io/` dan `server_name www.hotel-k07.sisjarlab.io`.
* [x] **W-19** Website statis (`index.html` + halaman tambahan) berisi tipe kamar, fasilitas, dan tarif Hotel Melati Indah.
* [x] **W-20** BIND forward zone (`db.hotel-k07.sisjarlab.io`) memuat record NS, A (`ns`, `www`, `mail`, domain utama), dan MX.
* [x] **W-21** BIND reverse zone (`db.10.10.80`) memuat record PTR untuk `10.10.80.1`.
* [x] **W-22** `nslookup` (`www.hotel-k07.sisjarlab.io`, `mail.hotel-k07.sisjarlab.io`, `10.10.80.1`) dan akses `http://www.hotel-k07.sisjarlab.io` dari host berhasil.

### 4. Mail Server & Firewall (Sanny)

* [x] **W-23** Postfix terkonfigurasi (`myhostname = mail.hotel-k07.sisjarlab.io`, `mydomain = hotel-k07.sisjarlab.io`, `mynetworks` mencakup `10.10.80.0/25`).
* [x] **W-24** Dovecot terkonfigurasi untuk IMAP dan SASL.
* [x] **W-25** Minimal 3 akun email divisi (`dimas`, `eka`, `farah`) terdaftar di Thunderbird (sebagian di host, sebagian di VM).
* [x] **W-26** Skenario email antar divisi berhasil: resepsionis kirim daftar *check-in* ke housekeeping → housekeeping lapor ke manajer → manajer balas.
* [x] **W-27** `firewalld` aktif dan zona `public` hanya membuka `dns`, `http`, `smtp`, `imap`, port SSH `907/tcp`, dan port Docker `8007/tcp`.
* [x] **W-28** Uji tutup-buka layanan `http` di firewall berhasil dibuktikan.

## Daftar Deliverable

Seluruh berkas pengumpulan menggunakan format nama `TUBES_SISOP_K07_hotel_<namafile>`:

* **D1:** Rancangan Awal (PDF)
* **D2:** Logbook Mingguan (Week 12, 13, 14)
* **D3:** Laporan Akhir (PDF)
* **D4:** Arsip Konfigurasi & Script (`TUBES_SISOP_K07_hotel_config.tar.gz`) — berisi `/etc/hostname`, `/etc/fstab`, `/etc/ssh/sshd_config`, konfigurasi Nginx + isi `/usr/share/nginx/hotel-k07.sisjarlab.io/`, konfigurasi & zone BIND, konfigurasi Postfix & Dovecot, output `firewall.txt`, dan `/data/script/`.
* **D5:** Video Demo (10–15 menit)
* **D6:** Slide Presentasi (maks. 12 slide)