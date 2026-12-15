# Muse Manager

Aplikasi Android untuk mengelola banyak akun muse.ai dalam satu tempat, dengan
proxy terpisah per akun dan sesi yang tidak saling bocor.

**Versi:** 17.0.0 (versionCode 17)
**Ukuran:** 2,4 MB
**Minimum:** Android 7.0 (API 24)
**Target:** Android 15 (API 35)

> ## ⚠️ WAJIB BACA
>
> **Download APK ini HANYA dari sumber resmi kami** (Telegram / GitHub / Facebook
> yang tercantum di bawah).
>
> **Kami TIDAK BERTANGGUNG JAWAB** jika kalian mendownload dari pihak lain,
> grup sebelah, link share, atau situs APK modifikasi. APK dari luar sumber kami
> **tidak dijamin keasliannya**, bisa saja sudah disisipi malware, pencuri
> kredensial, atau kode yang mengambil alih akun kalian.
>
> Sebelum install, **selalu cocokkan checksum** file kalian dengan yang ada di
> dokumen ini. Kalau beda satu karakter pun — **jangan install.**

<img src="./result.jpg" width="320" alt="Hasil">


---

## Download

Ambil APK **hanya** dari salah satu kanal resmi berikut:

| Kanal | Alamat |
|---|---|
| Telegram | https://t.me/airdropdiggerid |
| GitHub | https://github.com/henarimualimin |
| Facebook | https://www.facebook.com/hendrik.mualimin.1 |

### Verifikasi keaslian APK

Sebelum install, cocokkan checksum file yang kamu download:

```
Nama file : MuseWebViewManager-v17.apk
Ukuran    : 2.516.161 bytes (2,4 MB)

MD5       : b32df1b7cc75952ebc75613564dbf7da
SHA-256   : cda32962823417593ff7d06761e247cb1e5ba5dc9693d318b56bdbc2daa34458
```

**Cara cek di Windows** (PowerShell):
```powershell
Get-FileHash .\MuseWebViewManager-v17.apk -Algorithm SHA256
```

**Cara cek di Android** (Termux):
```bash
sha256sum MuseWebViewManager-v17.apk
```

Kalau hash-nya **beda**, jangan install. File itu bukan dari kami.

### Tanda tangan aplikasi

```
DN            : CN=Muse Manager, O=Personal, L=Jakarta, C=ID
Skema         : APK Signature Scheme v2
Algoritma     : RSA 2048-bit
SHA-256 cert  : f1335b3ce37ec4778aa9c0da3e15289818e3973866bda42ec50a3ec370d1f4d1
```

Kalau ada pihak lain yang memodifikasi APK ini, tanda tangannya berubah dan
Android akan menolak update. Jadi versi modifikasi tidak bisa menimpa versi asli.

---

## Apa yang dilakukan aplikasi ini

- Menyimpan banyak akun muse.ai dalam satu aplikasi
- Tiap akun punya profil WebView sendiri: cookie, localStorage, dan IndexedDB
  terpisah — sesi antar akun tidak tercampur
- Proxy bisa diatur per akun (default, satu per akun)
- Sesi akun tetap hidup saat berpindah akun, tidak dimuat ulang
- Bar tipis di atas menampilkan IP keluar yang sedang aktif

## Apa yang TIDAK dilakukan

- Tidak mengumpulkan data pengguna
- Tidak ada iklan, tidak ada SDK pelacak
- Tidak mengirim apa pun ke server selain muse.ai dan api.ipify.org
  (ipify hanya dipakai untuk menampilkan IP di bar atas)
- Tidak butuh root, tidak butuh akses kamera/lokasi/kontak

---

## Cara pakai singkat

Buka menu **Tutorial** di dalam aplikasi untuk panduan lengkap.

1. **Tambah akun** — tap ikon `+`, isi nama, simpan
2. **Isi proxy** — menu akun → Edit → isi host, port, username, password
   (username/password boleh kosong untuk proxy tanpa auth)
3. **Buka muse** — tap nama akun, login seperti biasa
4. **Pindah akun** — tap akun lain, sesi sebelumnya tetap hidup

### Format file proxy TXT (opsional)

Kalau punya banyak proxy, bisa diimpor lewat menu **Batch Proxy (TXT)**.
Satu proxy per baris, format yang diterima:

```
host:port
host:port:user:pass
user:pass@host:port
http://user:pass@host:port
socks5://host:port
```

Proxy masuk ke **katalog** dulu — tidak dipasang otomatis. Kamu yang memilih
proxy mana untuk akun mana.

---

## Izin yang diminta

Cuma dua:

```
INTERNET              → memuat muse.ai
ACCESS_NETWORK_STATE  → mendeteksi koneksi putus
```

Tidak ada akses kamera, mikrofon, lokasi, kontak, SMS, atau penyimpanan.

---

## Pertanyaan umum

**Apakah ini virus?**
Bukan. Tidak ada library native, tidak ada SDK pelacak, tidak ada JavaScript
bridge, tidak ada eksekusi shell. Hanya 2 izin. APK ditandatangani dengan benar.

**Kenapa akun saya tidak bisa login bersamaan di banyak tab?**
Di dalam satu aplikasi, proxy bersifat global per proses. Satu akun aktif =
satu proxy aktif. Pindah akun akan mengganti proxy.

**Kenapa IP saya berubah-ubah?**
Kalau memakai proxy rotating (misalnya residential), IP keluar memang berganti
tiap koneksi baru. Ini normal. Dalam satu koneksi yang masih hidup, IP tetap sama.

