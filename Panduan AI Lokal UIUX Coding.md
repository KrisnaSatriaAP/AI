# Panduan Instalasi Open-Source AI untuk UI/UX dan Coding

**Laptop Dell – NVIDIA GeForce RTX 4060 8 GB – Ubuntu 26.04 LTS**

> Catatan dari panduan yang diperiksa penyusunnya terhadap dokumentasi per 13 Desember 2026. Instalasi belum diuji langsung di perangkat, jadi jalankan bertahap. Lihat [Sumber](#sumber).

## 1. Spesifikasi dan konfigurasi yang direkomendasikan

| Komponen | Minimum | Direkomendasikan |
|---|---|---|
| Laptop | Dell RTX 4060 | Dell RTX 4060 |
| GPU | RTX 4060 8 GB | RTX 4060 8 GB |
| CPU | Intel Core i5 / Ryzen 5 | Intel Core i7 / Ryzen 7 |
| RAM | 16 GB | 32 GB atau 64 GB |
| SSD | 512 GB | 1–2 TB |
| Ruang SSD kosong | 60 GB | 150 GB atau lebih |
| OS | Ubuntu 26.04 LTS | Ubuntu 26.04 LTS |
| Arsitektur | AMD64/x86-64 | AMD64/x86-64 |
| AI inference | Ollama | Ollama native |
| Model AI utama | Qwen3.5 4B | Qwen3.5 4B dan 9B |
| Context awal | 4096 token | 8192 token, jika stabil |

### 1.1. Perbedaan konfigurasi GB10 dan RTX 4060

| Parameter | NVIDIA GB10 | Dell RTX 4060 |
|---|---|---|
| Arsitektur CPU | ARM64 | AMD64 |
| Memori GPU | 128 GB unified memory | 8 GB VRAM diskret |
| Model utama | Qwen3.6 35B | Qwen3.5 4B |
| Model alternatif | 70B terkuantisasi | Qwen3.5 9B |
| Context awal | 65.536 token | 4096–8192 token |
| AI image generation | Relatif leluasa | Perlu optimasi VRAM |
| Coding agent | Project kompleks | Project kecil–menengah, bertahap |
| AI inference paralel | Memungkinkan | Sebaiknya satu request |
| Penpot | Docker | Docker |
| OpenCode | Native | Native |
| Playwright | Native | Native |

Jangan menggunakan konfigurasi Ollama 65.536 token dari panduan GB10 secara langsung. Dokumentasi Ollama menetapkan konteks default 4096 token untuk GPU di bawah 24 GiB, walaupun pekerjaan coding agent idealnya membutuhkan konteks jauh lebih panjang. Pada laptop ini, pekerjaan harus dibagi menjadi tahapan kecil untuk mengatasi keterbatasan tersebut. Ollama

## 2. Arsitektur sistem

```mermaid
flowchart TD
  L["Laptop Dell RTX 4060<br>Ubuntu 26.04 LTS"] --> W[Open WebUI] & P[Penpot] & V[VSCodium]
  P --> M[Penpot MCP] --> O[OpenCode]
  W & O --> OL[Ollama]
  OL --> Q4[Qwen 4B] & Q9[Qwen 9B] & C[Coder 7B]
  Q4 & Q9 & C --> G["NVIDIA RTX 4060 8 GB<br>Local AI Inference"]
```

**Application development stack:** React + TypeScript → Vite + Tailwind → FastAPI → SQLite → Playwright → Playwright MCP → OpenCode

### 2.1. Tool yang akan diinstal

| Tool | Fungsi | Prioritas |
|---|---|---|
| NVIDIA Driver | Akses GPU | Wajib |
| Docker Engine | Container infrastructure | Wajib |
| Docker Compose | Manajemen container | Wajib |
| Ollama | Menjalankan LLM lokal | Wajib |
| Qwen3.5 4B | UI/UX, coding, vision, tool calling | Wajib |
| Qwen3.5 9B | Reasoning dan coding alternatif | Opsional |
| Qwen2.5-Coder 7B | Code generation | Opsional |
| Penpot | UI/UX design dan prototyping | Wajib |
| Penpot MCP | Integrasi AI dengan desain | Wajib |
| OpenCode | Agentic coding | Wajib |
| Open WebUI | UX research dan PRD | Direkomendasikan |
| VSCodium | Source code editor | Direkomendasikan |
| Node.js | JavaScript runtime | Wajib |
| React + Vite | Frontend development | Wajib |
| Tailwind CSS | Styling dan design system | Direkomendasikan |
| shadcn/ui | Reusable UI components | Opsional |
| Python + FastAPI | Backend development | Direkomendasikan |
| SQLite | Database | Direkomendasikan |
| Playwright | Automated browser testing | Direkomendasikan |
| Playwright MCP | AI-assisted testing | Direkomendasikan |
| Aider | Alternatif coding agent | Opsional |
| ComfyUI | AI image generation | Opsional |
| BGE-M3 | RAG embedding | Opsional |
| Git | Version control | Wajib |

## 3. Persiapan Ubuntu 26.04

### 3.1. Memeriksa hardware

Buka terminal:

```bash
cat /etc/os-release
uname -m
lscpu
free -h
lsblk
df -h
lspci | grep -Ei 'vga|3d|display'
nvidia-smi
```

Arsitektur yang diharapkan:

```text
x86_64
```

Periksa GPU secara spesifik:

```bash
nvidia-smi \
    --query-gpu=name,memory.total,memory.used,driver_version \
    --format=csv
```

Contoh hasil yang diharapkan:

```text
NVIDIA GeForce RTX 4060 Laptop GPU, 8188 MiB, ...
```

Angka aktual dapat sedikit berbeda.

### 3.2. Update Ubuntu

```bash
sudo apt update
sudo apt upgrade
```

### 3.3. Instalasi paket dasar

```bash
sudo apt install -y \
    curl \
    wget \
    git \
    jq \
    unzip \
    zip \
    xz-utils \
    zstd \
    build-essential \
    ca-certificates \
    gnupg \
    software-properties-common \
    python3 \
    python3-pip \
    python3-venv \
    python3-dev \
    sqlite3 \
    openssl \
    htop \
    nvtop \
    tmux \
    tree \
    ripgrep \
    fd-find \
    nano \
    vim \
    pciutils \
    ubuntu-drivers-common
```

Verifikasi:

```bash
python3 --version
git --version
curl --version
sqlite3 --version
```

### 3.4. Membuat struktur direktori

```bash
sudo mkdir -p /srv/ai/{models,penpot,open-webui,comfyui,backup,scripts}
sudo chown "$USER":"$(id -gn)" \
    /srv/ai/penpot \
    /srv/ai/open-webui \
    /srv/ai/comfyui \
    /srv/ai/backup \
    /srv/ai/scripts
mkdir -p ~/projects/uiux-ai
mkdir -p ~/tools
tree -L 2 /srv/ai
```

Struktur direktori:

```bash
/srv/ai/
├── backup/
├── comfyui/
├── models/
├── open-webui/
├── penpot/
└── scripts/
~/projects/
└── uiux-ai/
~/tools/
```

## 4. Instalasi NVIDIA Driver RTX 4060

Jika nvidia-smi sudah berjalan, tidak perlu menginstal ulang driver.

Untuk laptop Dell, gunakan driver yang direkomendasikan oleh Ubuntu. Tidak perlu menggunakan paket driver khusus DGX Spark atau GB10.

### 4.1. Deteksi driver

```bash
sudo ubuntu-drivers devices
```

### 4.2. Instalasi driver yang direkomendasikan

```bash
sudo ubuntu-drivers install
```

Reboot setelah instalasi selesai:

```bash
sudo reboot
```

Setelah reboot:

```bash
nvidia-smi
```

Metode ubuntu-drivers merupakan metode instalasi yang direkomendasikan Canonical. Jika Secure Boot aktif, ikuti proses pendaftaran MOK apabila diminta saat instalasi atau reboot. Ubuntu

### 4.3. Optimasi laptop dengan hybrid graphics

Sebagian laptop Dell menggunakan Intel atau AMD integrated graphics bersama GPU NVIDIA.

Periksa:

```bash
lspci | grep -Ei 'vga|3d|display'
```

Jika laptop menggunakan NVIDIA PRIME:

```bash
sudo apt install -y nvidia-prime
prime-select query
```

Jika didukung, mode on-demand dapat dipertimbangkan:

```bash
sudo prime-select on-demand
```

Kemudian reboot:

```bash
sudo reboot
```

Mode ini memungkinkan desktop menggunakan integrated graphics sementara RTX 4060 digunakan untuk pekerjaan AI, tergantung konfigurasi hardware dan display laptop.

Keuntungannya adalah lebih banyak VRAM dapat tersedia untuk Ollama.

Tidak perlu mengganti mode PRIME apabila konfigurasi GPU saat ini sudah bekerja dengan baik.

### 4.4. Monitoring GPU

```bash
nvtop
```

Alternatif:

```bash
watch -n 1 nvidia-smi
```

Periksa VRAM yang digunakan ketika browser dan desktop aktif:

```bash
nvidia-smi \
    --query-gpu=memory.total,memory.used,memory.free \
    --format=csv
```

### 4.5. Optimasi daya laptop

Sebaiknya laptop terhubung ke adaptor listrik selama menjalankan AI.

Periksa profil daya jika powerprofilesctl tersedia:

powerprofilesctl list

Aktifkan profil performance apabila didukung:

```bash
powerprofilesctl set performance
```

Untuk penggunaan normal:

```bash
powerprofilesctl set balanced
```

Perhatikan suhu CPU dan GPU. Kemampuan RTX 4060 Laptop GPU juga bergantung pada batas daya, sistem pendingin, dan konfigurasi BIOS masing-masing model Dell.

## 5. Instalasi Docker Engine dan Docker Compose

Docker digunakan untuk menjalankan Penpot dan Open WebUI. Ollama akan dijalankan secara native agar akses GPU lebih sederhana.

Docker Engine secara resmi mendukung Ubuntu 26.04 LTS. Docker Documentation

### 5.1. Memeriksa instalasi Docker

```bash
docker --version
docker compose version
```

Jika keduanya sudah berjalan, melewati tahap instalasi Docker.

### 5.2. Menambahkan repository Docker

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL \
    https://download.docker.com/linux/ubuntu/gpg \
    -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

Tambahkan repository:

```bash
sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: resolute
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

### 5.3. Instalasi Docker

```bash
sudo apt update
sudo apt install -y \
    docker-ce \
    docker-ce-cli \
    containerd.io \
    docker-buildx-plugin \
    docker-compose-plugin
```

Aktifkan service:

```bash
sudo systemctl enable --now docker
```

Tambahkan user ke grup Docker:

```bash
sudo usermod -aG docker "$USER"
```

Login ulang atau jalankan:

```text
newgrp docker
```

Catatan keamanan: anggota grup Docker mempunyai hak akses yang secara praktis setara dengan root.

### 5.4. Pengujian Docker

```bash
docker run --rm hello-world
docker version
docker compose version
docker info
```

Dokumentasi: Docker Engine Installation for Ubuntu.

## 6. Instalasi NVIDIA Container Toolkit (Opsional)

NVIDIA Container Toolkit hanya diperlukan apabila ingin menjalankan aplikasi GPU di dalam Docker, misalnya ComfyUI atau Ollama versi container.

Untuk instalasi utama panduan ini, tahap tersebut boleh dilewati.

### 6.1. Menambahkan repository NVIDIA

```bash
curl -fsSL \
    https://nvidia.github.io/libnvidia-container/gpgkey \
    | sudo gpg --dearmor --yes \
    -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
curl -fsSL \
    https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-
container-toolkit.list \
    | sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-
container-toolkit-keyring.gpg] https://#g' \
    | sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
