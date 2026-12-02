# 🚀 WhatsApp Gateway Microservice (WAHA Edition)

Layanan **WhatsApp Gateway Microservice** berbasis **WAHA (WhatsApp HTTP API)** dengan engine **WEBJS (Chromium)** yang berjalan mandiri di dalam kontainer Docker. Microservice ini dirancang untuk diintegrasikan secara *decoupled* dengan aplikasi **Balmon-Fleet (Laravel)** melalui REST API HTTP yang stabil dan tahan terhadap pemblokiran protokol *handshake*.

---

## 📑 Daftar Isi
- [Fitur Utama](#-fitur-utama)
- [Struktur Direktori](#-struktur-direktori)
- [Prasyarat Sistem](#-prasyarat-sistem)
- [Command Instalasi Lengkap](#-command-instalasi-lengkap)
  - [1. Instalasi Docker & Docker Compose di Server (Ubuntu/Debian)](#1-instalasi-docker--docker-compose-di-server-ubuntudebian)
  - [2. Setup & Deploy WA Gateway Pertama Kali](#2-setup--deploy-wa-gateway-pertama-kali)
- [Dokumentasi API (WAHA)](#-dokumentasi-api-waha)
- [Integrasi Laravel (Balmon-Fleet)](#-integrasi-laravel-balmon-fleet)
- [Command Pemeliharaan Lengkap (Maintenance)](#-command-pemeliharaan-lengkap-maintenance)
  - [1. Pemeliharaan & Update Image WAHA](#1-pemeliharaan--update-image-waha)
  - [2. Backup & Restore Volume Sesi WhatsApp](#2-backup--restore-volume-sesi-whatsapp)
  - [3. Pembersihan Disk & Resource Server](#3-pembersihan-disk--resource-server)
  - [4. Pemeliharaan Log Server](#4-pemeliharaan-log-server)
- [Cheatsheet Operasional Ringkas](#-cheatsheet-operasional-ringkas)
- [Penanganan Masalah (Troubleshooting)](#-penanganan-masalah-troubleshooting)

---

## 🧰 Fitur Utama

- **Standalone Docker Service**: Berjalan terisolasi penuh pada port `3000` tanpa membebani lingkungan PHP/Laravel.
- **Browser-Grade Engine (`WEBJS`)**: Menggunakan peramban Chromium asli di dalam Docker sehingga stabil dan terhindar dari penolakan protokol WebSocket (`405 Connection Failure`).
- **Web Dashboard & Swagger UI**: Manajemen sesi, pemindaian QR Code berbasis gambar PNG tajam, serta pengujian endpoint langsung melalui browser di `http://localhost:3000/dashboard`.
- **Persistent Session**: Sesi login WhatsApp (`balmon-fleet`) tersimpan permanen di Docker Volume (`waha_sessions`) dan otomatis pulih saat kontainer di-*restart*.
- **Timezone Ready (`Asia/Jakarta`)**: Seluruh pencatatan log server disinkronkan dengan waktu lokal WIB.

---

## 📁 Struktur Direktori

```text
wa-gateway/
├── docker-compose.yml
├── .gitignore
└── README.md
```

---

## 🛠️ Prasyarat Sistem

- **OS Server**: Ubuntu 20.04 / 22.04 LTS, Debian 11/12, atau Windows (via WSL2 + Docker Desktop).
- **Minimum RAM**: 1.5 GB (Rekomendasi 2 GB+ karena menggunakan engine browser Chromium).
- **Disk Space Free**: 3 GB+.

---

## 📥 Command Instalasi Lengkap

### 1. Instalasi Docker & Docker Compose di Server (Ubuntu/Debian)

Jika Anda menyiapkan VPS/Server Linux baru yang belum memiliki Docker, jalankan baris perintah berikut di terminal SSH:

```bash
# Update repository package
sudo apt update && sudo apt upgrade -y

# Install dependensi dasar
sudo apt install -y curl apt-transport-https ca-certificates software-properties-common git

# Tambahkan GPG Key resmi Docker
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Tambahkan repository Docker ke APT source
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Update package list & install Docker Engine + Docker Compose Plugin
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Masukkan user saat ini ke group docker agar bisa menjalankan docker tanpa sudo
sudo usermod -aG docker $USER

# Aktifkan service Docker agar otomatis berjalan saat OS booting
sudo systemctl enable docker
sudo systemctl start docker

# Verifikasi versi instalasi
docker --version
docker compose version
```

> **Catatan:** Setelah menjalankan `usermod -aG docker $USER`, lakukan *re-login* SSH (`exit` lalu masuk kembali) agar izin grup ter-refresh.

---

### 2. Setup & Deploy WA Gateway Pertama Kali

1. **Pastikan isi `docker-compose.yml` sesuai konfigurasi berikut:**
   ```yaml
   services:
     waha:
       image: devlikeapro/waha:latest
       container_name: wa-gateway-standalone
       restart: unless-stopped
       ports:
         - "3000:3000"
       logging:
         driver: "json-file"
         options:
           max-size: "10m"
           max-file: "3"
       environment:
         - TZ=Asia/Jakarta
         - WHATSAPP_DEFAULT_ENGINE=WEBJS
         - WHATSAPP_RESTART_ALL_SESSIONS=True
         - WAHA_NO_API_KEY=True
         - WAHA_DASHBOARD_USERNAME=admin
         - WAHA_DASHBOARD_PASSWORD=admin123
       volumes:
         - waha_sessions:/app/.sessions

   volumes:
     waha_sessions:
       driver: local
   ```

2. **Jalankan kontainer di background:**
   ```bash
   docker compose up -d
   ```

3. **Tautkan Perangkat WhatsApp:**
   * Buka browser dan akses **`http://localhost:3000/dashboard`**.
   * Login menggunakan kredensial dashboard (`admin` / `admin123`).
   * Buat atau jalankan sesi bernama **`balmon-fleet`**.
   * Klik tombol **QR Code** (atau akses langsung `http://localhost:3000/api/balmon-fleet/auth/qr?format=image`), lalu pindai menggunakan aplikasi WhatsApp di HP (**Perangkat Tertaut** > **Tautkan Perangkat**).
   * Pastikan status sesi berubah menjadi hijau (**`WORKING`**).

---

## 📡 Dokumentasi API (WAHA)

### 1. Cek Status Sesi (`GET /api/sessions/{session}`)
Digunakan oleh Dashboard Admin Laravel untuk memantau kesehatan koneksi WhatsApp secara *real-time*.

* **URL**: `http://localhost:3000/api/sessions/balmon-fleet`
* **Method**: `GET`

#### Respon Berhasil (`200 OK` - Terhubung):
```json
{
  "name": "balmon-fleet",
  "status": "WORKING",
  "me": {
    "id": "6285169427857@c.us",
    "pushName": "Firdian-Test"
  }
}
```

---

### 2. Kirim Pesan Teks (`POST /api/sendText`)
Mengirim pesan teks WhatsApp ke satu nomor tujuan.

* **URL**: `http://localhost:3000/api/sendText`
* **Method**: `POST`
* **Headers**: `Content-Type: application/json`

#### Payload JSON:
```json
{
  "session": "balmon-fleet",
  "chatId": "6281234567890@c.us",
  "text": "Halo, ini pesan notifikasi otomatis dari Balmon-Fleet!"
}
```

> **Catatan Format `chatId`:** Nomor telepon wajib diawali kode negara tanpa tanda `+` (misal `628...`) dan diakhiri dengan `@c.us`.

---

## 🔗 Integrasi Laravel (Balmon-Fleet)

### 1. Konfigurasi `.env` Laravel
```env
WA_GATEWAY_HOST=http://localhost
WA_GATEWAY_PORT=3000
WA_GATEWAY_SESSION=balmon-fleet
```

### 2. Konfigurasi `config/services.php`
```php
'wa_gateway' => [
    'host'    => env('WA_GATEWAY_HOST', 'http://localhost'),
    'port'    => env('WA_GATEWAY_PORT', '3000'),
    'session' => env('WA_GATEWAY_SESSION', 'balmon-fleet'),
],
```

### 3. Contoh Pemanggilan di Controller Laravel
```php
use App\Services\WhatsAppService;

// Kirim ke satu nomor atau array nomor sekaligus
WhatsAppService::sendBulkMessage($approverPhones, $msgApprover);
```

---

## 🛠️ Command Pemeliharaan Lengkap (Maintenance)

### 1. Pemeliharaan & Update Image WAHA

Gunakan perintah berikut untuk memperbarui engine WAHA ke versi rilis terbaru tanpa menghapus sesi login:

```bash
# 1. Masuk ke direktori proyek
cd ~/wa-gateway

# 2. Unduh image WAHA terbaru
docker compose pull

# 3. Recreate & jalankan ulang kontainer dengan image baru
docker compose up -d

# 4. Pantau log pasca update
docker logs --tail 50 -f wa-gateway-standalone
```

---

### 2. Backup & Restore Volume Sesi WhatsApp

Untuk mengamankan sesi login `balmon-fleet` agar dapat dipindahkan ke server lain tanpa perlu memindai ulang QR Code:

#### Backup Sesi ke File Archive (`.tar.gz`):
```bash
# Buat direktori backup jika belum ada
mkdir -p ~/backups

# Export isi volume waha_sessions ke file kompresi tar.gz
docker run --rm \
  -v wa-gateway_waha_sessions:/volume \
  -v ~/backups:/backup \
  alpine tar czvf /backup/waha_session_backup_$(date +%Y%m%d_%H%M%S).tar.gz -C /volume .
```

#### Restore Sesi dari File Archive:
```bash
# 1. Hentikan kontainer gateway
docker compose down

# 2. Restore data dari file backup ke volume Docker
docker run --rm \
  -v wa-gateway_waha_sessions:/volume \
  -v ~/backups:/backup \
  alpine sh -c "rm -rf /volume/* && tar xzvf /backup/NAMA_FILE_BACKUP.tar.gz -C /volume"

# 3. Jalankan kembali kontainer gateway
docker compose up -d
```

---

### 3. Pembersihan Disk & Resource Server

Lakukan pembersihan secara berkala (misal 1 bulan sekali) agar kapasitas disk server tidak penuh oleh *image* lama yang tidak terpakai:

```bash
# Cek penggunaan disk oleh Docker
docker system df

# Hapus Docker Image lama/dangling
docker image prune -f

# Pembersihan menyeluruh (Container stopped, Network unused, Dangling images)
docker system prune -f
```

---

### 4. Pemeliharaan Log Server

Konfigurasi `json-file` dengan `max-size: "10m"` dan `max-file: "3"` pada `docker-compose.yml` otomatis membatasi ukuran log maksimal 30 MB. Jika ingin mengosongkan log secara manual sewaktu-waktu:

```bash
sudo truncate -s 0 $(docker inspect --format='{{.LogPath}}' wa-gateway-standalone)
```

---

## 📋 Cheatsheet Operasional Ringkas

| Kategori | Aksi | Perintah Terminal |
| :--- | :--- | :--- |
| **Lifecycle** | Start Service | `docker compose start` |
| | Stop Service | `docker compose stop` |
| | Restart Service | `docker compose restart` |
| | Hard Reset (Hapus Sesi & Scan Ulang) | `docker compose down -v && docker compose up -d` |
| **Monitoring** | Cek Status Kontainer | `docker ps` |
| | Cek Penggunaan CPU & RAM | `docker stats wa-gateway-standalone` |
| | Live Stream Logs | `docker logs -f wa-gateway-standalone` |
| | Cek 100 Baris Log Terakhir | `docker logs --tail 100 wa-gateway-standalone` |
| **Debugging** | Masuk Shell Kontainer | `docker exec -it wa-gateway-standalone sh` |
| | Cek File Sesi dalam Kontainer | `docker exec -it wa-gateway-standalone ls -la /app/.sessions` |

---

## ❓ Penanganan Masalah (Troubleshooting)

### 1. Status Sesi `STOPPED` atau `FAILED` Setelah Restart
* **Penyebab**: Sesi dikeluarkan (*logout*) dari aplikasi WhatsApp di HP atau browser Chromium di dalam kontainer mengalami *crash*.
* **Solusi**: Buka `http://localhost:3000/dashboard`, klik **Restart/Start** pada sesi `balmon-fleet`, lalu pindai ulang QR Code jika diminta.

### 2. QR Code Tidak Terbaca di Terminal Log
* **Penyebab**: Tampilan QR ASCII di terminal sering terpotong oleh lebar jendela konsol.
* **Solusi**: Jangan memindai QR dari terminal. Selalu gunakan QR Code versi gambar PNG melalui dashboard `http://localhost:3000/dashboard` atau buka langsung `http://localhost:3000/api/balmon-fleet/auth/qr?format=image` di browser.

### 3. Dashboard Laravel Menampilkan `Container Docker WA Gateway mati`
* **Penyebab**: Kontainer berhenti berjalan atau port `3000` tidak aktif.
* **Solusi**: Jalankan `docker ps` untuk memeriksa status kontainer. Jika mati, jalankan `docker compose up -d` di folder `wa-gateway`.

### 4. Port `3000` Bentrok / Already in Use
* **Penyebab**: Ada layanan lain di server yang sudah menggunakan port `3000`.
* **Solusi**: Ubah pemetaan port pada `docker-compose.yml` (misal `"3001:3000"`), sesuaikan `WA_GATEWAY_PORT=3001` di `.env` Laravel, lalu jalankan `docker compose up -d`.