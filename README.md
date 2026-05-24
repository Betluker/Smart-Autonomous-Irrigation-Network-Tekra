🌱 Smart Autonomous Irrigation & Energy Monitoring System
Sistem ini merupakan implementasi IoT & Embedded System untuk mendukung konsep Smart Campus, dengan mengintegrasikan:

🌧️ Monitoring lingkungan

💧 Irigasi otomatis

⚡ Monitoring penggunaan listrik

🔋 Energy harvesting berbasis piezoelectric

🚀 Fitur Utama
Monitoring kondisi tanah, air, dan cuaca secara realtime

Sistem irigasi otomatis berbasis kondisi lingkungan

Monitoring arus, tegangan, dan daya listrik

Deteksi anomali listrik & overload

Komunikasi data menggunakan MQTT

Sistem distributed (multi-node)

Energy harvesting menggunakan piezoelectric (opsional)

🧠 Konsep Sistem
Sistem terdiri dari beberapa node berbasis ESP32 yang:

Mengambil data dari sensor lingkungan & listrik

Memproses data secara lokal (edge computing)

Mengontrol aktuator (valve, relay)

Mengirim data ke server (MQTT Broker)

Berkomunikasi antar node

🧩 Arsitektur Sistem
[Sensor Node]
   ↓
[ESP32]
   ↓
[MQTT Broker] ←→ [Dashboard]
   ↓
[Actuator Node]

Tambahan:
- Piezoelectric → Energy Storage → ESP32
- Node ↔ Node Communication (WiFi / PLC)
🔌 Komponen Hardware
Sensor
Soil Moisture Sensor

Water Level Sensor

Water Flow Sensor

Rain Sensor

DHT22 / BME280

Current Sensor (ACS712 / SCT-013)

Voltage Sensor

Aktuator
Solenoid Valve

Relay Module

Water Gate (opsional)

Processing
ESP32

Power System
Piezoelectric Module

Battery / Supercapacitor

📡 Komunikasi
Wi-Fi → koneksi utama

MQTT (Mosquitto) → komunikasi data

Node-to-Node → WiFi / PLC (Power Line Communication)

⚙️ Cara Kerja Sistem
ESP32 menginisialisasi semua sensor & koneksi

Sensor membaca kondisi lingkungan

Sistem menentukan kebutuhan irigasi

Valve dibuka jika:

tanah kering

air cukup

tidak hujan

Sistem memonitor listrik:

deteksi overload

deteksi anomali

Data dikirim ke MQTT Broker

Data disimpan untuk analisis

Sistem berjalan terus (loop)

🧪 Logika Utama (Simplified)
IF tanah_kering AND air_cukup AND tidak_hujan
    → nyalakan valve
ELSE
    → matikan valve
ENDIF

IF daya > batas
    → matikan listrik (relay)
ENDIF
🔋 Energy Harvesting (Opsional)
Sistem dapat menggunakan piezoelectric yang ditanam di bawah paving untuk menghasilkan energi dari tekanan kendaraan/manusia.

⚠️ Catatan:

Energi yang dihasilkan kecil

Direkomendasikan sebagai sumber tambahan, bukan utama

📊 Use Case Smart Campus
Penyiraman taman otomatis

Monitoring penggunaan listrik gedung

Deteksi kebocoran / anomali listrik

Pemanfaatan energi alternatif dari aktivitas kampus

⚠️ Keterbatasan
Output piezoelectric relatif kecil

ESP32 cukup boros daya jika tidak dioptimasi

Bergantung pada kestabilan jaringan WiFi

Sistem PLC masih kompleks untuk implementasi awal

🔧 Pengembangan Lanjutan
Integrasi LoRa untuk komunikasi jarak jauh

Dashboard berbasis web / mobile

AI untuk prediksi kebutuhan air

Optimasi konsumsi daya (deep sleep)

Multi-zone irrigation system

📁 Struktur Project (Contoh)
/project-root
│── /firmware
│── /hardware
│── /docs
│── /mqtt-config
│── README.md
🤝 Kontribusi
Silakan fork dan kembangkan proyek ini untuk kebutuhan:

Smart City

Smart Agriculture

Energy Monitoring System

📌 Lisensi
Open-source untuk pengembangan akademik & riset.

Kalau mau, next aku bisa bantu:

bikin README versi lebih “jualan/proposal lomba”

atau versi super teknis (buat dosen / paper)
