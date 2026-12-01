# Learning Agent

Otomatisasi deployment Hermes Agent pada infrastruktur cloud menggunakan Ansible.

Repository ini berisi konfigurasi Ansible untuk menyiapkan lingkungan server dan menjalankan Hermes Agent pada AWS EC2 berbasis ARM64 dengan Ubuntu. Otomasi mencakup instalasi paket dasar, konfigurasi swap, instalasi Hermes Agent, pengelolaan environment, serta konfigurasi layanan systemd.

## Architecture

```text
Ansible Control Node
        |
        | SSH
        v
AWS EC2 - Ubuntu ARM64
        |
        +-- Common Role
        |     +-- Base packages
        |     +-- Swap configuration
        |
        +-- Hermes Role
              +-- Hermes installation
              +-- Environment configuration
              +-- hermes.service
              +-- hermes-gateway.service
        |
        +-- External Integrations
              +-- Tailscale
              +-- 9Router
              +-- Telegram
              +-- Notion
```

Ansible digunakan untuk konfigurasi server dan deployment aplikasi. Provisioning EC2, konfigurasi SSH, instalasi dan autentikasi Tailscale, serta konfigurasi layanan eksternal dilakukan secara terpisah.

## Repository Structure

```text
.
├── ansible.cfg
├── ansible/
│   ├── group_vars/
│   │   ├── all.yml
│   │   └── agent_server/
│   │       └── vault.yml
│   ├── inventory/
│   │   ├── hosts.ini.example
│   │   └── production.ini
│   ├── roles/
│   │   ├── common/
│   │   │   └── tasks/
│   │   │       └── main.yml
│   │   └── hermes/
│   │       ├── handlers/
│   │       │   └── main.yml
│   │       ├── tasks/
│   │       │   └── main.yml
│   │       └── templates/
│   │           ├── hermes.env.j2
│   │           ├── hermes-gateway.service.j2
│   │           └── hermes.service.j2
│   └── site.yml
├── docs/
│   ├── architecture.md
│   ├── prerequisites.md
│   ├── deployment.md
│   └── verification.md
├── .gitignore
└── README.md
```

> `production.ini` dan `vault.yml` merupakan file konfigurasi lokal yang tidak disertakan dalam repository karena mengandung informasi infrastruktur dan kredensial.

## Requirements

**Control Node**
- Linux
- Python 3
- Ansible Core
- OpenSSH client
- Git

**Managed Node**
- AWS EC2 ARM64
- Ubuntu
- SSH access dengan hak sudo
- Python 3
- Koneksi internet

**External Requirements**
- Tailscale telah terpasang dan terautentikasi pada server.
- Interface `tailscale0` tersedia dan memiliki alamat IPv4.
- Konfigurasi 9Router dan model provider tersedia.
- Telegram Bot Token dan Telegram User ID.
- Kredensial serta integrasi Notion jika digunakan.

Detail persyaratan tersedia pada [Prerequisites](docs/prerequisites.md).

## Deployment

### 1. Clone Repository

```bash
git clone https://github.com/ManReank/Learning-agent.git
cd Learning-agent
```

### 2. Configure Inventory

Salin template inventory:

```bash
cp ansible/inventory/hosts.ini.example \
   ansible/inventory/production.ini
```

Edit `production.ini` sesuai alamat server, pengguna SSH, dan lokasi private key.

### 3. Configure Ansible Vault

Buat file Vault:

```bash
ansible-vault create \
  ansible/group_vars/agent_server/vault.yml
```

Masukkan variabel kredensial yang dibutuhkan oleh template Hermes:

```yaml
hermes_dashboard_username: "YOUR_DASHBOARD_USERNAME"
hermes_dashboard_password_hash: "YOUR_PASSWORD_HASH"
hermes_dashboard_secret: "YOUR_DASHBOARD_SECRET"
telegram_bot_token: "YOUR_TELEGRAM_BOT_TOKEN"
telegram_allowed_users: "YOUR_TELEGRAM_USER_ID"
```

Gunakan `ansible-vault edit` untuk mengubah konfigurasi setelah file dibuat.

### 4. Verify Connectivity

```bash
ansible-inventory --graph

ansible agent_server -m ping
```

### 5. Validate and Run Playbook

Periksa sintaks playbook:

```bash
ansible-playbook ansible/site.yml \
  --syntax-check \
  --ask-vault-pass
```

Jalankan deployment:

```bash
ansible-playbook ansible/site.yml \
  --ask-vault-pass
```

Perintah tersebut menjalankan role `common` dan `hermes` pada host yang terdaftar dalam inventory.

Untuk prosedur deployment lengkap, lihat [Deployment Guide](docs/deployment.md).

## Verification

Setelah deployment selesai, periksa status layanan:

```bash
ansible agent_server -b -m command \
  -a "systemctl is-active hermes"

ansible agent_server -b -m command \
  -a "systemctl is-active hermes-gateway"
```

Periksa versi Hermes:

```bash
ansible agent_server -m command \
  -a "/home/ubuntu/.local/bin/hermes --version"
```

Pengujian fungsional mencakup model routing, Hermes tools, Telegram, reminder, dan integrasi Notion.

Panduan pemeriksaan lengkap tersedia pada [Verification Guide](docs/verification.md).

## Documentation

| Document | Description |
|---|---|
| [Architecture](docs/architecture.md) | Arsitektur dan komponen sistem |
| [Prerequisites](docs/prerequisites.md) | Persyaratan control node dan managed node |
| [Deployment](docs/deployment.md) | Konfigurasi dan prosedur deployment |
| [Verification](docs/verification.md) | Pemeriksaan infrastruktur, layanan, dan fungsi |

## Security

- Simpan kredensial menggunakan Ansible Vault.
- Jangan commit `vault.yml`, `production.ini`, private key, atau file yang berisi token.
- Pastikan permission file environment di server dibatasi.
- File `/etc/hermes/hermes.env` dikelola sebagai file milik `root` dengan permission `0600`.
- Jangan membagikan output terminal atau log sebelum memeriksa informasi sensitif.

## Scope and Limitations

Otomasi pada repository ini berfokus pada konfigurasi server dan deployment Hermes Agent.

Hal-hal berikut berada di luar cakupan playbook:

- Provisioning instance AWS EC2.
- Pembuatan dan konfigurasi akses SSH.
- Instalasi serta autentikasi Tailscale.
- Deployment dan konfigurasi 9Router.
- Pembuatan Telegram Bot dan konfigurasi integrasi Notion.

Komponen tersebut harus disiapkan secara terpisah sebelum atau selama konfigurasi layanan yang membutuhkannya.

## License

Tambahkan informasi lisensi repository di bagian ini apabila proyek telah menetapkan lisensi.