```

### 6.2. Instalasi Toolkit

```bash
sudo apt update
sudo apt install -y nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

### 6.3. Pengujian

```bash
docker run --rm --gpus all ubuntu:26.04 nvidia-smi
```

Jika berhasil, informasi RTX 4060 akan muncul dari dalam container.

## 7. Instalasi Ollama Native

Ollama merupakan mesin inferensi AI lokal yang akan digunakan oleh Open WebUI, OpenCode, dan berbagai coding assistant.

Tidak perlu menginstal CUDA Toolkit secara manual hanya untuk menjalankan Ollama, selama driver NVIDIA yang kompatibel sudah berfungsi.

### 7.1. Download dan instalasi

```bash
cd /tmp
curl -fsSL https://ollama.com/install.sh \
    -o ollama-install.sh
```

Periksa installer:

```bash
less ollama-install.sh
```

Jalankan:

```bash
sh ollama-install.sh
```

Aktifkan service:

```bash
sudo systemctl enable --now ollama
```

Verifikasi:

```bash
ollama --version
systemctl status ollama --no-pager
curl -s http://127.0.0.1:11434/api/version | jq
```

### 7.2. Menyiapkan direktori model

Untuk instalasi baru:

```bash
sudo mkdir -p /srv/ai/models/ollama
sudo chown -R ollama:ollama /srv/ai/models/ollama
sudo chmod 750 /srv/ai/models/ollama
```

Apabila sebelumnya sudah memiliki model Ollama, jangan mengganti lokasi penyimpanan sebelum melakukan migrasi model lama.

Periksa:

```bash
ollama list
sudo systemctl cat ollama
```

### 7.3. Optimasi Ollama untuk RTX 4060 8 GB

Buat konfigurasi systemd:

```bash
sudo mkdir -p /etc/systemd/system/ollama.service.d
sudo tee /etc/systemd/system/ollama.service.d/10-rtx4060.conf \
    > /dev/null <<'EOF'
[Service]
Environment="OLLAMA_HOST=127.0.0.1:11434"
Environment="OLLAMA_MODELS=/srv/ai/models/ollama"
Environment="OLLAMA_CONTEXT_LENGTH=8192"
Environment="OLLAMA_NUM_PARALLEL=1"
Environment="OLLAMA_MAX_LOADED_MODELS=1"
Environment="OLLAMA_KEEP_ALIVE=5m"
Environment="OLLAMA_FLASH_ATTENTION=1"
Environment="OLLAMA_KV_CACHE_TYPE=q8_0"
Environment="OLLAMA_NO_CLOUD=1"
EOF
```

Jika terdapat konfigurasi Ollama sebelumnya, periksa agar tidak ada parameter yang bertentangan.

Aktifkan:

```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

Verifikasi:

```bash
sudo systemctl show ollama --property=Environment
```

### Penjelasan konfigurasi

| Parameter | Fungsi |
|---|---|
| OLLAMA_HOST | Membatasi API ke localhost |
| OLLAMA_MODELS | Direktori penyimpanan model |
| OLLAMA_CONTEXT_LENGTH=8192 | Context awal untuk coding |
| OLLAMA_NUM_PARALLEL=1 | Satu inferensi pada satu waktu |
| OLLAMA_MAX_LOADED_MODELS=1 | Satu model aktif |
| OLLAMA_KEEP_ALIVE=5m | Model dilepas setelah lima menit tidak digunakan |
| OLLAMA_FLASH_ATTENTION=1 | Mengoptimalkan operasi attention jika didukung |
| OLLAMA_KV_CACHE_TYPE=q8_0 | Menghemat memori KV cache |
| OLLAMA_NO_CLOUD=1 | Menonaktifkan fitur cloud Ollama |

Kuantisasi KV cache q8_0 dapat mengurangi kebutuhan memori KV cache menjadi sekitar setengah dari f16, dengan potensi penurunan presisi kecil. Penghematan total VRAM tidak selalu sebesar 50%, karena bobot model dan buffer runtime tetap membutuhkan memori. Ollama

Jika konfigurasi tersebut terlalu berat, turunkan:

```ini
Environment="OLLAMA_CONTEXT_LENGTH=4096"
```

Kemudian restart Ollama.

## 8. Instalasi Model AI untuk UI/UX dan Coding

### 8.1. Rekomendasi model Ollama untuk RTX 4060

| Model | Ukuran download | Kegunaan | Rekomendasi |
|---|---|---|---|
| qwen3.5:2b | 2,7–3,1 GB | Chat dan eksperimen ringan | Alternatif |
| qwen3.5:4b | 3,3–4 GB | UI/UX, vision, coding, MCP | Utama |
| qwen3.5:9b | 6,6–7,6 GB | Reasoning, coding, vision | Eksperimen |
| qwen2.5-coder:1.5b | 986 MB | Code autocomplete | Sangat ringan |
| qwen2.5-coder:3b | 1,9 GB | Coding sederhana | Ringan |
| qwen2.5-coder:7b | 4,7 GB | Code generation, debugging | Direkomendasikan |
| bge-m3 | Sekitar 1,2 GB | Embedding RAG multilingual | Opsional |

Ukuran model Qwen di atas diperiksa melalui katalog resmi Ollama. Ukuran download bukan total kebutuhan VRAM saat model berjalan. Ollama

### 8.2. Download model utama

```bash
ollama pull qwen3.5:4b
```

Model ini menjadi pilihan utama karena mendukung pekerjaan teks dan visual, dengan ukuran yang masih memberikan ruang untuk konteks, tool calling, dan penggunaan desktop.

```bash
ollama run qwen3.5:4b
```

Contoh prompt:

```text
Act as a senior UI/UX designer.
Design a responsive dashboard for a university
IT Helpdesk application.
Explain the layout, navigation, colors,
typography, spacing and accessibility.
```

Keluar:

```text
/bye
```

### 8.3. Download model coding

```bash
ollama pull qwen2.5-coder:7b
ollama run qwen2.5-coder:7b
```

Prompt:

```text
Create a responsive React TypeScript dashboard
using Tailwind CSS.

Use reusable components, accessible semantic HTML
and responsive layouts.
```

### 8.4. Download model autocomplete

Untuk coding assistant dalam editor:

```bash
ollama pull qwen2.5-coder:1.5b
```

Model kecil ini berguna untuk melengkapi source code tanpa membebani GPU secara berlebihan.

### 8.5. Download model reasoning alternatif

```bash
ollama pull qwen3.5:9b
```

Jangan menjadikan model 9B sebagai model default sebelum pengujian. Model ini cukup dekat dengan batas kapasitas VRAM RTX 4060 sehingga sebagian layer mungkin perlu dijalankan menggunakan CPU dan RAM.

### 8.6. Download embedding model untuk RAG

```bash
ollama pull bge-m3
```

Model ini dapat digunakan untuk membuat RAG dari dokumentasi React, FastAPI, buku UI/ UX, design guidelines, dan dokumentasi proyek.

### 8.7. Memeriksa kemampuan model

```bash
ollama show qwen3.5:4b
```

Melalui API:

```bash
curl -s http://127.0.0.1:11434/api/show \
    -H "Content-Type: application/json" \
    -d '{"model":"qwen3.5:4b"}' \
    | jq '{capabilities,details}'