**Muncul banner kuning di atas?**
HP kamu tidak mendukung WebView multi-profile. Sesi akan dibersihkan tiap
ganti akun, tapi beberapa akun tidak bisa login bersamaan. Coba update
**Android System WebView** di Play Store.

**Proxy gagal, kenapa tidak pindah ke koneksi langsung?**
Memang disengaja. Kalau proxy gagal, halaman dibiarkan gagal supaya IP asli
kamu tidak bocor. Ganti proxy sendiri lewat menu akun.

**Artinya pesan error di bar IP:**

| Pesan | Arti |
|---|---|
| `TRAFFIC_EXHAUSTED` | Kuota proxy habis |
| `NO_USER` | Username/password proxy salah |
| `TIMEOUT` | Proxy tidak merespons |
| `CONNECTION_FAILED` | Proxy mati atau port salah |

---

## Catatan penting

**Aplikasi ini membungkus muse.ai untuk penggunaan multi-akun.** Secara teknis
aman dari malware, tapi penggunaan banyak akun bisa melanggar Ketentuan Layanan
muse.ai. Risiko akun ditanggung pengguna.

**WebView di aplikasi ini tidak dibatasi hanya ke muse.ai.** Alamat http/https
lain juga bisa dibuka. Aplikasi ini bukan browser aman untuk anak.

**Kredensial proxy disimpan lokal di perangkat** (tidak dienkripsi). Jangan
bagikan HP dalam keadaan di-root ke orang lain.

---

## Penafian / Disclaimer

### Tentang sumber download

**Kami TIDAK BERTANGGUNG JAWAB** atas segala kerugian yang timbul jika kalian
mendownload, install, atau menggunakan APK Muse Manager dari sumber selain
yang resmi kami cantumkan di dokumen ini.

Sumber resmi kami **hanya** tiga:

```
https://t.me/airdropdiggerid
https://github.com/henarimualimin
https://www.facebook.com/hendrik.mualimin.1
```

Selain dari tiga alamat itu — **bukan dari kami.** Kami tidak mengelola,
tidak memverifikasi, dan tidak menjamin keamanan APK yang beredar di tempat lain.

**Risiko download dari sumber tidak resmi:**

- APK bisa sudah dimodifikasi dan disisipi malware
- Kredensial proxy dan akun kalian bisa dicuri
- APK bisa meminta izin tambahan yang tidak ada di versi asli
- APK bisa mengirim data kalian ke server pihak ketiga
- APK tidak bisa di-update dengan versi asli kami (tanda tangan berbeda)

**Cara melindungi diri:** cocokkan SHA-256 file kalian dengan checksum di
bagian "Verifikasi keaslian APK" di atas. Kalau berbeda, **hapus file itu**
dan download ulang dari sumber resmi.

### Tentang penggunaan aplikasi

- Aplikasi ini alat bantu teknis. Cara dan tujuan pemakaian sepenuhnya
  tanggung jawab pengguna.
- Penggunaan banyak akun pada muse.ai **mungkin melanggar Ketentuan Layanan
  muse.ai**. Risiko penangguhan atau penghapusan akun ditanggung pengguna
  sendiri. Kami tidak bertanggung jawab atas akun yang terkena sanksi.
- Kredensial proxy disimpan **lokal di perangkat** dalam bentuk tidak
  terenkripsi. Jangan root HP kalian jika tidak paham risikonya, dan jangan
  bagikan HP ke orang lain dalam keadaan di-root.
- Layanan proxy pihak ketiga (BestProxy, Kanari, dan sejenisnya) berada di
  luar kendali kami. Kuota habis, IP diblokir, atau layanan tutup bukan
  tanggung jawab kami.
- Aplikasi ini bukan browser aman untuk anak. WebView di dalamnya juga bisa
  membuka alamat http/https lain di luar muse.ai.

### Tentang dokumen ini

README ini disertakan apa adanya. Checksum dan tanda tangan di dalamnya
berlaku untuk **build v17 saja**. Kalau kami merilis versi baru, checksum
akan berubah dan dokumen ini akan diperbarui.

---

## Riwayat versi

| Versi | Perubahan |
|---|---|
| 17 | Shifter Mode dihapus, diganti menu Tutorial in-app |
| 16 | Perbaikan kebocoran sesi: pembersihan cookie/localStorage saat profil gagal dipasang |
| 15 | Proxy gateway ber-auth boleh dipakai banyak akun; proxy IP tetap tetap 1 akun |
| 14 | Bar IP menampilkan alasan gagal; tidak ada fallback ke koneksi langsung |
| 13 | LocalProxyBridge untuk proxy ber-auth (Proxy-Authorization upstream) |
| 12 | Hapus total fallback direct; bar IP samar di atas |
| 11 | Judul toolbar mengikuti nama akun |
| 10 | Katalog proxy per akun dengan status pemakaian |
| 9 | Parser TXT multi-format |
| 1–8 | Fondasi: multi-akun, tema navy+gold, cache WebView |

---

## Dukungan

Pertanyaan, laporan bug, atau permintaan fitur:

- Telegram: https://t.me/airdropdiggerid
- GitHub: https://github.com/henarimualimin

---

*Dokumen ini disertakan bersama APK. Jangan dihapus saat redistribusi.*

---

Jika kamu mengunggah ulang dokumen ini, sertakan sumber aslinya:
**https://github.com/henarimualimin**
