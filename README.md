# RoboChat iOS (Native Swift + WKWebView)

Struktur proyek iOS native untuk aplikasi **RoboChat**, siap pakai dan dapat dibuka langsung menggunakan **Xcode** di macOS.

Proyek ini menggunakan **Metode A (Native Swift + WKWebView)** dengan konfigurasi penuh untuk mendukung:
- **Audio & Video Call (WebRTC)**: Izin kamera & mikrofon otomatis via `WKUIDelegate` (`requestMediaCapturePermissionFor`).
- **Background Audio & VoIP**: Konfigurasi `UIBackgroundModes` dan `AVAudioSession` agar panggilan tetap aktif saat layar dikunci atau beralih aplikasi.
- **Upload Gambar, Video & File**: Integrasi pemilih kamera dan Photo Library bawaan iOS.
- **Deteksi Lokasi**: Izin `NSLocationWhenInUseUsageDescription` untuk fitur pencarian teman berdasarkan wilayah/terdekat.
- **Penanganan URL Eksternal**: Otomatis membuka link `tel:`, `mailto:`, `sms:`, dan `whatsapp:`.
- **Indikator Loading & Layar Offline**: UI native modern dengan tombol "Coba Lagi" jika koneksi internet terputus.
- **Brand & Desain Native**: Menggunakan warna aksen RoboChat `#6200EE` dan logo aplikasi universal 1024x1024.

---

## 📁 Struktur Folder Proyek iOS

```text
ios/
├── README.md                                  <- Panduan instalasi dan build
├── RoboChat.xcodeproj/
│   └── project.pbxproj                        <- File proyek konfigurasi Xcode
└── RoboChat/
    ├── AppDelegate.swift                      <- Konfigurasi AVAudioSession (Speaker & Mic)
    ├── SceneDelegate.swift                    <- Pengaturan Scene UI & Window
    ├── ViewController.swift                   <- Engine Utama WKWebView + WebRTC Handler
    ├── Info.plist                             <- Pengaturan izin & permission iOS
    ├── Base.lproj/
    │   ├── LaunchScreen.storyboard            <- Splash screen awal saat aplikasi dibuka
    │   └── Main.storyboard                    <- Antarmuka utama aplikasi
    └── Assets.xcassets/
        ├── Contents.json
        ├── AccentColor.colorset/              <- Warna aksen ungu (#6200EE)
        └── AppIcon.appiconset/                <- Icon aplikasi 1024x1024 (RoboChat)
```

---

## 🛠️ Persyaratan Sistem

1. **Komputer macOS**:
   - MacBook / Mac Mini / iMac dengan macOS Monterey (12.0) atau lebih baru.
   - Alternatif jika tidak punya Mac fisik: MacinCloud, macOS Virtual Machine, atau Hackintosh.
2. **Xcode**:
   - Xcode 14.0 atau lebih baru (dapat diunduh gratis dari Mac App Store).
3. **Apple ID**:
   - Akun Apple ID biasa (gratis, tidak perlu akun Developer berbayar $99/tahun untuk menginstal dan menguji di iPhone sendiri).
4. **Perangkat Target**:
   - iPhone / iPad dengan iOS 15.0 atau lebih baru, ATAU iOS Simulator di Xcode.

---

## 🚀 Langkah-langkah Membuka & Menjalankan di Xcode

### 1. Buka Proyek di Xcode
1. Salin seluruh folder `ios/` ke komputer Mac Anda.
2. Klik dua kali pada file `RoboChat.xcodeproj` (atau klik kanan -> *Open with Xcode*).

### 2. Atur Signing & Akun Pengembang (Gratis)
1. Di panel kiri Xcode (Project Navigator), klik file paling atas berlogo biru: **RoboChat**.
2. Pilih Target **RoboChat** di kolom tengah.
3. Klik tab **Signing & Capabilities**.
4. Centang kotak **Automatically manage signing**.
5. Pada pilihan **Team**:
   - Klik dropdown lalu pilih akun Apple ID Anda (jika belum ada, klik *Add Account...* lalu login dengan Apple ID gratis Anda).