```

Perhatikan kemampuan:

```text
completion
vision
tools
thinking
```

Kemampuan tools penting untuk menjalankan MCP melalui coding agent. Kemampuan vision penting untuk menganalisis desain dan screenshot.

### 8.8. Pengujian tool calling

Sebelum memasang MCP, pastikan model dapat menghasilkan pemanggilan tool.

```bash
curl -s http://127.0.0.1:11434/api/chat \
    -H "Content-Type: application/json" \
    -d '{
      "model": "qwen3.5:4b",
      "stream": false,
      "messages": [
        {
          "role": "user",
          "content": "Use get_design_color to retrieve the primary color."
        }
      ],
      "tools": [
        {
          "type": "function",
          "function": {
            "name": "get_design_color",
            "description": "Get the design system primary color",
            "parameters": {
              "type": "object",
              "properties": {}
            }
          }
        }
      ]
    }' | jq '.message'
```

Hasil yang diharapkan adalah adanya:

```text
tool_calls
```

Pengujian ini hanya memeriksa apakah model dapat meminta pemanggilan fungsi, bukan menjalankan fungsi tersebut.

### 8.9. Benchmark performa model

```bash
curl -s http://127.0.0.1:11434/api/generate \
    -H "Content-Type: application/json" \
    -d '{
      "model": "qwen3.5:4b",
      "prompt": "Explain responsive web design in 150 words.",
      "stream": false,
      "options": {
        "num_ctx": 8192,
        "num_predict": 512
      }
    }' | jq '{
      response,
      eval_count,
      tokens_per_second:
        (if .eval_duration > 0
         then .eval_count / (.eval_duration / 1000000000)
         else null end)
    }'
```

Periksa penggunaan GPU:

```bash
ollama ps
```

Contoh hasil ideal:

```text
NAME PROCESSOR CONTEXT
qwen3.5:4b 100% GPU 8192
```

Jika sebagian model menggunakan CPU, inferensi masih dapat berjalan, tetapi biasanya lebih lambat.

### 8.10. Rekomendasi context length

| Model | Context awal | Context eksperimen |
|---|---|---|
| Qwen3.5 2B | 8192 | 16384–32768 |
| Qwen3.5 4B | 8192 | 16384–32768 |
| Qwen3.5 9B | 4096 | 8192–16384 |
| Qwen2.5-Coder 7B | 4096 | 8192–16384 |
| Qwen2.5-Coder 1.5B | 4096 | 8192–16384 |

Angka tersebut merupakan target eksperimen, bukan jaminan seluruh model akan berjalan di GPU.

Dokumentasi Ollama menyarankan konteks setidaknya sekitar 64.000 token untuk coding agent. Karena laptop memiliki keterbatasan VRAM, gunakan pendekatan satu komponen, satu file, atau satu pekerjaan pada setiap sesi AI. Ollama

### 8.11. Melepaskan model dari GPU

```bash
ollama stop qwen3.5:4b
ollama stop qwen3.5:9b
```

Periksa:

```bash
ollama ps
nvidia-smi
```

Dokumentasi dan download: Ollama.

## 9. Instalasi Open WebUI

Open WebUI digunakan sebagai antarmuka AI untuk riset UI/UX, brainstorming, analisis screenshot, penyusunan dokumentasi, dan RAG.

Open WebUI dapat berjalan menggunakan CPU, sedangkan inferensi model tetap dilakukan oleh Ollama melalui GPU. Dengan demikian, tidak perlu mengalokasikan GPU tambahan kepada container Open WebUI.

### 9.1. Menyiapkan konfigurasi

```bash
cd /srv/ai/open-webui
```

Buat secret key:

```bash
umask 077
printf 'WEBUI_SECRET_KEY=%s\n' \
    "$(openssl rand -hex 32)" > .env
```

### 9.2. Membuat Docker Compose

```bash
cat > docker-compose.yaml <<'EOF'
services:
  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: uiux-open-webui
    network_mode: host
    environment:
      OLLAMA_BASE_URL: http://127.0.0.1:11434
      WEBUI_AUTH: "True"
      WEBUI_SECRET_KEY: ${WEBUI_SECRET_KEY}
      HOST: "127.0.0.1"
      PORT: "8080"
    volumes:
      - open-webui-data:/app/backend/data
    restart: unless-stopped
volumes:
  open-webui-data:
EOF
```

Image main dapat berubah. Untuk lingkungan workshop atau production, gunakan tag rilis yang sudah diuji.

### 9.3. Menjalankan Open WebUI

```bash
docker compose config --quiet
docker compose pull
docker compose up -d
```

Verifikasi:

```bash
docker compose ps
docker compose logs --tail=50
curl -I http://127.0.0.1:8080
```

Buka browser:

```text
http://localhost:8080
```

Buat akun administrator pertama dan pilih model:

```text
qwen3.5:4b
```

### 9.4. Praktik UX Research

Masukkan prompt:

```text
Act as a senior UX researcher.
Design an IT Helpdesk application for a university.
Produce:
1. User personas
2. User journey map
3. Pain points
4. User stories
5. Functional requirements
6. Information architecture
7. User flows
8. Accessibility requirements
9. Product Requirements Document (PRD)
Separate assumptions from validated facts.
```

### 9.5. Analisis screenshot UI/UX

Upload screenshot desain ke Open WebUI dan gunakan model Qwen3.5.

Contoh prompt:

```text
Analyze the attached UI screenshot.
Evaluate:
- Visual hierarchy
- Color consistency
- Typography
- Information density
- Navigation
- Accessibility
- Responsive design
- Usability
Provide five actionable improvements.
```

Gunakan screenshot berukuran wajar. Gambar beresolusi tinggi dapat meningkatkan kebutuhan memori dan konteks.

Open WebUI memiliki lisensi dengan pembatasan terkait branding pada versi modern. Periksa lisensinya apabila dibutuhkan stack yang sepenuhnya mengikuti definisi open source OSI.

Dokumentasi: Open WebUI Quick Start.

## 10. Instalasi Penpot – Open-Source UI/UX Design

Penpot adalah platform UI/UX design yang dapat dijalankan secara lokal dan mendukung integrasi AI melalui MCP.

Kemampuan utamanya meliputi wireframe, prototyping, reusable component, design token, design system, Flexbox, Grid, SVG, dan developer inspection.

### 10.1. Download Docker Compose resmi

```bash
cd /srv/ai/penpot
umask 077
curl -fL \
    https://raw.githubusercontent.com/penpot/penpot/main/docker/images/docker-compose.yaml \
    -o docker-compose.yaml
chmod 600 docker-compose.yaml
ls -lh docker-compose.yaml
```

Buat backup:

```bash
cp docker-compose.yaml docker-compose.yaml.original
```

Periksa konfigurasi:

```bash
grep -n 'image:' docker-compose.yaml
grep -n 'enable-mcp' docker-compose.yaml
grep -n 'PENPOT_VERSION' docker-compose.yaml
```

Docker Compose resmi yang diperiksa sudah menyertakan service MCP dan flag enable-mcp.

### 10.2. Konfigurasi otomatis Penpot

Script berikut digunakan untuk instalasi baru, sebelum database PostgreSQL Penpot dibuat.

```bash
cd /srv/ai/penpot
umask 077
python3 - <<'PY'
from pathlib import Path
import secrets
p = Path("docker-compose.yaml")
if not p.is_file():
    raise SystemExit("ERROR: docker-compose.yaml not found")
s = p.read_text()
secret = secrets.token_urlsafe(64)
dbpass = secrets.token_hex(32)
changes = {
    "PENPOT_SECRET_KEY: change-this-insecure-key":
        f"PENPOT_SECRET_KEY: {secret}",
    "PENPOT_DATABASE_PASSWORD: penpot":
        f"PENPOT_DATABASE_PASSWORD: {dbpass}",
    "POSTGRES_PASSWORD=penpot":
        f"POSTGRES_PASSWORD={dbpass}",
    "- 9001:8080":
        '- "127.0.0.1:9001:8080"',
    '"8025:8025"':
        '"127.0.0.1:8025:8025"',
    'PENPOT_TELEMETRY_ENABLED: "true"':
        'PENPOT_TELEMETRY_ENABLED: "false"',
}
for old in changes:
    if old not in s:
        raise SystemExit(
            f"ERROR: Template changed or already configured: {old}"
        )
for old, new in changes.items():
    s = s.replace(old, new)
p.write_text(s)
p.chmod(0o600)
print("Penpot configuration completed.")
PY
```

Script tersebut menghasilkan secret key acak, password database acak, dan membatasi akses Penpot serta Mailpit ke localhost.

Jangan menjalankannya untuk mengganti password instalasi Penpot yang sudah mempunyai database.

### 10.3. Memastikan MCP aktif

```bash
grep -n 'PENPOT_FLAGS' docker-compose.yaml
```

Pastikan terdapat:

```text
enable-mcp
```

Contoh konfigurasi:

```text
x-flags: &penpot-flags
  PENPOT_FLAGS: disable-email-verification enable-smtp enable-prepl-server
disable-secure-session-cookies enable-mcp
```

Konfigurasi public URI:

```text
x-uri: &penpot-public-uri
  PENPOT_PUBLIC_URI: http://localhost:9001
```

Pengaturan HTTP tersebut sesuai untuk lab lokal. Untuk akses publik, gunakan HTTPS dan konfigurasi keamanan yang sesuai.

### 10.4. Menjalankan Penpot

```bash
docker compose -p penpot config --quiet
docker compose -p penpot pull
docker compose -p penpot up -d
```

Periksa service:

```bash
docker compose -p penpot ps
```

Periksa log:

```bash
docker compose -p penpot logs \
    --tail=100 penpot-backend

