# Deployment Guide

## 1. Overview

Dokumen ini menjelaskan prosedur deployment Hermes Agent pada AWS EC2 menggunakan Ansible.

Deployment dilakukan melalui SSH dari Ansible Control Node menuju managed node. Ansible kemudian menjalankan konfigurasi sistem dan instalasi Hermes Agent berdasarkan playbook yang tersedia dalam repository.

Proses deployment mencakup:

1. Persiapan repository dan inventory.
2. Konfigurasi kredensial menggunakan Ansible Vault.
3. Verifikasi konektivitas managed node.
4. Validasi playbook.
5. Eksekusi deployment.
6. Verifikasi layanan hasil deployment.

## 2. Clone Repository

Clone repository pada Ansible Control Node:

```bash
git clone git@github.com:ManReank/Learning-agent.git
cd Learning-agent
```

Pastikan struktur repository tersedia:

```bash
tree -L 4
```

## 3. Configure Inventory

Repository menyediakan `hosts.ini.example` sebagai template inventory.

Salin template menjadi inventory lokal:

```bash
cp ansible/inventory/hosts.ini.example \
   ansible/inventory/production.ini
```

Edit inventory:

```bash
nano ansible/inventory/production.ini
```

Sesuaikan alamat server, SSH user, dan lokasi private key:

```ini
[agent_server]
agent-server ansible_host=YOUR_SERVER_IP ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/YOUR_PRIVATE_KEY.pem
```

Pastikan private key memiliki permission yang sesuai:

```bash
chmod 600 ~/.ssh/YOUR_PRIVATE_KEY.pem
```

Inventory ini digunakan oleh Ansible untuk menentukan managed node yang akan menerima konfigurasi.

## 4. Configure Ansible Vault

Ansible Vault digunakan untuk mengenkripsi kredensial yang diperlukan oleh Hermes Agent.

Buat file Vault:

```bash
ansible-vault create \
  ansible/group_vars/agent_server/vault.yml
```

Masukkan variabel berikut ketika editor terbuka:

```yaml
hermes_dashboard_username: "YOUR_DASHBOARD_USERNAME"
hermes_dashboard_password_hash: "YOUR_PASSWORD_HASH"
hermes_dashboard_secret: "YOUR_DASHBOARD_SECRET"

telegram_bot_token: "YOUR_TELEGRAM_BOT_TOKEN"
telegram_allowed_users: "YOUR_TELEGRAM_USER_ID"
```

Ganti seluruh nilai placeholder dengan kredensial aktual.

Simpan dan tutup editor. Ansible Vault akan mengenkripsi file tersebut.

Jika file Vault sudah tersedia dan ingin diperbarui, gunakan:

```bash
ansible-vault edit \
  ansible/group_vars/agent_server/vault.yml
```

Jangan memasukkan password Vault ke dalam repository. Simpan password tersebut secara aman karena diperlukan setiap kali menjalankan playbook yang membaca file Vault.

## 5. Verify Connectivity

Sebelum deployment, pastikan Ansible dapat menjangkau managed node.

Periksa inventory:

```bash
ansible-inventory --graph
```

Uji konektivitas:

```bash
ansible agent_server -m ping
```

Jika Vault password diminta oleh konfigurasi atau inventory yang digunakan, masukkan password yang sesuai.

Ansible harus berhasil melakukan koneksi SSH dan mengembalikan respons `pong` dari managed node.

## 6. Validate Playbook

Lakukan pemeriksaan sintaks sebelum menjalankan deployment:

```bash
ansible-playbook ansible/site.yml --syntax-check
```

Pemeriksaan ini memastikan struktur YAML dan sintaks playbook dapat dibaca oleh Ansible.

Perlu diperhatikan bahwa syntax check tidak menjamin seluruh task berhasil dijalankan pada managed node.

## 7. Execute Deployment

Jalankan playbook utama:

```bash
ansible-playbook ansible/site.yml --ask-vault-pass
```

Masukkan password Ansible Vault ketika diminta.

Playbook menjalankan dua role secara berurutan:

| Role | Responsibilities |
|---|---|
| `common` | Memperbarui package cache, memasang paket dasar, dan mengatur swap |
| `hermes` | Memasang Hermes Agent, membuat konfigurasi environment, dan menyiapkan layanan systemd |

Ansible akan menampilkan status setiap task selama proses deployment berlangsung.

Pastikan proses berakhir tanpa task berstatus `failed`.

## 8. Verify Deployment

Setelah playbook selesai, periksa status layanan pada managed node:

```bash
ansible agent_server -b -m command \
  -a "systemctl is-active hermes"
```

Periksa Hermes Gateway:

```bash
ansible agent_server -b -m command \
  -a "systemctl is-active hermes-gateway"
```

Kedua layanan diharapkan mengembalikan status:

```text
active
```

Periksa status lengkap apabila diperlukan:

```bash
ansible agent_server -b -m command \
  -a "systemctl status hermes --no-pager"
```

```bash
ansible agent_server -b -m command \
  -a "systemctl status hermes-gateway --no-pager"
```

Periksa versi Hermes Agent:

```bash
ansible agent_server -m command \
  -a "/home/ubuntu/.local/bin/hermes --version"
```

Status service yang aktif menunjukkan bahwa systemd berhasil menjalankan layanan. Pengujian fungsi integrasi dilakukan secara terpisah sesuai prosedur pada dokumen Verification.

## 9. Configuration Updates

Apabila terdapat perubahan konfigurasi pada variabel Ansible atau template systemd, jalankan kembali playbook:

```bash
ansible-playbook ansible/site.yml --ask-vault-pass
```

Ansible akan mengevaluasi konfigurasi yang tersedia dan menerapkan perubahan sesuai kondisi managed node.

Untuk memperbarui kredensial:

```bash
ansible-vault edit \
  ansible/group_vars/agent_server/vault.yml
```

Setelah perubahan disimpan, jalankan kembali playbook agar environment file pada server diperbarui.

## 10. Deployment Scope

Prosedur ini hanya mencakup deployment dan konfigurasi Hermes Agent pada instance EC2 yang sudah tersedia.

Pembuatan instance EC2, konfigurasi jaringan AWS, instalasi dan autentikasi Tailscale, serta instalasi layanan eksternal seperti 9Router tidak termasuk dalam eksekusi playbook utama.
