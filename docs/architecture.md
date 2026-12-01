# System Architecture

## 1. Overview

Learning Agent merupakan proyek deployment infrastruktur personal AI Agent berbasis Hermes Agent pada lingkungan cloud. Sistem menggunakan Ansible sebagai Infrastructure as Code (IaC) untuk mengotomatisasi konfigurasi server dan deployment layanan Hermes Agent pada instance AWS EC2 berbasis ARM64.

Arsitektur memisahkan proses provisioning infrastruktur cloud, konfigurasi server, dan pengoperasian layanan AI Agent. Instance EC2 disediakan secara terpisah, sedangkan Ansible bertanggung jawab terhadap konfigurasi sistem operasi, instalasi Hermes Agent, pengelolaan environment, dan konfigurasi layanan systemd.

## 2. Architecture Diagram

```text
                  Administrator
                        |
                        | SSH
                        v
                Ansible Control Node
                        |
                        | Ansible Playbook
                        v
              AWS EC2 - Ubuntu ARM64
              +-------------------------+
              |                         |
              |     System Layer        |
              |                         |
              |  Base Packages          |
              |  Swap Configuration    |
              |                         |
              +-------------------------+
              |                         |
              |     Application Layer   |
              |                         |
              |  Hermes Agent           |
              |  Hermes Runtime         |
              |  Hermes Gateway         |
              |                         |
              +-------------------------+
              |                         |
              |     Integration Layer   |
              |                         |
              |  9Router                |
              |  Telegram               |
              |  Notion                 |
              |  Tailscale              |
              |                         |
              +-------------------------+
```

## 3. Infrastructure Components

### 3.1 Ansible Control Node

Ansible Control Node merupakan mesin administrator yang digunakan untuk menjalankan playbook. Komponen ini bertanggung jawab menghubungkan diri ke instance EC2 melalui SSH dan menerapkan konfigurasi secara otomatis.

Repository menyediakan inventory, variabel konfigurasi, Ansible roles, template systemd, dan playbook utama.

### 3.2 Cloud Infrastructure

Infrastruktur cloud menggunakan AWS EC2 dengan sistem operasi Ubuntu dan arsitektur prosesor ARM64.

Instance EC2 disediakan secara manual sebelum proses deployment. Ansible tidak bertanggung jawab terhadap pembuatan instance, konfigurasi jaringan AWS, maupun pengelolaan siklus hidup instance.

### 3.3 Configuration Management

Ansible mengelola konfigurasi server melalui dua role utama:

- **Common:** memperbarui package cache, memasang paket dasar, dan mengatur konfigurasi swap.
- **Hermes:** memasang Hermes Agent, memverifikasi instalasi, membuat file environment, serta menyiapkan dan mengaktifkan layanan systemd.

Playbook utama `ansible/site.yml` menjalankan kedua role tersebut secara berurutan pada host dalam grup `agent_server`.

### 3.4 Hermes Agent

Hermes Agent merupakan komponen utama aplikasi yang menyediakan kemampuan AI Agent dan integrasi dengan layanan eksternal.

Deployment mengelola dua layanan systemd:

- `hermes.service`: menjalankan Hermes runtime pada alamat IP interface Tailscale dengan port 9119.
- `hermes-gateway.service`: menjalankan Hermes Gateway sebagai layanan terpisah.

Kedua layanan dikonfigurasi agar berjalan otomatis saat sistem melakukan boot dan memiliki kebijakan restart ketika proses mengalami kegagalan.

## 4. External Integrations

Sistem memanfaatkan beberapa layanan eksternal untuk mendukung operasional AI Agent.

| Komponen | Fungsi |
|---|---|
| Tailscale | Menyediakan interface jaringan privat untuk akses Hermes |
| 9Router | Menyediakan gateway dan routing koneksi model AI |
| Telegram | Menyediakan antarmuka interaksi pengguna |
| Notion | Mendukung integrasi pengelolaan dan akses pengetahuan |

Tailscale, 9Router, pembuatan bot Telegram, serta penyediaan integrasi Notion merupakan bagian dari konfigurasi eksternal yang tidak dipasang oleh playbook Ansible saat ini.

Kredensial layanan disimpan menggunakan Ansible Vault dan diberikan kepada layanan Hermes melalui file environment `/etc/hermes/hermes.env`.

## 5. Deployment Workflow

Proses deployment mengikuti tahapan berikut:

1. Menyediakan instance AWS EC2.
2. Menyiapkan akses SSH dan konektivitas Tailscale.
3. Menyiapkan konfigurasi inventory dan Ansible Vault.
4. Menjalankan playbook Ansible.
5. Memverifikasi instalasi Hermes Agent.
6. Memastikan layanan systemd aktif.
7. Melakukan pengujian integrasi dan fungsi AI Agent.

## 6. Automation Scope

Batas tanggung jawab otomasi dalam proyek ini dirangkum sebagai berikut.

| Aktivitas | Metode |
|---|---|
| Provisioning instance EC2 | Manual |
| Konfigurasi akses SSH | Manual |
| Instalasi dan autentikasi Tailscale | Manual |
| Instalasi paket dasar | Ansible |
| Konfigurasi swap | Ansible |
| Instalasi Hermes Agent | Ansible |
| Pembuatan environment file | Ansible |
| Konfigurasi systemd | Ansible |
| Instalasi dan konfigurasi 9Router | Di luar playbook |
| Konfigurasi Telegram dan Notion | Konfigurasi layanan eksternal dan Hermes |

Pemisahan tersebut membatasi ruang lingkup otomasi pada provisioning perangkat lunak dan konfigurasi server, bukan keseluruhan penyediaan infrastruktur cloud dan layanan pihak ketiga.

## 7. Security Considerations

Pengelolaan kredensial menggunakan Ansible Vault untuk mengenkripsi variabel sensitif seperti Telegram Bot Token dan kredensial dashboard.

File environment Hermes ditempatkan pada `/etc/hermes/hermes.env` dengan kepemilikan root dan permission `0600`. Dengan demikian, akses terhadap kredensial dibatasi pada akun dengan hak akses yang sesuai.

Inventory aktual, private key SSH, password Vault, dan file Vault tidak disertakan dalam repository publik.
