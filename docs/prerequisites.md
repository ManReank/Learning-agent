# Deployment Prerequisites

## 1. Overview

Dokumen ini menjelaskan persyaratan perangkat keras, perangkat lunak, jaringan, dan kredensial yang harus disiapkan sebelum menjalankan deployment Hermes Agent menggunakan Ansible.

Deployment menggunakan AWS EC2 sebagai managed node dan Ansible sebagai configuration management tool. Seluruh persyaratan dalam dokumen ini harus dipenuhi sebelum playbook dijalankan.

## 2. Infrastructure Requirements

### 2.1 AWS EC2 Instance

Siapkan instance AWS EC2 dengan spesifikasi dan konfigurasi berikut:

| Parameter | Persyaratan |
|---|---|
| Cloud Provider | Amazon Web Services |
| Compute Service | Amazon EC2 |
| Operating System | Ubuntu Server |
| Architecture | ARM64 (AArch64) |
| Access Method | SSH |
| Privilege | User dengan akses sudo |
| Network | Internet connectivity |
| Python | Python 3 pada managed node |

Instance harus sudah aktif dan dapat diakses melalui SSH sebelum deployment dimulai.

Pemilihan ukuran instance disesuaikan dengan kebutuhan penggunaan Hermes Agent dan layanan pendukung yang dijalankan pada server.

### 2.2 Ansible Control Node

Mesin administrator digunakan untuk menjalankan Ansible Playbook.

Persyaratan perangkat lunak:

- Linux atau sistem operasi yang didukung sebagai Ansible control node.
- Python environment yang dibutuhkan Ansible.
- Ansible Core.
- OpenSSH client.
- Git untuk mengambil repository.

Verifikasi instalasi:

```bash
ansible --version
ssh -V
git --version
```

Pastikan perintah `ansible-vault` juga tersedia:

```bash
ansible-vault --version
```

## 3. Network Requirements

### 3.1 SSH Connectivity

Control node harus dapat terhubung ke instance EC2 melalui SSH menggunakan private key yang sesuai.

Pastikan:

- Security Group EC2 mengizinkan koneksi SSH dari alamat IP control node.
- Private key tersedia pada control node.
- User SSH sesuai dengan konfigurasi inventory.
- Koneksi SSH berhasil sebelum playbook dijalankan.

Pengujian koneksi:

```bash
ssh -i ~/.ssh/YOUR_PRIVATE_KEY.pem \
  ubuntu@YOUR_SERVER_IP
```

### 3.2 Tailscale Connectivity

Hermes runtime dikonfigurasi untuk menggunakan alamat IPv4 dari interface `tailscale0`.

Oleh karena itu, Tailscale harus sudah terpasang, terautentikasi, dan aktif pada EC2 sebelum deployment.

Periksa status interface:

```bash
tailscale status
ip -4 addr show tailscale0
```

Pastikan interface `tailscale0` memiliki alamat IPv4.

Playbook saat ini tidak memasang atau mengautentikasi Tailscale secara otomatis.

### 3.3 Internet Connectivity

Instance EC2 membutuhkan akses internet untuk mengunduh paket sistem dan menjalankan installer Hermes Agent.

Pastikan koneksi keluar tersedia untuk:

- Ubuntu package repositories.
- Hermes Agent installation endpoint.
- Layanan eksternal yang digunakan oleh integrasi AI Agent.

## 4. External Service Requirements

Beberapa layanan eksternal perlu disiapkan secara terpisah dari deployment Ansible.

| Service | Requirement | Purpose |
|---|---|---|
| Tailscale | Akun dan perangkat terautentikasi | Jaringan privat |
| 9Router | Gateway dan konfigurasi provider tersedia | Model routing |
| Telegram | Bot dan Bot Token | Antarmuka pengguna |
| Notion | Integrasi dan akses API yang sesuai | Pengelolaan pengetahuan |

Ketersediaan layanan tersebut diperlukan sesuai fitur integrasi yang akan digunakan.

Konfigurasi dan instalasi layanan eksternal tidak termasuk dalam cakupan playbook utama.

## 5. Credential Requirements

Deployment membutuhkan beberapa kredensial dan konfigurasi sensitif.

Variabel berikut dikelola menggunakan Ansible Vault:

| Variable | Description |
|---|---|
| `hermes_dashboard_username` | Username dashboard Hermes |
| `hermes_dashboard_password_hash` | Password hash dashboard |
| `hermes_dashboard_secret` | Secret dashboard |
| `telegram_bot_token` | Telegram Bot Token |
| `telegram_allowed_users` | Daftar Telegram user ID yang diizinkan |

Nilai kredensial tidak boleh ditulis langsung ke file konfigurasi yang dilacak Git.

Siapkan password Ansible Vault untuk mengenkripsi dan membuka file kredensial.

## 6. Repository Requirements

Clone repository pada control node:

```bash
git clone git@github.com:ManReank/Learning-agent.git
cd Learning-agent
```

Pastikan struktur Ansible tersedia:

```text
ansible/
├── group_vars/
│   ├── all.yml
│   └── agent_server/
├── inventory/
│   └── hosts.ini.example
├── roles/
│   ├── common/
│   └── hermes/
└── site.yml
```

Inventory aktual dan file Vault harus dibuat secara lokal berdasarkan konfigurasi lingkungan masing-masing.

## 7. Pre-deployment Checklist

Sebelum menjalankan playbook, pastikan seluruh persyaratan berikut terpenuhi:

- [ ] Instance EC2 Ubuntu ARM64 sudah tersedia.
- [ ] SSH dapat mengakses EC2 menggunakan private key.
- [ ] User target memiliki hak akses sudo.
- [ ] Python 3 tersedia pada managed node.
- [ ] Ansible Core tersedia pada control node.
- [ ] Tailscale sudah aktif pada EC2.
- [ ] Interface `tailscale0` memiliki alamat IPv4.
- [ ] Instance EC2 memiliki konektivitas internet.
- [ ] Inventory telah dikonfigurasi.
- [ ] Ansible Vault telah dibuat dan berisi variabel yang diperlukan.
- [ ] Layanan eksternal telah disiapkan sesuai kebutuhan integrasi.

Deployment dapat dilanjutkan setelah seluruh persyaratan yang relevan terpenuhi.