docker compose -p penpot logs \
    --tail=100 penpot-mcp
```

### 10.5. Create Login Penpot

```bash
docker compose -p penpot exec penpot-backend \
    python3 manage.py create-profile \
    -n "Administrator" \
    -e admin@example.com \
    -p 'GANTI-DENGAN-PASSWORD-KUAT' \
    --skip-tutorial \
    --skip-walkthrough
```

### 10.6. Login Penpot

Buka:

```text
http://localhost:9001
```

Buat akun, kemudian buat project dan file desain:

```text
Project : AI University Helpdesk
File : Helpdesk UI Design
```

Jika registrasi tidak tersedia:

```bash
docker compose -p penpot exec \
    penpot-backend \
    python3 manage.py create-profile
```

Ikuti proses pembuatan akun.

### 10.7. Monitoring penggunaan RAM

```bash
docker stats --no-stream
free -h
```

Jika laptop hanya memiliki RAM 16 GB, pertimbangkan menghentikan Open WebUI ketika sedang menggunakan Penpot dan OpenCode secara intensif.

Penpot tidak membutuhkan alokasi CUDA GPU untuk backend-nya.

Dokumentasi: Penpot Self-Hosting dengan Docker.

## 11. Instalasi Node.js 24 LTS

Node.js diperlukan oleh OpenCode, React, Vite, Playwright, dan berbagai tool frontend.

Berbeda dengan instalasi GB10, laptop Dell menggunakan binary Linux x64, bukan ARM64.

### 11.1. Download Node.js

Gunakan versi LTS dari seri 24 yang tersedia pada repository resmi.

```bash
cd /tmp
NODE_VERSION="$(curl -fsSL https://nodejs.org/dist/index.json \
    | jq -r '[.[] | select(
        (.version | startswith("v24."))
        and (.lts != false)
      )][0].version')"
echo "$NODE_VERSION"
```

Download:

```bash
curl -fLO \
 "https://nodejs.org/dist/${NODE_VERSION}/node-${NODE_VERSION}-linux-x64.tar.xz"
curl -fLO \
    "https://nodejs.org/dist/${NODE_VERSION}/SHASUMS256.txt"
```

### 11.2. Memeriksa checksum

```bash
cd /tmp
grep -F "node-${NODE_VERSION}-linux-x64.tar.xz" SHASUMS256.txt \
    | sha256sum -c -
```

Lanjutkan apabila hasilnya OK.

### 11.3. Instalasi Node.js

```bash
sudo mkdir -p /opt/nodejs
sudo tar -xJf \
    "node-${NODE_VERSION}-linux-x64.tar.xz" \
    -C /opt/nodejs
sudo ln -sfn \
    "/opt/nodejs/node-${NODE_VERSION}-linux-x64" \
    /opt/nodejs/current
```

Tambahkan PATH:

```bash
sudo tee /etc/profile.d/nodejs.sh > /dev/null <<'EOF'
export PATH=/opt/nodejs/current/bin:$PATH
EOF
sudo chown root:root /etc/profile.d/nodejs.sh
sudo chmod 644 /etc/profile.d/nodejs.sh
source /etc/profile.d/nodejs.sh
hash -r
```

### 11.4. Verifikasi

```bash
sudo chmod 755 /opt/nodejs
sudo chown -R root:root /opt/nodejs/node-${NODE_VERSION}-linux-x64
sudo chmod -R a+rX /opt/nodejs/node-${NODE_VERSION}-linux-x64
hash -r
node --version
npm --version
npx --version
node -p "process.arch"
```

Hasil arsitektur:

```text
x64
```

Download resmi: Node.js.

## 12. Instalasi OpenCode – AI Coding Agent

OpenCode digunakan sebagai agen AI yang dapat membaca repository, membuat dan mengedit source code, menjalankan pengujian, serta berinteraksi dengan MCP server.

### 12.1. Download OpenCode V2

```bash
cd /tmp
curl -fsSL https://opencode.ai/v2/install \
    -o opencode-install.sh
bash opencode-install.sh
```

Jika PATH belum aktif:

```bash
export PATH="$𝐻𝑂𝑀𝐸/.𝑜𝑝𝑒𝑛𝑐𝑜𝑑𝑒/𝑏𝑖𝑛:PATH"
```

Verifikasi:

```bash
which opencode
opencode --version
opencode --help
```

Panduan berikut menggunakan konfigurasi OpenCode V2. Format konfigurasi V1 berbeda. OpenCode

### 12.2. Membuat project Git

```bash
mkdir -p ~/projects/uiux-ai
cd ~/projects/uiux-ai
git init
git config user.name "Nama Anda"
git config user.email "email@example.com"
```

Buat .gitignore:

```bash
cat > .gitignore <<'EOF'
node_modules/
dist/
.venv/
__pycache__/
.pytest_cache/
.env
.env.*
*.db
*.sqlite3
playwright-report/
test-results/
secrets.sh
EOF
```

### 12.3. Menjalankan OpenCode dengan Ollama

Metode paling sederhana:

```bash
cd ~/projects/uiux-ai
ollama launch opencode
```

Pilih model lokal:

```text
qwen3.5:4b
```

Alternatif:

```bash
opencode
```

Kemudian:

```text
/models
```

Pilih:

```bash
ollama/qwen3.5:4b
```

Integrasi langsung melalui ollama launch opencode didokumentasikan oleh Ollama. Ollama

### 12.4. Konfigurasi manual OpenCode

```bash
mkdir -p ~/.config/opencode
```

Backup konfigurasi lama apabila tersedia:

```bash
if [ -f ~/.config/opencode/opencode.json ]; then
    cp ~/.config/opencode/opencode.json \
       ~/.config/opencode/opencode.json.bak
fi
```

Edit:

```bash
nano ~/.config/opencode/opencode.json
```

Isi untuk instalasi baru:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "ollama": {
      "settings": {
        "baseURL": "http://127.0.0.1:11434/v1"
      }
    }
  },
  "permissions": [
    {
      "action": "shell",
      "resource": "*",
      "effect": "ask"
    },
    {
      "action": "edit",
      "resource": "*",
      "effect": "ask"
    },
    {
      "action": "external_directory",
      "resource": "*",
      "effect": "ask"
    }
  ]
}
jq empty ~/.config/opencode/opencode.json
chmod 600 ~/.config/opencode/opencode.json
```

Permission meminta persetujuan untuk operasi tertentu. Permission bukan pengganti sandbox sistem operasi.

Jangan menjalankan OpenCode menggunakan sudo.

### 12.5. Pengujian pertama OpenCode

```bash
cd ~/projects/uiux-ai
opencode
```

Prompt:

```text
Create a Python file named hello.py.
The program must display:
Hello Dell RTX 4060
Use a main function.
Only create this file.
Ask for permission before executing any command.
```

Periksa:

```bash
ls -lah
git status
cat hello.py
```

Jalankan:

```bash
python3 hello.py
```

Output:

```text
Hello Dell RTX 4060
```

Dokumentasi: OpenCode V2.

## 13. Integrasi Penpot MCP dengan OpenCode

Penpot MCP adalah komponen utama yang memungkinkan AI berinteraksi langsung dengan desain, bukan sekadar membaca screenshot.

AI dapat membaca struktur file desain, mengakses komponen, memeriksa design token, dan membuat atau mengubah objek melalui kemampuan MCP Penpot. help.penpot.app

### 13.1. Memeriksa Penpot MCP

```bash
cd /srv/ai/penpot
docker compose -p penpot ps penpot-mcp
docker compose -p penpot logs \
    --tail=100 penpot-mcp
```

### 13.2. Membuat MCP Key

Buka Penpot:

```text
http://localhost:9001
```

Masuk ke menu akun:

```text
Your Account
    → Integrations
        → MCP Server
            → Enable
            → Generate MCP Key
            → Copy Server URL
```

Contoh URL:

```text
http://localhost:9001/mcp/stream?userToken=TOKEN_RAHASIA
```

Gunakan URL yang benar-benar diberikan Penpot.

### 13.3. Menyimpan MCP key

```bash
mkdir -p ~/.config/uiux-ai
chmod 700 ~/.config/uiux-ai
```

Masukkan MCP URL:

```bash
read -rsp "Penpot MCP URL: " PENPOT_MCP_URL
echo
```

Simpan:

```bash
umask 077
printf 'export PENPOT_MCP_URL=%q\n' "$PENPOT_MCP_URL" \
    > ~/.config/uiux-ai/secrets.sh
chmod 600 ~/.config/uiux-ai/secrets.sh
source ~/.config/uiux-ai/secrets.sh
```

Jangan membagikan MCP key atau memasukkannya ke repository Git.

### 13.4. Konfigurasi OpenCode dengan Penpot MCP

```bash
nano ~/.config/opencode/opencode.json
```

