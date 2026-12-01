# Deployment Verification

## 1. Overview

Dokumen ini menjelaskan prosedur verifikasi setelah deployment Hermes Agent pada AWS EC2 menggunakan Ansible.

Verifikasi dilakukan untuk memastikan konfigurasi server berhasil diterapkan, layanan Hermes berjalan melalui systemd, dan integrasi eksternal dapat digunakan sesuai fungsinya.

Pengujian dibagi menjadi tiga kategori:

1. Infrastructure verification.
2. Service verification.
3. Functional verification.

## 2. Infrastructure Verification

### 2.1 Verify Ansible Execution

Periksa hasil eksekusi playbook dan pastikan tidak terdapat task yang berstatus `failed`.

Contoh ringkasan hasil eksekusi:

```text
PLAY RECAP
agent-server : ok=... changed=... unreachable=0 failed=0
```

Nilai `failed=0` dan `unreachable=0` menunjukkan bahwa playbook selesai tanpa kegagalan task maupun masalah konektivitas SSH.

### 2.2 Verify Base Packages

Periksa ketersediaan paket dasar yang dipasang oleh role `common`:

```bash
ansible agent_server -b -m command \
  -a "dpkg -l curl git unzip ca-certificates gnupg jq xz-utils"
```

Pastikan paket yang diperlukan berada dalam kondisi terpasang.

### 2.3 Verify Swap

Periksa penggunaan swap pada managed node:

```bash
ansible agent_server -b -m command \
  -a "swapon --show"
```

Periksa juga informasi memori:

```bash
ansible agent_server -b -m command \
  -a "free -h"
```

Hasil pemeriksaan digunakan untuk melihat konfigurasi swap yang aktif pada server.

## 3. Service Verification

### 3.1 Verify Hermes Installation

Periksa versi Hermes Agent:

```bash
ansible agent_server -m command \
  -a "/home/ubuntu/.local/bin/hermes --version"
```

Perintah harus mengembalikan informasi versi binary Hermes yang terpasang.

### 3.2 Verify Hermes Runtime

Periksa status layanan Hermes:

```bash
ansible agent_server -b -m command \
  -a "systemctl is-active hermes"
```

Periksa status lengkap:

```bash
ansible agent_server -b -m command \
  -a "systemctl status hermes --no-pager"
```

### 3.3 Verify Hermes Gateway

Periksa status layanan gateway:

```bash
ansible agent_server -b -m command \
  -a "systemctl is-active hermes-gateway"
```

Periksa status lengkap:

```bash
ansible agent_server -b -m command \
  -a "systemctl status hermes-gateway --no-pager"
```

Kedua layanan diharapkan berada dalam status `active`.

### 3.4 Verify Service Logs

Apabila layanan tidak berjalan sebagaimana mestinya, periksa log systemd:

```bash
sudo journalctl -u hermes -n 100 --no-pager
```

```bash
sudo journalctl -u hermes-gateway -n 100 --no-pager
```

Log digunakan untuk mengidentifikasi kesalahan konfigurasi, kegagalan startup, maupun masalah ketika layanan berjalan.

Hindari membagikan log tanpa memeriksa kemungkinan adanya token, kredensial, atau informasi sensitif.

## 4. Functional Verification

Pemeriksaan status systemd belum membuktikan bahwa seluruh kemampuan Hermes Agent berfungsi. Karena itu, pengujian fungsional dilakukan secara terpisah.

### 4.1 Model Provider and Routing

Pengujian dilakukan untuk memastikan Hermes Agent dapat berkomunikasi dengan model AI melalui 9Router.

Prosedur:

1. Pastikan layanan 9Router tersedia.
2. Pastikan konfigurasi provider pada Hermes sesuai dengan endpoint dan kredensial yang digunakan.
3. Kirim permintaan melalui antarmuka Hermes.
4. Periksa apakah respons model diterima dengan benar.

Kriteria keberhasilan: Hermes Agent dapat mengirim permintaan ke model melalui 9Router dan menerima respons yang valid.

### 4.2 Hermes Tools

Pengujian dilakukan dengan menjalankan fungsi tools yang tersedia pada Hermes Agent.

Prosedur:

1. Kirim permintaan yang membutuhkan penggunaan tool.
2. Amati apakah Hermes memilih dan menjalankan tool yang sesuai.
3. Periksa hasil eksekusi yang dikembalikan kepada pengguna.

Kriteria keberhasilan: tool dapat dipanggil dan menghasilkan keluaran sesuai fungsi yang diuji.

### 4.3 Telegram Integration

Pengujian dilakukan melalui Telegram menggunakan bot yang telah dikonfigurasi.

Prosedur:

1. Buka percakapan dengan bot Telegram.
2. Kirim pesan dari akun yang diizinkan.
3. Pastikan pesan diteruskan ke Hermes Agent.
4. Periksa respons yang dikembalikan oleh bot.

Kriteria keberhasilan: pengguna yang diizinkan dapat berinteraksi dengan Hermes melalui Telegram dan menerima respons.

### 4.4 Reminder Functionality

Pengujian dilakukan untuk memastikan fitur pengingat dapat dijalankan.

Prosedur:

1. Buat pengingat melalui antarmuka yang tersedia.
2. Periksa apakah pengingat berhasil dijadwalkan.
3. Tunggu hingga waktu pemicu.
4. Pastikan notifikasi pengingat diterima melalui Telegram.

Kriteria keberhasilan: pengingat dijadwalkan dan notifikasi dikirim sesuai waktu yang ditentukan.

### 4.5 Notion Integration

Pengujian dilakukan untuk memastikan Hermes dapat menggunakan integrasi Notion.

Prosedur:

1. Kirim permintaan yang membutuhkan akses ke Notion.
2. Pastikan Hermes menjalankan tool integrasi yang sesuai.
3. Periksa hasil operasi atau informasi yang dikembalikan.
4. Jika melakukan perubahan data, verifikasi hasilnya pada workspace Notion.

Kriteria keberhasilan: Hermes dapat menjalankan operasi Notion yang diuji dan mengembalikan hasil yang sesuai.

## 5. Verification Summary

Hasil pengujian dicatat berdasarkan kategori dan kondisi aktual setiap pengujian.

| Category | Verification Item | Expected Result |
|---|---|---|
| Infrastructure | Ansible execution | `failed=0`, `unreachable=0` |
| Infrastructure | Base packages | Paket terpasang |
| Infrastructure | Swap | Konfigurasi swap dapat diperiksa |
| Service | Hermes installation | Versi binary dapat ditampilkan |
| Service | Hermes runtime | Service `active` |
| Service | Hermes gateway | Service `active` |
| Functional | Model routing | Respons model diterima |
| Functional | Hermes tools | Tool berhasil dieksekusi |
| Functional | Telegram | Pesan dan respons berhasil |
| Functional | Reminder | Notifikasi diterima |
| Functional | Notion | Operasi integrasi berhasil |

## 6. Verification Notes

Hasil pemeriksaan harus dibedakan berdasarkan jenis bukti yang diperoleh.

- Status `active` pada systemd hanya menunjukkan bahwa layanan berjalan
