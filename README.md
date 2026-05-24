# 🌱 Smart Autonomous Irrigation & Energy Monitoring System

[cite_start]Implementasi IoT & Embedded System terdistribusi untuk mendukung konsep **Smart Campus** di Universitas Brawijaya[cite: 4, 8]. [cite_start]Sistem ini mengintegrasikan pemantauan lingkungan, irigasi otomatis berbasis pemanfaatan air drainase, monitoring konsumsi listrik, serta *energy harvesting* sekunder[cite: 14, 29].

---

## 👥 Anggota Tim
* [cite_start]**Alexander Agung Widhi P.** (245150300111054) - *Admin* [cite: 7]
* [cite_start]**Decsa Putra Limansantoso** (245150300111048) - *Member* [cite: 7]
* [cite_start]**Ihwan Ridwan S. Maulidian** (245150307111063) - *Member* [cite: 7]

[cite_start]**Fakultas Ilmu Komputer, Universitas Brawijaya** [cite: 8]

---

## 🚀 Fitur Utama
* [cite_start]**🌧️ Monitoring Lingkungan:** Memantau kondisi tanah, level air selokan (drainase), dan cuaca secara *real-time*[cite: 29].
* [cite_start]**💧 Irigasi Otomatis:** Sistem penyiraman mandiri yang adaptif berdasarkan parameter kondisi lingkungan aktual[cite: 29].
* **⚡ Monitoring Penggunaan Listrik:** Pemantauan arus, tegangan, dan daya listrik untuk mendeteksi anomali serta beban berlebih (*overload*).
* **🔋 Energy Harvesting:** Pemanfaatan modul *piezoelectric* (opsional) sebagai alternatif penyimpanan daya sekunder.
* [cite_start]**📡 Komunikasi Data MQTT:** Transmisi data telemetri yang ringan dan hemat bandwidth berbasis broker Mosquitto[cite: 35, 66].
* [cite_start]**🧠 Arsitektur Terdistribusi:** Sistem *distributed* (multi-node) bertenaga ESP32 yang mampu melakukan pemrosesan lokal (*edge computing*)[cite: 64, 87].

---

## ⚙️ Logika Utama (Simplified)

```text
// Kontrol Irigasi Otomatis
IF tanah_kering AND air_cukup AND tidak_hujan THEN [cite: 94]
    nyalakan_valve() [cite: 94]
ELSE
    matikan_valve() [cite: 96]
ENDIF

// Proteksi Beban Listrik
IF daya > batas_maksimal THEN
    matikan_listrik_via_relay()
ENDIF