6. Pada kolom **Bundle Identifier**:
   - Jika `com.robochat.app` bentrok dengan akun lain, ubah sedikit menjadi unik, misalnya: `com.namaanda.robochat`.

### 3. Jalankan di iOS Simulator (Pengujian Cepat)
1. Di bagian atas Xcode (sebelah tombol tombol *Play/Run* ▶), pilih target simulator, misalnya: **iPhone 15 Pro** atau **iPhone 14**.
2. Tekan tombol **Run (▶)** atau shortcut keyboard `Cmd + R`.
3. Xcode akan mengompilasi kode Swift dan membuka iOS Simulator dengan aplikasi RoboChat yang langsung terhubung ke server `https://chatme.pinterbareng.my.id/`.

### 4. Jalankan Langsung di iPhone Fisik (Untuk Test Video Call & Kamera)
1. Hubungkan iPhone Anda ke Mac menggunakan kabel USB / Lightning / Type-C.
2. Buka kunci layar iPhone Anda dan pilih **"Trust This Computer"** jika muncul pop-up di iPhone.
3. Di Xcode, buka menu bar: **Window -> Devices and Simulators**, pastikan iPhone Anda terdeteksi.
4. Di bagian atas Xcode, pilih iPhone fisik Anda sebagai target run.
5. Tekan tombol **Run (▶)** (`Cmd + R`).
6. **Jika muncul peringatan "Untrusted Developer" di iPhone saat pertama dibuka**:
   - Di iPhone Anda, buka **Settings (Pengaturan)** -> **General (Umum)** -> **VPN & Device Management (Manajemen VPN & Perangkat)**.
   - Di bawah *Developer App*, ketuk nama Apple ID Anda, lalu ketuk **Trust "Apple Development: ..."**.
   - Kembali ke layar beranda iPhone dan buka aplikasi RoboChat!

---

## 📦 Cara Build File `.ipa` (Instalasi / Distribusi)

Untuk membuat file paket `.ipa` untuk didistribusikan:

1. Di bagian atas Xcode, pilih target destination: **Any iOS Device (arm64)**.
2. Di menu bar atas Xcode, pilih **Product -> Archive**.
3. Tunggu hingga proses build selesai. Jendela **Organizer** akan otomatis terbuka.
4. Pilih archive terbaru lalu klik tombol **Distribute App** di sebelah kanan.
5. Pilih metode distribusi:
   - **Development** / **Ad Hoc**: Untuk diinstal langsung ke iPhone tertentu atau via tools seperti AltStore / Sideloadly / 3uTools.
   - **App Store Connect**: Jika Anda memiliki akun Apple Developer Program berbayar ($99/thn) untuk diunggah ke TestFlight atau App Store publik.
6. Ikuti langkah wizard hingga file `.ipa` berhasil diexport ke folder Mac Anda.

---

## ⚙️ Fitur Teknis & Keamanan yang Sudah Terkonfigurasi

| Fitur | Status | File Implementasi |
|---|---|---|
| **WebRTC Video & Audio Call** | Terkonfigurasi & Aktif | `ViewController.swift` (`requestMediaCapturePermissionFor`) |
| **Izin Kamera (`NSCameraUsageDescription`)** | Siap | `Info.plist` |
| **Izin Mikrofon (`NSMicrophoneUsageDescription`)** | Siap | `Info.plist` |
| **Izin Galeri Foto (`NSPhotoLibraryUsageDescription`)** | Siap | `Info.plist` |
| **Izin Lokasi (`NSLocationWhenInUseUsageDescription`)** | Siap | `Info.plist` |
| **Latar Belakang Panggilan (Background Audio)** | Aktif | `AppDelegate.swift` (`AVAudioSession`), `Info.plist` (`audio`, `voip`) |
| **Target URL Produksi** | `https://chatme.pinterbareng.my.id/` | `ViewController.swift` |
| **Penanganan Error Koneksi (Offline View)** | Native UI dengan tombol Retry | `ViewController.swift` |
| **App Transport Security (ATS)** | HTTPS Enforced | `Info.plist` |