Isi:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "ollama": {
      "settings": {
        "baseURL": "http://127.0.0.1:11434/v1"
      }
    }
  },
  "mcp": {
    "servers": {
      "penpot": {
        "type": "remote",
        "url": "{env:PENPOT_MCP_URL}",
        "oauth": false,
        "codemode": false
      }
    }
  },
  "permissions": [
    {
      "action": "shell",
      "resource": "*",
      "effect": "ask"
    },
    {
      "action": "edit",
      "resource": "*",
      "effect": "ask"
    },
    {
      "action": "external_directory",
      "resource": "*",
      "effect": "ask"
    },
    {
      "action": "penpot_*",
      "resource": "*",
      "effect": "ask"
    }
  ]
}
```

Konfigurasi codemode: false membuat tool MCP tersedia langsung melalui mekanisme tool calling model. OpenCode V2 juga mendukung Code Mode sebagai alternatif untuk mengurangi beban banyak tool. OpenCode

### 13.5. Menghubungkan file desain

Buka file Penpot:

```text
Helpdesk UI Design
```

Aktifkan koneksi MCP melalui menu atau plugin MCP pada file desain.

Biarkan tab browser Penpot tetap terbuka dan aktif.

Pada terminal:

```bash
source ~/.config/uiux-ai/secrets.sh
cd ~/projects/uiux-ai
opencode mcp list
```

Hasil yang diharapkan:

```text
penpot connected
```

### 13.6. Pengujian membaca desain

```bash
opencode
```

Prompt:

```text
Use Penpot MCP.
Read the connected design file.
List the available pages and boards.
Do not modify anything.
```

Pastikan AI benar-benar menggunakan tool MCP. Jawaban tekstual saja bukan bukti MCP telah digunakan.

### 13.7. Pengujian AI membuat wireframe

Gunakan file Penpot khusus eksperimen.

```text
Use Penpot MCP.
Create one desktop board named Helpdesk Dashboard.
Size: 1440 x 900 pixels.
Add a light gray background.
Ask for approval before applying the changes.
```

Setelah berhasil, tambahkan elemen secara bertahap:

```text
Add a left navigation sidebar to the existing board.
Width: 240 pixels.
Use a dark blue background.
Do not modify other objects.
```

Kemudian:

```text
Add a header titled University IT Helpdesk.
Use the existing board.
Do not modify the sidebar.
```

Model 4B lebih cocok diberikan instruksi kecil dan spesifik daripada langsung diminta membuat enam halaman aplikasi sekaligus.

Dokumentasi: Penpot MCP Server.

## 14. Instalasi VSCodium

VSCodium digunakan sebagai source code editor untuk memeriksa dan memperbaiki source code yang dihasilkan AI.

### 14.1. Menambahkan repository

```bash
curl -fsSL https://repo.vscodium.dev/vscodium.gpg \
    | gpg --dearmor \
    | sudo tee /usr/share/keyrings/vscodium.gpg > /dev/null

sudo curl \
    --output-dir /etc/apt/sources.list.d \
    -LO https://repo.vscodium.dev/vscodium.sources
```

### 14.2. Instalasi VSCodium

```bash
sudo apt update
sudo apt install -y codium
```

Verifikasi:

```bash
codium --version
```

Buka project:

```bash
codium ~/projects/uiux-ai
```

### 14.3. Extension yang direkomendasikan

| Extension | Kegunaan |
|---|---|
| Continue | Local AI coding assistant |
| Python | Python development |
| ESLint | JavaScript linting |
| Prettier | Source code formatting |
| Tailwind CSS IntelliSense | Tailwind development |
| REST Client | API testing |
| GitLens | Git history |

Website resmi: VSCodium dan Open VSX Registry.

## 15. Instalasi Continue – AI Autocomplete (Opsional)

Continue dapat digunakan sebagai AI assistant dalam editor, sementara OpenCode digunakan untuk pekerjaan agentic coding melalui terminal.

### 15.1. Instalasi extension

Pada VSCodium:

```text
Extensions
    → Search Continue
        → Install
```

Jika extension tersedia melalui registry yang digunakan:

```bash
codium --install-extension Continue.continue
```

### 15.2. Konfigurasi model

Gunakan konfigurasi YAML Continue.

```bash
mkdir -p ~/.continue
nano ~/.continue/config.yaml
```

Contoh konfigurasi:

```text
name: Dell RTX4060 Local AI
version: 1.0.0
schema: v1
models:
  - name: Qwen UIUX Chat
    provider: ollama
    model: qwen3.5:4b
    apiBase: http://127.0.0.1:11434
    roles:
      - chat
      - edit
      - apply
  - name: Qwen Autocomplete
    provider: ollama
    model: qwen2.5-coder:1.5b
    apiBase: http://127.0.0.1:11434
    roles:
      - autocomplete
```

Periksa schema konfigurasi pada versi Continue yang terinstal apabila terdapat perbedaan. Untuk RTX 4060, jangan menjalankan autocomplete secara intensif bersamaan dengan OpenCode. Konfigurasi satu model aktif dapat menyebabkan Ollama terus- menerus mengganti model di GPU.

Website: Continue Documentation.

## 16. Instalasi Frontend Development Stack

Frontend menggunakan React, TypeScript, Vite, dan Tailwind CSS.

### 16.1. Membuat aplikasi React

```bash
cd ~/projects/uiux-ai
npm create vite@latest frontend -- --template react-ts
cd frontend
npm install
```

Jalankan:

```bash
npm run dev -- --host 127.0.0.1
```

Buka:

```text
http://localhost:5173
```

### 16.2. Instalasi Tailwind CSS

```bash
cd ~/projects/uiux-ai/frontend
npm install tailwindcss @tailwindcss/vite
```

Buat konfigurasi Vite sekaligus proxy menuju backend:

```bash
cat > vite.config.ts <<'EOF'
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'
export default defineConfig({
  plugins: [
    react(),
    tailwindcss(),
  ],
  server: {
    host: '127.0.0.1',
    proxy: {
      '/api': {
        target: 'http://127.0.0.1:8000',
        changeOrigin: true,
      },
    },
  },
})
EOF
```

Buat CSS:

```bash
cat > src/index.css <<'EOF'
@import "tailwindcss";
EOF
```

Konfigurasi tersebut menggunakan Tailwind CSS generasi 4 dengan plugin Vite. tailwindcss.com

### 16.3. Instalasi library UI/UX

```bash
npm install \
    lucide-react \
    recharts \
    react-router-dom \
    react-hook-form \
    zod \
    axios \
    clsx \
    tailwind-merge
```

| Library | Fungsi |
|---|---|
| Lucide React | Icon |
| Recharts | Chart dan dashboard |
| React Router | Navigasi |
| React Hook Form | Form management |
| Zod | Validasi |
| Axios | HTTP client |
| clsx | Dynamic CSS |
| Tailwind Merge | Penggabungan Tailwind classes |

### 16.4. Membuat dashboard sederhana

```bash
cat > src/App.tsx <<'EOF'
import { Ticket, Clock, CheckCircle } from 'lucide-react'
const stats = [
  {
    title: 'Open Tickets',
    value: 25,
    icon: Ticket,
  },
  {
    title: 'In Progress',
    value: 12,
    icon: Clock,
  },
  {
    title: 'Resolved',
    value: 108,
    icon: CheckCircle,
  },
]
function App() {
  return (
    <main className="min-h-screen bg-slate-100 p-6 md:p-10">
      <h1 className="text-3xl font-bold text-slate-900">
        AI University Helpdesk
      </h1>
      <p className="mt-2 text-slate-600">
        Powered by Dell RTX 4060 and Local AI
      </p>
      <section
        aria-label="Ticket statistics"
        className="mt-8 grid gap-6 md:grid-cols-3"
      >
        {stats.map(({title, value, icon: Icon}) => (
          <article
            key={title}
            className="rounded-xl bg-white p-6 shadow-sm"
          >
            <Icon
              className="text-blue-600"
              aria-hidden="true"
            />
            <h2 className="mt-3 text-lg font-medium">
              {title}
            </h2>
            <p className="text-4xl font-bold text-slate-900">
              {value}
            </p>
          </article>
        ))}
      </section>
    </main>
  )
}
export default App
EOF
```

Jalankan:

```bash
npm run dev
```

Pengujian build:

```bash
npm run build
```

### 16.5. Instalasi shadcn/ui (Opsional)

```bash
npx shadcn@latest init
```

Ikuti konfigurasi CSS dan TypeScript path alias apabila diperlukan.

Kemudian:

```bash
npx shadcn@latest add button
npx shadcn@latest add card
npx shadcn@latest add dialog
npx shadcn@latest add table
npx shadcn@latest add input
```

Dokumentasi: Vite, Tailwind CSS, dan shadcn/ui.

## 17. Instalasi Backend FastAPI dan SQLite

### 17.1. Membuat virtual environment

```bash
cd ~/projects/uiux-ai
mkdir -p backend
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
```

Instalasi library:

```bash
pip install \
    "fastapi[standard]" \
    sqlalchemy \
    alembic \
    pydantic \
    httpx \
    pytest
```

Simpan dependency:

```bash
pip freeze > requirements.txt
```

### 17.2. Membuat aplikasi backend

```bash
cat > main.py <<'EOF'
from contextlib import asynccontextmanager
import sqlite3
from fastapi import FastAPI

DATABASE = "helpdesk.db"

def init_db():
    with sqlite3.connect(DATABASE) as conn:
        conn.execute("""
            CREATE TABLE IF NOT EXISTS tickets (
                id INTEGER PRIMARY KEY,
                title TEXT NOT NULL,
                status TEXT NOT NULL
            )
        """)
        conn.execute("""
            INSERT OR IGNORE INTO tickets
            (id, title, status)
            VALUES
            (1, 'Internet connection problem', 'Open'),
            (2, 'Email configuration', 'Resolved')
        """)

@asynccontextmanager
async def lifespan(app: FastAPI):
    init_db()
    yield

app = FastAPI(
    title="AI University Helpdesk API",
    lifespan=lifespan
)

