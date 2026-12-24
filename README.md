# Sistem Autentikasi Keamanan Pintu Berbasis Pola Ketukan (ESP32, FreeRTOS & TinyML)

**Tugas Besar Sistem Tertanam — S1 Teknik Elektro, Telkom University**

Prototipe sistem pengunci pintu berbasis pola ritme ketukan sentuh (*knock pattern*) yang berjalan secara lokal (*on-device*) menggunakan mikrokontroler **ESP32**, dijadwalkan secara *real-time* dengan **FreeRTOS**, dan mengklasifikasikan pola ketukan menggunakan model **TinyML**.

## Anggota Tim

| Nama Lengkap | NIM | Peran |
| Bagas Mandala Putra Mianta | 101022400267 | *Project Lead* & Perangkat Lunak FreeRTOS (arsitektur *task*, `xModelMutex`, NVS Flash, kontrol Serial) |
| Ammar Haekal Zimraan | 101022400085 | Perangkat Keras & Simulasi Wokwi (ESP32, sensor TTP223, relay, LED, *buzzer*, catu daya, pengujian fisik) |
| Najhan Fikri | 101022400116 | TinyML, Pengujian & Dokumentasi (dataset pola ketukan, pelatihan/evaluasi model TinyML, dokumentasi repo & laporan) |

## Latar Belakang Singkat

Kunci fisik dan kode PIN rentan hilang, diduplikasi, atau diintip (*shoulder surfing*), sementara biometrik sidik jari atau pengenalan wajah relatif lebih mahal. Sistem ini menghadirkan autentikasi pintu terjangkau berbasis ritme ketukan sentuh tanpa ketergantungan internet, ditujukan untuk kamar kos, rumah tinggal, atau laboratorium/kantor skala kecil.

## Fitur Utama

- **Pola ketukan variabel (2–8 ketukan)** dengan *timeout* diam 1.200 ms dan *zero-padding*.
- **Inferensi lokal (TinyML)** langsung di ESP32 untuk mengklasifikasikan pola valid vs. ditolak.
- **Pendaftaran & reset pola kustom** melalui perintah Serial (`rekam` dan `reset`) yang dilindungi `xModelMutex`.
- **Penyimpanan non-volatil** menggunakan *NVS Flash* internal ESP32.
- **Penguncian ulang otomatis (*auto-relock*)** selama 3 detik ± 0,2 detik serta alarm *buzzer* untuk akses ditolak.

## Arsitektur *Task* FreeRTOS

| Nama *Task* | Peran Utama | Jenis Pemicu | Batasan Waktu (*Deadline*) |
| `TaskKnockCapture` | Menangkap *timestamp* ketukan, *debounce*, membentuk vektor interval, mengirim ke `Queue` | Berbasis kejadian (*event-driven*) | *Hard*: ≤ 20 ms per pulsa |
| `TaskTinyMLInference` | Mengambil `xModelMutex`, menjalankan inferensi TinyML lokal, mengirim keputusan ke `Queue` aktuator | Berbasis kejadian (*event-driven*) | *Soft*: ≤ 100 ms (target ≤ 50 ms) |
| `TaskDoorActuator` | Mengendalikan relay/solenoid, LED hijau, LED merah, dan *buzzer* | Berbasis kejadian (*event-driven*) | *Hard*: respons ≤ 200 ms, *auto-relock* 3 s ± 0,2 s |
| `TaskSerialControl` | Menangani perintah `rekam`, `reset`, dan diagnostik UART/Serial ke NVS Flash | Berbasis kejadian (*event-driven*) | *Best-effort*: target ≤ 1.000 ms |
| `TaskSystemMonitor` | Memantau *free heap*, status *lockout*, dan *heartbeat* sistem | Periodik (1.000 ms / 1 Hz) | Non-kritis (toleransi *jitter* 200 ms) |

## Pemetaan Perangkat Keras & Pin ESP32

| Komponen | Pin ESP32 | Catatan Simulasi Wokwi |
| Sensor sentuh kapasitif TTP223 | GPIO 4 | Dipetakan ke *pushbutton* + resistor *pull-down* 10 kΩ |
| Modul relay 1-*channel* 5 V + solenoid 12 V | GPIO 16 | Relay + LED hijau indikator |
| LED merah + resistor 220 Ω | GPIO 17 | Indikator akses ditolak |
| *Buzzer* aktif | GPIO 18 | Alarm audio saat akses ditolak |

## Rencana Struktur Repositori

```
.
├── README.md        # Deskripsi proyek, anggota tim, dan dokumentasi utama
├── docs/            # Proposal 1 halaman, diagram blok, dan laporan akhir
├── wokwi/           # Konfigurasi diagram.json dan simulasi awal Wokwi
├── firmware/        # Kode sumber ESP32 (FreeRTOS & NVS Flash)
└── model/           # Dataset pola ketukan dan skrip/model TinyML
```

## Rencana Pengembangan (AI/IoT)

- Peningkatan model *Edge AI* menuju 1D CNN ringan (50 Hz) terkuantisasi (`int8`) di *Edge Impulse* untuk toleransi variasi tempo manusia.
- Fitur opsional IoT: *access log* dan notifikasi peringatan dini berbasis MQTT atau web lokal saat terdeteksi ≥ 3 percobaan gagal berturut-turut.
