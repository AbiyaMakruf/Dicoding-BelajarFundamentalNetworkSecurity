# Dicoding - Belajar Fundamental Network Security

## Penilaian Proyek

Repositori ini mendokumentasikan proyek submission untuk kelas Dicoding **Belajar Fundamental Network Security**. Seluruh kriteria pada **Submission Awal (Fase 1)** telah dipenuhi hingga predikat tertinggi **Bintang 5 / Advanced (4.0 Poin)**.

[![Wireshark](https://img.shields.io/badge/Wireshark-4.6.x-1679A7?logo=wireshark&logoColor=white)](https://www.wireshark.org/)
[![OpenSSL](https://img.shields.io/badge/OpenSSL-4.x-721412?logo=openssl&logoColor=white)](https://www.openssl.org/)
[![Network Security](https://img.shields.io/badge/Domain-Network%20Security-0F4C81)](#)
[![Status: Bintang 5](https://img.shields.io/badge/Rating-Bintang%205%20(Advanced)-success)](#pemenuhan-kriteria-penilaian-bintang-5--advanced)

### Bukti Penilaian Submission Awal (Bintang 5)

![Bukti Penilaian Submission Awal](readme/nilai-submission-1.png)

---

## Deskripsi Project

Proyek ini disusun dalam skenario simulasi sebagai **Junior Network Security Analyst** pada **PT Antarkita Logistik Nusantara (Antarkita)** untuk menyusun laporan penilaian keamanan jaringan komprehensif berbasis *evidence pack* resmi kelas (tanpa menyentuh jaringan atau perangkat milik pihak lain).

> [!NOTE]
> Repositori ini memuat **hasil akhir pengerjaan submission** (`laporan-fase-1.pdf`, `worksheet-submission-1.xlsx`, dan `bukti-k3/`) serta bukti kelulusan Bintang 5. Demi menjaga integritas akademik Dicoding dan keamanan kunci, **detail soal/instruksi, kunci privat RSA, serta resource *evidence pack* asli** (`sertifikat/`, `wlan/`, `firmware/`, `profil-antarkita.pdf`, dan `rekaman-hub-gudang.pcapng`) **tidak** dipublikasikan di repositori ini.

### Cakupan Submission Awal: Analisis Risiko dan Kerentanan Jaringan
1. **Kriteria 1 — Register Aset dan Risiko (Advanced, 4/4 pts):** Pemetaan 12 aset jaringan dengan pemisahan tegas antara *Vulnerability* dan *Threat*, penilaian $T \times V \rightarrow \text{Likelihood}$, pemetaan *Risk Matrix*, penentuan 5 prioritas risiko teratas sesuai *tie-breaker*, pemetaan kontrol dari Katalog Kontrol, serta keterkaitan insiden (`INS-1`, `INS-2`, `INS-3`) dan `ID Risiko` lintas kriteria.
2. **Kriteria 2 — Analisis Kerentanan Protokol Lalu Lintas (Advanced, 4/4 pts):** Analisis paket rekaman hub gudang (`rekaman-hub-gudang.pcapng`) menggunakan **Wireshark 4.x** dan `tshark` lintas 4 kelompok protokol (L2/L3, TCP/UDP, DNS, dan aplikasi tanpa enkripsi), identifikasi perangkat asing via menu `Statistics`, serta pemetaan posisi penyerang, aspek CIA, lapisan pertahanan, dan kontrol mitigasi.
3. **Kriteria 3 — Audit Penerapan Kriptografi (Advanced, 4/4 pts):** Audit sertifikat X.509 (`portal.crt`, `wms.crt`, `mail.crt`) terhadap tanggal acuan **1 Desember 2026** (masa berlaku, penerbit, panjang kunci, algoritma tanda tangan, dan uji rantai `openssl verify`), verifikasi integritas SHA-256 berkas firmware terhadap `SHA256SUMS`, serta demonstrasi penandatanganan & verifikasi *digital signature* RSA (`Verified OK`) beserta justifikasi pemilihan *Digital Signature* dibanding *HMAC*.
4. **Kriteria 4 — Audit & Standar Konfigurasi WLAN (Advanced, 4/4 pts):** Audit 7 butir keamanan WLAN pada 2 lokasi AP (14 status lengkap dengan rujukan nomor baris 1-based), identifikasi *Evil Twin AP* dari hasil survei SSID, penyusunan standar WLAN sesuai kebutuhan perangkat (`Staf`, `Scanner`, `Tamu` + 4 butir wajib), dan urutan transisi perbaikan berbasis kategori risiko Kriteria 1.

---

## Daftar Isi

- [Struktur Repositori](#struktur-repositori)
- [Alur Metodologi Analisis (Submission Awal)](#alur-metodologi-analisis-submission-awal)
- [Pemenuhan Kriteria Penilaian (Bintang 5 / Advanced)](#pemenuhan-kriteria-penilaian-bintang-5--advanced)
- [Ringkasan Teknis & Perintah Pengujian](#ringkasan-teknis--perintah-pengujian)
- [Ketentuan Berkas Submission](#ketentuan-berkas-submission)
- [Submission Akhir](#submission-akhir)

---

## Struktur Repositori

```text
Dicoding-BelajarFundamentalNetworkSecurity/
├── .gitignore                                                  # Mengabaikan detail soal, evidence pack, & kunci privat
├── README.md                                                   # Dokumentasi lengkap proyek & pemenuhan kriteria Advanced
├── readme/
│   └── nilai-submission-1.png                                  # Bukti penilaian Bintang 5 Submission Awal Dicoding
└── submission-1/
    └── submission-saya/
        └── submission/                                         # Hasil akhir Submission Awal (Bintang 5)
            ├── laporan-fase-1.pdf                              # Laporan analisis risiko & kerentanan jaringan
            ├── worksheet-submission-1.xlsx                     # Worksheet hasil penilaian (8 lembar terisi)
            └── bukti-k3/                                       # Bukti kriptografi Advanced Kriteria 3 (tanpa kunci privat)
                ├── publik-abiyamf.pem                          # Kunci publik RSA
                ├── firmware-abiyamf.sig                        # Tanda tangan digital firmware
                └── hasil-verify.txt                            # Hasil verifikasi openssl verify
```

### Daftar Berkas Submission Awal

- [`laporan-fase-1.pdf`](submission-1/submission-saya/submission/laporan-fase-1.pdf) — Laporan akhir Fase 1 lengkap dengan screenshot analisis.
- [`worksheet-submission-1.xlsx`](submission-1/submission-saya/submission/worksheet-submission-1.xlsx) — Worksheet berisi seluruh 8 lembar penilaian (Kriteria 1–4).
- [`bukti-k3/publik-abiyamf.pem`](submission-1/submission-saya/submission/bukti-k3/publik-abiyamf.pem) — Kunci publik RSA untuk verifikasi tanda tangan firmware.
- [`bukti-k3/firmware-abiyamf.sig`](submission-1/submission-saya/submission/bukti-k3/firmware-abiyamf.sig) — Berkas tanda tangan digital SHA-256 atas firmware AP kantor.
- [`bukti-k3/hasil-verify.txt`](submission-1/submission-saya/submission/bukti-k3/hasil-verify.txt) — Keluaran `openssl verify` rantai sertifikat & tanda tangan firmware.
- [`readme/nilai-submission-1.png`](readme/nilai-submission-1.png) — Bukti penilaian Bintang 5 dari reviewer Dicoding.

---

## Alur Metodologi Analisis (Submission Awal)

```mermaid
flowchart TD
    EP["Evidence Pack Resmi\n(Profil, PCAPNG, Sertifikat, Firmware, WLAN)"]

    EP --> K1["Kriteria 1: Register Aset & Risiko\n- 12 Aset (R-A01 s.d. R-A12)\n- T x V -> Likelihood & Risk Matrix\n- Top 5 Prioritas + Katalog Kontrol"]
    EP --> K2["Kriteria 2: Analisis Traffic Wireshark\n- Display Filter & Displayed Count\n- L2/L3, TCP/UDP, DNS, Plaintext App\n- Identifikasi Perangkat Asing (Statistics)"]
    EP --> K3["Kriteria 3: Audit Kriptografi OpenSSL\n- X.509 Subject, Issuer, Dates, Key & Algo\n- Chain Verify & SHA-256 Firmware\n- RSA Sign & Verify (Verified OK)"]
    EP --> K4["Kriteria 4: Audit & Standar WLAN\n- 14 Status Audit (AP Kantor & AP Gudang)\n- Deteksi Evil Twin AP dari Survei SSID\n- Standar SSID, PMF, & Urutan Transisi"]

    K1 -->|"ID Risiko (R-A01..R-A12)"| K2
    K1 -->|"ID Risiko (R-A01..R-A12)"| K3
    K1 -->|"ID Risiko & Urutan Transisi"| K4

    K2 --> RPT["Deliverable Submission (ZIP <= 25 MB)\n- laporan-fase-1.pdf\n- worksheet-submission-1.xlsx\n- bukti-k3/ (tanpa kunci privat)"]
    K3 --> RPT
    K4 --> RPT
```

---

## Pemenuhan Kriteria Penilaian (Bintang 5 / Advanced)

| Kriteria | Fokus Kompetensi | Ringkasan Pencapaian (Level Advanced) | Skor |
| :--- | :--- | :--- | :---: |
| **Kriteria 1** | Register Aset & Risiko Jaringan | 12/12 aset terpetakan (`R-A01`–`R-A12`), skor T/V/I akurat sesuai aturan skor tertinggi, 4 domain, insiden `INS-1`/`INS-2`/`INS-3`, Top 5 `Prioritas Risiko` sesuai *tie-breaker* + kode kontrol, dan referensi `ID Risiko` di K2–K4. | **4 / 4 pts** |
| **Kriteria 2** | Analisis Lalu Lintas Hub Gudang | 6 temuan nyata lintas 4 kelompok protokol (ARP Spoofing, TCP SYN Flood, DNS AXFR, Telnet, FTP, HTTP Basic Auth), seluruh *display filter* & angka `Displayed` terverifikasi Wireshark/`tshark`, perangkat asing teridentifikasi via `Statistics`. | **4 / 4 pts** |
| **Kriteria 3** | Audit Penerapan Kriptografi | Audit 3 sertifikat per 1 Des 2026 termasuk deteksi kunci/algoritma lemah (RSA 1024 + SHA-1), uji rantai `openssl verify`, audit SHA-256 3 firmware, penandatanganan & verifikasi RSA (`Verified OK`), serta analisis *Digital Signature* vs *HMAC*. | **4 / 4 pts** |
| **Kriteria 4** | Audit & Standar Keamanan WLAN | 14/14 status audit AP kantor & gudang dengan rujukan nomor baris 1-based, pemetaan ancaman WLAN, identifikasi *Evil Twin AP*, standar SSID (`Staf`, `Scanner`, `Tamu` + PMF), 4 butir wajib semua AP, dan urutan transisi sesuai risiko K1. | **4 / 4 pts** |

---

## Ringkasan Teknis & Perintah Pengujian

### 1. Kebutuhan Tools
- **Wireshark 4.x** (termasuk `tshark` untuk verifikasi *display filter*).
- **OpenSSL** (via Git Bash / MSYS2 di Windows atau terminal Linux/macOS).
- **Microsoft Excel / LibreOffice Calc** & **Microsoft Word / LibreOffice Writer** untuk menyusun worksheet dan ekspor laporan PDF.

### 2. Contoh Perintah Verifikasi OpenSSL (Kriteria 3)

```bash
# Memeriksa subject, issuer, dan masa berlaku sertifikat
openssl x509 -in sertifikat/<berkas>.crt -noout -subject -issuer -dates

# Memeriksa panjang kunci publik dan algoritma tanda tangan
openssl x509 -in sertifikat/<berkas>.crt -noout -text | grep -E "Public-Key:|Signature Algorithm"

# Menguji rantai kepercayaan sertifikat terhadap Root CA dan Intermediate CA
openssl verify -CAfile sertifikat/root-ca.crt -untrusted sertifikat/intermediate.crt sertifikat/<berkas>.crt

# Menghitung hash SHA-256 berkas firmware dan membandingkan dengan SHA256SUMS
openssl dgst -sha256 firmware/*.bin
cat firmware/SHA256SUMS

# Membuat pasangan kunci RSA 2048-bit (simpan kunci privat di luar folder submission!)
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out ../private-keys/privat-<username>.pem
openssl pkey -in ../private-keys/privat-<username>.pem -pubout -out bukti-k3/publik-<username>.pem

# Menandatangani firmware dan memverifikasi tanda tangan hingga muncul "Verified OK"
openssl dgst -sha256 -sign ../private-keys/privat-<username>.pem -out bukti-k3/firmware-<username>.sig firmware/ap-kantor-v3.1.0.bin
openssl dgst -sha256 -verify bukti-k3/publik-<username>.pem -signature bukti-k3/firmware-<username>.sig firmware/ap-kantor-v3.1.0.bin
```

### 3. Contoh Pemeriksaan Nomor Baris Konfigurasi WLAN (Kriteria 4)

```bash
# Menampilkan isi berkas konfigurasi & survei dengan nomor baris 1-based (termasuk komentar)
nl -ba wlan/konfigurasi-ap-kantor.txt
nl -ba wlan/konfigurasi-ap-gudang.txt
nl -ba wlan/survei-ssid-gudang.csv
```

---

## Ketentuan Berkas Submission

Struktur arsip ZIP (maksimal **25 MB**) yang dikirimkan pada platform Dicoding untuk level **Advanced**:
- `laporan-fase-1.pdf` — Laporan akhir dari templat resmi (tanpa halaman *Cara Memakai Templat Ini* dan tanpa teks petunjuk), dilengkapi screenshot Wireshark & OpenSSL asli yang terbaca jelas.
- `worksheet-submission-1.xlsx` — Seluruh 8 lembar terisi lengkap tanpa mengubah nama lembar maupun nama kolom.
- `bukti-k3/` — Memuat `publik-<username>.pem`, `firmware-<username>.sig`, dan berkas keluaran `openssl verify`.

> [!CAUTION]
> **Kunci privat (`privat-<username>.pem`) tidak boleh pernah disertakan** di dalam folder `bukti-k3/`, arsip ZIP submission, maupun repositori GitHub.

---

## Submission Akhir

*(Akan diperbarui setelah pengerjaan dan penilaian Submission Akhir kelas Belajar Fundamental Network Security selesai.)*