@app.get("/api/health")
def health():
    return {"status": "ok"}

@app.get("/api/tickets")
def tickets():
    with sqlite3.connect(DATABASE) as conn:
        conn.row_factory = sqlite3.Row
        rows = conn.execute("""
            SELECT id, title, status
            FROM tickets
            ORDER BY id
        """).fetchall()
        return [dict(row) for row in rows]
EOF
```

### 17.3. Menjalankan backend

```bash
uvicorn main:app \
    --host 127.0.0.1 \
    --port 8000 \
    --reload
```

Dari terminal berbeda:

```bash
curl -s http://localhost:8000/api/health | jq
curl -s http://localhost:8000/api/tickets | jq
```

Dokumentasi API otomatis:

```text
http://localhost:8000/docs
```

### 17.4. Memeriksa SQLite

```bash
cd ~/projects/uiux-ai/backend
sqlite3 helpdesk.db ".tables"
sqlite3 helpdesk.db "SELECT * FROM tickets;"
```

### 17.5. Menguji proxy frontend

Pastikan frontend dan backend sama-sama berjalan.

```bash
curl -s http://localhost:5173/api/tickets | jq
```

Pada tahap ini dashboard React masih menggunakan data statis. Integrasi dashboard dengan API akan menjadi pekerjaan coding agent pada tahap berikutnya.

Dokumentasi: FastAPI Tutorial.

## 18. Instalasi Playwright – Automated UI Testing

Playwright memungkinkan pengujian aplikasi melalui browser, termasuk desktop, mobile, form, navigasi, serta aksesibilitas.

### 18.1. Instalasi Playwright

```bash
cd ~/projects/uiux-ai/frontend
npm install -D @playwright/test
npx playwright install --with-deps chromium
```

Untuk menghemat penyimpanan, cukup instal Chromium terlebih dahulu.

### 18.2. Membuat konfigurasi

```bash
cat > playwright.config.ts <<'EOF'
import { defineConfig, devices } from '@playwright/test'
export default defineConfig({
  testDir: './tests',
  workers: 1,
  use: {
    baseURL: 'http://127.0.0.1:5173',
    screenshot: 'only-on-failure',
  },
  projects: [
    {
      name: 'desktop',
      use: {
        ...devices['Desktop Chrome'],
      },
    },
    {
      name: 'mobile',
      use: {
        ...devices['Pixel 7'],
      },
    },
  ],
  webServer: {
    command: 'npm run dev -- --host 127.0.0.1',
    url: 'http://127.0.0.1:5173',
    reuseExistingServer: true,
  },
})
EOF
```

Pengaturan workers: 1 mengurangi penggunaan RAM ketika AI juga sedang berjalan.

### 18.3. Membuat automated test

```bash
mkdir -p tests
cat > tests/dashboard.spec.ts <<'EOF'
import { test, expect } from '@playwright/test'
test('dashboard title is visible', async ({ page }) => {
  await page.goto('/')
  await expect(
    page.getByRole('heading', {
      name: 'AI University Helpdesk',
      exact: true,
    })
  ).toBeVisible()
})
test('ticket statistics are visible', async ({ page }) => {
  await page.goto('/')
  await expect(
    page.getByRole('heading', {
      name: 'Open Tickets',
      exact: true,
    })
  ).toBeVisible()
})
EOF
```

Jalankan:

```bash
npx playwright test
```

Laporan:

```bash
npx playwright show-report
```

### 18.4. Instalasi accessibility testing

```bash
npm install -D @axe-core/playwright
cat > tests/accessibility.spec.ts <<'EOF'
import { test, expect } from '@playwright/test'
import AxeBuilder from '@axe-core/playwright'
test('check accessibility', async ({ page }) => {
  await page.goto('/')
  const results = await new AxeBuilder({ page })
    .withTags([
      'wcag2a',
      'wcag2aa',
      'wcag21a',
      'wcag21aa',
      'wcag22aa',
    ])
    .analyze()
  expect(results.violations).toEqual([])
})
EOF
```

Jalankan:

```bash
npx playwright test
```

Pengujian otomatis tidak dapat menggantikan seluruh proses audit WCAG secara manual.

Dokumentasi: Playwright Installation.

## 19. Integrasi Playwright MCP dengan OpenCode

Playwright MCP memungkinkan AI mengoperasikan browser dan menguji hasil implementasi aplikasi.

### 19.1. Memeriksa Playwright MCP

```bash
npx -y @playwright/mcp@latest --help
```

### 19.2. Konfigurasi lengkap OpenCode

Untuk RTX 4060, lebih baik mengaktifkan satu MCP server sesuai pekerjaan yang sedang dilakukan agar konteks model tidak cepat penuh.

```bash
nano ~/.config/opencode/opencode.json
```

Isi:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "ollama": {
      "settings": {
        "baseURL": "http://127.0.0.1:11434/v1"
      }
    }
  },
  "mcp": {
    "servers": {
      "penpot": {
        "type": "remote",
        "url": "{env:PENPOT_MCP_URL}",
        "oauth": false,
        "codemode": false,
        "disabled": false
      },
      "playwright": {
        "type": "local",
        "command": [
          "npx",
          "-y",
          "@playwright/mcp@latest",
          "--headless",
          "--isolated",
          "--browser",
          "chromium"
        ],
        "codemode": false,
        "disabled": true
      }
    }
  },
  "permissions": [
    {
      "action": "shell",
      "resource": "*",
      "effect": "ask"
    },
    {
      "action": "edit",
      "resource": "*",
      "effect": "ask"
    },
    {
      "action": "external_directory",
      "resource": "*",
      "effect": "ask"
    },
    {
      "action": "penpot_*",
      "resource": "*",
      "effect": "ask"
    },
    {
      "action": "playwright_*",
      "resource": "*",
      "effect": "ask"
    }
  ]
}
```

### 19.3. Memilih mode MCP

| Mode pekerjaan | Penpot MCP | Playwright MCP |
|---|---|---|
| UI/UX design | Aktif | Nonaktif |
| Design-to-Code | Aktif | Nonaktif |
| Coding biasa | Nonaktif | Nonaktif |
| UI testing | Nonaktif | Aktif |
| Integrasi penuh | Aktif | Aktif, jika memori mencukupi |

Pengaturan tersebut dapat dilakukan melalui parameter disabled pada masing-masing MCP server.

Untuk testing:

```text
"disabled": false
```

pada Playwright dan:

```text
"disabled": true
```

pada Penpot.

### 19.4. Pengujian MCP

```bash
source ~/.config/uiux-ai/secrets.sh
cd ~/projects/uiux-ai
opencode mcp list
```

Jalankan:

```bash
opencode
```

Contoh prompt:

```text
Use Playwright MCP.
Open http://127.0.0.1:5173.
Check whether the dashboard heading is visible.
Report browser console errors.
Do not modify source code.
```

Untuk tahap berikutnya:

```text
Resize the browser to 390 x 844 pixels.
Inspect the mobile layout.
Identify overflowing elements.
Do not change the application.
```

Jika Playwright MCP tidak menemukan browser, ikuti pesan instalasi browser yang diminta. Versi browser Playwright MCP dapat berbeda dengan versi Playwright Test pada project.

Dokumentasi: Microsoft Playwright MCP.

## 20. Instalasi Aider – Alternatif AI Coding Agent

Aider merupakan alternatif coding assistant berbasis terminal yang terintegrasi dengan Git.

### 20.1. Membuat virtual environment

```bash
       mkdir -p ~/tools/aider
       cd ~/tools/aider
       python3 -m venv .venv
       source .venv/bin/activate
       pip install --upgrade pip
       pip install aider-chat
       aider --version
```

Apabila dependency Aider belum mendukung versi Python bawaan Ubuntu 26.04, gunakan versi Python yang didukung dalam virtual environment terpisah.

### 20.2. Integrasi Aider dengan Ollama

```bash
export OLLAMA_API_BASE=http://127.0.0.1:11434
cd ~/projects/uiux-ai
~/tools/aider/.venv/bin/aider \
    --model ollama_chat/qwen2.5-coder:7b
```

Contoh prompt:

```text
Refactor frontend/src/App.tsx.
Move the statistic cards into a separate
reusable React component.
Preserve the existing visual design.
```

Untuk RTX 4060, Aider dapat menjadi alternatif yang menarik ketika pekerjaan tidak membutuhkan MCP atau agentic workflow yang panjang.

Website: Aider.

## 21. Instalasi ComfyUI – AI Image Generation (Opsional)

ComfyUI memungkinkan AI menghasilkan ilustrasi, gambar produk, background, dan aset visual untuk desain UI/UX.

RTX 4060 8 GB cukup untuk berbagai workflow Stable Diffusion, tetapi model image generation berukuran besar membutuhkan optimasi tambahan.

### 21.1. Rekomendasi model image generation

| Model | Kesesuaian RTX 4060 8 GB |
|---|---|
| Stable Diffusion 1.5 | Sangat cocok |
| Stable Diffusion 2.1 | Cocok |
| SDXL | Cocok dengan optimasi memori |
| SDXL Turbo | Cocok untuk prototype |
| FLUX model besar | Berat, memerlukan kuantisasi/offloading |

Periksa lisensi checkpoint sebelum digunakan untuk kebutuhan komersial.

### 21.2. Melepaskan model Ollama

Sebelum menjalankan ComfyUI:

```bash
ollama ps
ollama stop qwen3.5:4b
ollama stop qwen3.5:9b
ollama stop qwen2.5-coder:7b
```

Periksa:

```bash
nvidia-smi
```

### 21.3. Download ComfyUI

```bash
cd /srv/ai/comfyui
git clone https://github.com/Comfy-Org/ComfyUI.git .
```

### 21.4. Menyiapkan Python

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
```

Instal PyTorch dengan CUDA menggunakan perintah dari selector instalasi resmi PyTorch yang sesuai dengan driver NVIDIA dan versi Python.

Sumber resmi: PyTorch Installation Selector. Setelah instalasi, periksa:

```bash
python - <<'PY'
import torch
print("PyTorch:", torch.__version__)
print("CUDA:", torch.version.cuda)
print("CUDA available:", torch.cuda.is_available())
if torch.cuda.is_available():
    print("GPU:", torch.cuda.get_device_name(0))
    print("Capability:", torch.cuda.get_device_capability(0))
PY
```

Target:

```text
CUDA available: True
GPU: NVIDIA GeForce RTX 4060 Laptop GPU
Capability: (8, 9)
```

### 21.5. Instalasi dependency ComfyUI

```bash
pip install -r requirements.txt
pip check
```

Periksa kembali apakah PyTorch masih dapat mengakses GPU.

### 21.6. Menjalankan ComfyUI

```bash
python main.py \
    --listen 127.0.0.1 \
    --port 8188 \
    --lowvram
```

Buka:

```text
http://localhost:8188
```

Jika performa dan memori mencukupi, coba menjalankan tanpa --lowvram.

Checkpoint model dapat ditempatkan di:

```bash
/srv/ai/comfyui/models/checkpoints/
```

Jangan menjalankan model LLM besar dan ComfyUI secara bersamaan pada RTX 4060 8 GB.

Bagian ComfyUI masih membutuhkan pemilihan wheel PyTorch CUDA yang sesuai serta pengunduhan checkpoint model. Saya tidak menetapkan versi CUDA atau checkpoint tertentu tanpa memeriksa konfigurasi aktual laptop.

Website: ComfyUI Official Repository.

## 22. Praktik AI-Powered Design-to-Code

Gunakan studi kasus aplikasi University IT Helpdesk untuk mengintegrasikan seluruh tool.

### 22.1. Tahapan UX Research

Gunakan Open WebUI dan Qwen3.5 4B.

```text
Create a concise PRD for a university IT helpdesk.
Include:
- Problem statement
- Target users
- Five main user stories
- Five functional requirements
- Accessibility requirements
- Acceptance criteria
Limit the output to 600 words.
```

Simpan hasil ke:

```bash
~/projects/uiux-ai/PRD.md
```

### 22.2. Membuat Design System

Gunakan OpenCode dengan Penpot MCP.

```text
Read PRD.md.
Propose a simple design system with:
- Primary color
- Secondary color
- Background color
- Text color
- Typography
- Spacing scale
- Border radius
Do not modify Penpot yet.
```

Setelah disetujui:

```text
Use Penpot MCP to create the approved color palette.
Do not create other components yet.
```

### 22.3. Membuat Wireframe

```text
Use Penpot MCP.
Create one desktop dashboard board.
Include:
- Sidebar
- Header
- Three statistic cards
- Recent tickets area
Work on one section at a time.
```

### 22.4. Design-to-Code

```text
Inspect the existing Penpot dashboard using MCP.
Implement only the navigation sidebar as a reusable
React TypeScript component.
Use Tailwind CSS.
Save the component as:
frontend/src/components/Sidebar.tsx
Do not modify unrelated files.
```

Kemudian:

```text
Inspect the statistics cards in Penpot.
Create one reusable StatCard.tsx component.
Preserve the design colors, typography and spacing.
```

Ulangi untuk header, tabel tiket, form, dan komponen lainnya.

### 22.5. Integrasi backend

Nonaktifkan MCP jika tidak diperlukan.

```text
Read backend/main.py.
Create a React function that fetches ticket data
from /api/tickets.
Include loading and error handling.
Do not modify the backend.
```

### 22.6. Automated testing

Aktifkan Playwright MCP dan nonaktifkan Penpot MCP.

```text
Open http://127.0.0.1:5173 using Playwright MCP.
Check the desktop dashboard.
Report any visual errors or console errors.
Do not modify the application.
```

### 22.7. AI-assisted debugging

```text
Read the identified UI problems.
Fix only the first problem.
Explain the root cause.
Run npm run build after the change.
Report the result.
```

Pendekatan ini lebih realistis untuk model lokal kecil dibandingkan meminta AI mengembangkan keseluruhan aplikasi dalam satu prompt panjang.

## 23. Membuat Script Operasional

### 23.1. Script start AI Lab

```bash
cat > /srv/ai/scripts/start-uiux.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
sudo systemctl start ollama
docker compose \
    -p penpot \
    -f /srv/ai/penpot/docker-compose.yaml \
    up -d
docker compose \
    --project-directory /srv/ai/open-webui \
    -f /srv/ai/open-webui/docker-compose.yaml \
    up -d
echo
echo "AI UI/UX Lab"
echo "Ollama : http://localhost:11434"
echo "Open WebUI : http://localhost:8080"
echo "Penpot : http://localhost:9001"
EOF
chmod +x /srv/ai/scripts/start-uiux.sh
```

Jalankan:

```bash
/srv/ai/scripts/start-uiux.sh
```

### 23.2. Script stop AI Lab

Script ini berguna untuk laptop karena dapat membebaskan RAM ketika AI Lab tidak digunakan.

```bash
cat > /srv/ai/scripts/stop-uiux.sh <<'EOF'
#!/usr/bin/env bash
set -e
docker compose \
    -p penpot \
    -f /srv/ai/penpot/docker-compose.yaml \
    stop
docker compose \
    --project-directory /srv/ai/open-webui \
    -f /srv/ai/open-webui/docker-compose.yaml \
    stop
sudo systemctl stop ollama
echo "AI UI/UX Lab stopped."
EOF
chmod +x /srv/ai/scripts/stop-uiux.sh
```

Jalankan:

```bash
/srv/ai/scripts/stop-uiux.sh
```

Data Penpot dan Open WebUI tidak dihapus.

### 23.3. Script OpenCode

```bash
cat > /srv/ai/scripts/start-opencode.sh <<'EOF'
#!/usr/bin/env bash
set -e
source /etc/profile.d/nodejs.sh
export PATH="$HOME/.opencode/bin:$PATH"
if [ -f "$HOME/.config/uiux-ai/secrets.sh" ]; then
    source "$HOME/.config/uiux-ai/secrets.sh"
fi
cd "$HOME/projects/uiux-ai"
exec opencode
EOF
chmod +x /srv/ai/scripts/start-opencode.sh
```

### 23.4. Script monitoring laptop

```bash
cat > /srv/ai/scripts/status-uiux.sh <<'EOF'
#!/usr/bin/env bash
echo "========== CPU & RAM =========="
free -h
echo
echo "========== NVIDIA GPU =========="
nvidia-smi
echo
echo "========== OLLAMA =========="
ollama ps
ollama list
echo
echo "========== DOCKER =========="
docker ps
docker stats --no-stream
echo
echo "========== PORTS =========="
ss -ltn | grep -E ':(11434|9001|8080|8000|5173|8188)\b' || true
EOF
chmod +x /srv/ai/scripts/status-uiux.sh
```

Jalankan:

```bash
/srv/ai/scripts/status-uiux.sh
```

### 23.5. Script mengosongkan model dari GPU

```bash
cat > /srv/ai/scripts/free-gpu.sh <<'EOF'
#!/usr/bin/env bash
ollama ps | awk 'NR > 1 {print $1}' \
    | while read -r model; do
        if [ -n "$model" ]; then
            ollama stop "$model"
        fi
    done
nvidia-smi
EOF
chmod +x /srv/ai/scripts/free-gpu.sh
```

Jalankan sebelum membuka ComfyUI:

```bash
/srv/ai/scripts/free-gpu.sh
```

## 24. Optimasi Khusus Laptop RTX 4060 8 GB

### 24.1. Rekomendasi penggunaan berdasarkan pekerjaan

| Pekerjaan | Model | Penpot | Open WebUI | MCP |
|---|---|---|---|---|
| UX Research | Qwen3.5 4B | Off | On | Off |
| Analisis screenshot | Qwen3.5 4B | Opsional | On | Off |
| Wireframe | Qwen3.5 4B | On | Off | Penpot |
| Design-to-Code | Qwen3.5 4B | On | Off | Penpot |
| Coding biasa | Qwen2.5-Coder 7B | Off | Off | Off |
| Reasoning kompleks | Qwen3.5 9B | Off | Opsional | Sesuai kebutuhan |
| Autocomplete | Qwen2.5-Coder 1.5B | Opsional | Off | Off |
| Automated testing | Qwen3.5 4B | Off | Off | Playwright |
| Image generation | Stable Diffusion | Opsional | Off | Off |

### 24.2. Mengatasi VRAM penuh

Periksa:

```bash
nvidia-smi
ollama ps
```

Hentikan model:

```bash
ollama stop qwen3.5:4b
```

Kurangi context length:

```bash
sudo nano /etc/systemd/system/ollama.service.d/10-rtx4060.conf
```

Ubah:

```ini
Environment="OLLAMA_CONTEXT_LENGTH=4096"
```

Restart:

```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

### 24.3. Mengatasi RAM penuh

```bash
free -h
swapon --show
docker stats --no-stream
```

Hentikan service yang tidak digunakan:

```bash
cd /srv/ai/open-webui
docker compose stop
```

Atau:

```bash
cd /srv/ai/penpot
docker compose -p penpot stop
```

Untuk laptop dengan RAM 16 GB, upgrade ke 32 GB jika hardware mendukung akan membantu penggunaan Docker, browser, dan AI development secara bersamaan.

Namun, penambahan RAM tidak secara langsung meningkatkan VRAM RTX 4060.

### 24.4. Memperbesar context secara bertahap

Untuk Qwen3.5 4B, uji secara bertahap:

```text
       4096
         ↓
       8192
         ↓
       16384
         ↓
       32768
```

Periksa ollama ps pada setiap tahap.

Jika model mulai banyak menggunakan CPU, performa menurun, atau coding agent tidak stabil, kembali ke konfigurasi sebelumnya.

### 24.5. Mengurangi penggunaan context MCP

Cara yang paling efektif pada GPU kecil adalah membatasi MCP sesuai pekerjaan, menggunakan prompt pendek, membuat file source code modular, menghindari memasukkan seluruh repository ke dalam satu prompt, serta memulai sesi AI baru ketika konteks sudah terlalu panjang.

Model kecil dengan konteks yang dikelola dengan baik sering lebih praktis daripada model besar yang terlalu banyak menggunakan CPU offloading.

## 25. Backup dan Version Control

### 25.1. Menyimpan source code menggunakan Git

```bash
cd ~/projects/uiux-ai
git add .
git commit -m "Initial AI UIUX development lab"
```

Sebelum meminta coding agent melakukan perubahan besar:

```bash
git status
git switch -c ai-development
```

Setelah perubahan:

```bash
git diff
git status
```

Jangan melakukan commit otomatis sebelum memeriksa perubahan yang dibuat AI.

### 25.2. Backup database Penpot

```bash
cd /srv/ai/penpot
umask 077
docker compose -p penpot exec -T \
    penpot-postgres \
    pg_dump -U penpot -d penpot \
    | gzip > "/srv/ai/backup/penpot-$(date +%F).sql.gz"
```

Backup konfigurasi:

```bash
cp docker-compose.yaml \
    "/srv/ai/backup/penpot-compose-$(date +%F).yaml"
```

Database saja tidak merupakan backup Penpot yang lengkap. Sertakan juga volume aset, secret key, dan konfigurasi yang diperlukan. Lindungi backup yang mengandung password.

## 26. Troubleshooting

| Permasalahan | Solusi |
|---|---|
| nvidia-smi tidak berjalan | Periksa driver NVIDIA dan Secure Boot |
| Ollama hanya menggunakan CPU | Periksa log Ollama dan driver GPU |
| GPU out of memory | Gunakan model 4B, kurangi context |
| Model 9B lambat | Kemungkinan CPU offloading, kembali ke 4B |
| Laptop sangat panas | Gunakan profil balanced dan periksa pendinginan |
| Open WebUI tidak melihat model | Periksa koneksi Ollama port 11434 |
| Penpot tidak dapat login | Periksa backend, database, public URI |
| Penpot MCP tidak terhubung | Periksa MCP key dan URL |
| MCP connected tetapi tidak bekerja | Buka file desain dan aktifkan koneksi MCP |
| AI gagal memanggil MCP | Uji tool calling model dan kurangi kompleksitas prompt |
| OpenCode context penuh | Nonaktifkan MCP yang tidak digunakan dan mulai sesi baru |
| OpenCode salah format konfigurasi | Pastikan menggunakan format V2 |
| Node.js tidak ditemukan | Periksa PATH |
| Vite gagal berjalan | Periksa versi Node.js dan dependency |
| Playwright browser tidak ditemukan | Instal Chromium yang sesuai |
| Docker menghabiskan RAM | Hentikan container yang tidak diperlukan |
| ComfyUI gagal CUDA | Periksa versi PyTorch dan driver |
| ComfyUI kehabisan VRAM | Hentikan model Ollama dan gunakan --lowvram |

```bash
nvidia-smi tidak berjalan Periksa driver NVIDIA dan Secure Boot
```

Perintah debugging:

```bash
sudo journalctl -u ollama -n 100 --no-pager
docker logs --tail=100 uiux-open-webui
cd /srv/ai/penpot
docker compose -p penpot logs --tail=100
opencode mcp list
ollama ps
nvidia-smi
free -h
sudo ss -tulpn
```

## 27. Ringkasan Port Service

| Service | Port | Alamat |
|---|---|---|
| Ollama | 11434 | http://localhost:11434 |
| Open WebUI | 8080 | http://localhost:8080 |
| Penpot | 9001 | http://localhost:9001 |
| Penpot MCP | 9001 | /mcp/stream |
| Mailpit | 8025 | http://localhost:8025 |
| React Vite | 5173 | http://localhost:5173 |
| FastAPI | 8000 | http://localhost:8000 |
| Swagger API | 8000 | http://localhost:8000/docs |
| ComfyUI | 8188 | http://localhost:8188 |
| OpenCode | — | Terminal |
| Continue | — | VSCodium |
| Playwright MCP | — | STDIO |

## 28. Checklist Keberhasilan Instalasi

| No. | Pengujian | Target |
|---|---|---|
| 1 | nvidia-smi | RTX 4060 terdeteksi |
| 2 | docker run --rm hello-world | Berhasil |
| 3 | docker compose version | Berhasil |
| 4 | ollama list | Model tersedia |
| 5 | ollama ps | Model menggunakan GPU |
| 6 | Tool calling Qwen | Berhasil |
| 7 | Open WebUI | Login dan chat berhasil |
| 8 | Penpot | Membuat file desain |
| 9 | node --version | Node.js 24 LTS |
| 10 | opencode --version | OpenCode V2 |
| 11 | OpenCode + Ollama | Membuat source code |
| 12 | Penpot MCP | Connected |
| 13 | AI membaca desain Penpot | Berhasil |
| 14 | AI membuat objek Penpot | Berhasil |
| 15 | React + Vite | Frontend berjalan |
| 16 | FastAPI | API berjalan |
| 17 | SQLite | Data tersedia |
| 18 | Playwright | Test lulus |
| 19 | Playwright MCP | Connected |
| 20 | AI-assisted design-to-code | Berhasil |
| 21 | Git | Source code tercatat |
| 22 | ComfyUI (opsional) | Image generation berhasil |

## 29. Kesimpulan dan Rekomendasi Akhir

Untuk laptop Dell dengan RTX 4060 8 GB, tidak perlu menginstal terlalu banyak model AI dan coding agent sekaligus. Prioritaskan tool yang dapat saling terintegrasi dan mendukung keseluruhan siklus pengembangan aplikasi.

### Stack utama yang direkomendasikan

| Komponen | Pilihan |
|---|---|
| Sistem operasi | Ubuntu 26.04 LTS |
| GPU | NVIDIA RTX 4060 8 GB |
| RAM | Idealnya 32 GB |
| AI inference | Ollama Native |
| AI multimodal | Qwen3.5 4B |
| AI coding | Qwen2.5-Coder 7B |
| AI autocomplete | Qwen2.5-Coder 1.5B |
| AI reasoning alternatif | Qwen3.5 9B |
| Context | 8192 token sebagai konfigurasi awal |
| UX Research | Open WebUI |
| UI/UX Design | Penpot |
| Design-to-Code | Penpot MCP |
| Agentic Coding | OpenCode |
| Code Editor | VSCodium |
| Frontend | React + TypeScript + Tailwind |
| Backend | FastAPI |
| Database | SQLite |
| Automated Testing | Playwright |
| AI Testing | Playwright MCP |
| Image Generation | ComfyUI, opsional |
| RAG Embedding | BGE-M3, opsional |

### Arsitektur minimal yang paling strategis

```mermaid
flowchart TD
  A[Dell RTX 4060 8GB] --> B[Ollama] --> C[Qwen3.5 4B] --> D[OpenCode]
  D --> E[Penpot MCP] --> E2[UI/UX]
  D --> F[Source Code] --> F2[Coding]
  D --> G[Playwright MCP] --> G2[Testing]
  E2 & F2 & G2 --> H[Human Validation] --> I[Deployment]
```

Ollama + Qwen3.5 4B + Penpot + Penpot MCP + OpenCode + Playwright MCP merupakan kombinasi inti yang saya rekomendasikan untuk praktikum maupun workshop AI-Powered UI/UX to Coding Implementation menggunakan laptop RTX 4060.

Kunci keberhasilannya bukan menjalankan model AI terbesar, melainkan membangun workflow yang efisien: design → inspect → generate code → test → debug → validate.

Panduan ini telah disesuaikan untuk arsitektur x86-64 dan VRAM 8 GB serta diperiksa terhadap dokumentasi utama yang tersedia pada 13 Desember 2026. Instalasi belum diuji langsung pada laptop Dell Anda. Kapasitas RAM aktual, batas daya GPU, versi driver, kemampuan tool calling model 4B, dan kebutuhan konteks OpenCode dapat memengaruhi keberhasilan integrasi sehingga tetap diperlukan pengujian bertahap dan debugging.

## Sumber

Onno W. Purbo (Onno Widodo Purbo):

- [Facebook – tautan 1](https://www.facebook.com/share/1CfdQsMH4h/)
- [Facebook – tautan 2](https://www.facebook.com/share/p/153mVx68cGu/)
- [Google Drive – PDF panduan asli](https://drive.google.com/file/d/1aI_qXXlaX3V1rXhO6ocuADZZC34oFkrg/view?usp=drivesdk)
