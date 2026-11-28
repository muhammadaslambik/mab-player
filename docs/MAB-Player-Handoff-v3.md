# MAB-Player — Dokumen Serah Terima v3 (menggantikan v2)

> Baca seluruh dokumen ini sebelum menjawab. Tujuan: melanjutkan proyek tanpa
> mengulang pekerjaan dan tanpa mengulang kesalahan yang sudah terjadi.
> Diperbarui pada 8 November 2026. Bagian 0–2 wajib dibaca; sisanya referensi.

## 0. Aturan kerja (dari pengalaman sesi sebelumnya)

1. **Bahasa Indonesia** untuk semua penjelasan. Identifier kode bahasa Inggris.
2. **Sumber kebenaran = kode di komputer pengguna / GitHub**, bukan patch lama di chat.
   Sebelum menulis ulang file yang belum pernah dilihat, **minta isinya** (VS Code:
   Ctrl+A, Ctrl+C, tempel di chat). Jangan menulis dari ingatan. `web_fetch` tidak bisa
   membuka folder/file GitHub (ROBOTS_DISALLOWED).
3. Claude **tidak bisa mengompilasi Flutter** di sandbox. Jangan menyatakan sesuatu
   "sudah berfungsi" sebelum pengguna mengonfirmasi. Minta `flutter analyze` setelah tiap patch.
4. **Format penyerahan:** zip patch + `apply.ps1` di `/mnt/user-data/outputs/`, **lalu panggil
   `present_files`** (pernah lupa; pengguna tidak menerima berkas). Nama:
   `mab-player-patch-vX.Y-nama.zip`. `apply.ps1` mematikan `MAB-Player`/`mab_player`,
   menyalin `lib\`, menjalankan `flutter analyze`, dan mencantumkan cara membatalkan
   (`git checkout -- lib`). Pasang di PowerShell:
   ```powershell
   cd "E:\0\MAB Project\mab-player"
   $zip = "$env:USERPROFILE\Downloads\<nama>.zip"
   if (-not (Test-Path $zip)) { Write-Error "Zip tidak ditemukan: $zip"; return }
   Remove-Item "$env:TEMP\mabpatchN" -Recurse -Force -ErrorAction SilentlyContinue
   Expand-Archive $zip -DestinationPath "$env:TEMP\mabpatchN" -Force
   powershell -ExecutionPolicy Bypass -File "$env:TEMP\mabpatchN\apply.ps1"
   ```
5. **Jebakan PowerShell/terminal VS Code:**
   - Menempel skrip panjang sering **menghilangkan baris** (pernah hilang `1..20 | ForEach-Object {`).
     Serahkan skrip sebagai **file `.ps1`**, bukan blok tempel panjang.
   - Skrip hasil unduhan diblokir ("not digitally signed"): jalankan dengan
     `powershell -ExecutionPolicy Bypass -File .\x.ps1` (jangan `.\x.ps1` langsung).
   - Pengguna sering menempel **beberapa blok sekaligus**; beri satu perintah per skenario
     dan tegaskan "jalankan satu per satu, tunggu selesai".
   - `$args` adalah variabel otomatis PowerShell; jangan dipakai sebagai nama variabel.
6. **Jangan menebak API paket.** Cek pub.dev lewat web search bila ragu. API yang
   sudah diverifikasi dan dipakai: `Player.add`, `Player.move(from,to)`,
   `NativePlayer.setProperty` (dipanggil lewat `(player.platform as dynamic)` dalam try/catch),
   `VideoControllerConfiguration(enableHardwareAcceleration, hwdec, vo, width, height, scale)`,
   `window_manager` 0.5.1 `WindowListener` (`onWindowFocus/Blur/Minimize/Restore`, `windowManager.addListener`),
   Flutter 3.47 Windows: `project.set_impeller_switch(flutter::ImpellerSwitch::Disabled)` di `main.cpp`.
7. **Ukur hanya di build rilis** (`flutter build windows --release`); build profile/debug
   menggelembungkan CPU/RAM. Flag `--no-enable-impeller` **diabaikan di mode `--release`**.
8. Pengguna sering mengirim screenshot dan output terminal: baca teliti. Jawaban uji
   dalam format singkat ("1 ok, 2 gagal: ..."); sediakan daftar uji bernomor.
9. Prinsip proyek: **ringan RAM/CPU/GPU**, tanpa layanan berbayar/berkartu/verifikasi telepon,
   tidak menambah dependensi tanpa alasan jelas, `Player` selalu di-dispose, hanya tab aktif yang dibangun.
10. Disk C: sempit (~13 GB bebas); Android SDK nanti ke `E:\Android\Sdk`.
11. Nama folder/file milik pengguna di screenshot hanyalah data uji, bukan bagian kode.

## 1. Proyek & lingkungan

- **MAB-Player**: pemutar multimedia lintas platform (Windows, macOS, Linux, Android),
  open-source, hanya tool gratis. Flutter + `media_kit` (libmpv), Riverpod, `audio_service`.
- Repo: https://github.com/muhammadaslambik/mab-player — folder lokal `E:\0\MAB Project\mab-player`.
- Windows 10 Pro 22H2, VS Code + PowerShell, Flutter 3.47.9 stable (Dart 3.13.7) di `C:\src\flutter`,
  Visual Studio 2022 C++ di `E:\VisualStudio2022`, Developer Mode aktif, **Android toolchain belum terpasang**.
  PC pengguna: **4 core logis**, GPU terintegrasi, RAM terbatas (Windows memakai ~82% saat aplikasi banyak terbuka).
- Pengguna mendelegasikan keputusan ke Claude; menekankan: **ringan, nyaman, tampilan menarik, fitur lengkap**.
- Versi paket: `media_kit 1.2.6`, `media_kit_video 2.0.1`, `media_kit_libs_video 1.0.7`,
  `audio_service 0.18.19`, `flutter_riverpod 3.4.3`, `file_picker 13.3.2`
  (API: `FilePicker.getDirectoryPath()`, `FilePicker.pickFile(...)`), `path_provider 2.1.6`,
  `permission_handler 13.0.2`, **`window_manager 0.5.1` (dikunci; 0.6.0 beda API)**,
  `wakelock_plus 1.8.2`, `path`, `audio_metadata_reader 1.8.1`.
  **Jangan turunkan `file_picker` ke ≤ 11.x** (konflik `win32` dengan `wakelock_plus`).
  `smtc_windows` **ditolak** (butuh toolchain Rust).
- Jebakan lama yang masih berlaku: `MSB3073 ... INSTALL.vcxproj` = exe masih berjalan
  (matikan `MAB-Player`); log `Cannot load nvcuda.dll` tidak berbahaya; `num.clamp` → `.toDouble()`;
  sintaks `(_, _, _)` valid di Dart 3.13; shell sandbox Claude adalah `/bin/sh` (dash).
- **Setelah mengganti nama biner Windows** harus `flutter clean` (CMake menyimpan target lama,
  error `No target "mab_player"`). Mengganti `ProductName` di `Runner.rc` **mengubah folder data**
  `%APPDATA%\com.muhammadaslambik\mab_player` → `...\MAB-Player`; data lama sudah disalin manual oleh pengguna.

## 2. Status Git (WAJIB dicek di awal sesi)

Riwayat/tag yang **sudah di-push** ke GitHub: `v0.1-phase1`, `v0.2-library`, `v0.3-tags`,
`v0.4-ui`, `v0.5-playlist` (commit `6f590f1`).

Patch **v0.6 sampai v0.12 sudah terpasang di komputer pengguna tetapi BELUM dikonfirmasi
di-commit/push**. Mulai sesi dengan:
```powershell
cd "E:\0\MAB Project\mab-player"
git status
git log --oneline -n 8
git tag
```
Commit yang disarankan (jangan ikutkan skrip `.ps1` pengukur):
```powershell
git add lib windows android pubspec.yaml pubspec.lock
git commit -m "Tema, tata letak desktop/mobile, lirik, logo, nama MAB-Player, Skia bawaan di Windows, hemat animasi"
git tag v0.12-hwdec-uji
git push origin main
git push origin v0.12-hwdec-uji
```
Di folder proyek ada salinan `setup.ps1`, `pasang-saklar-impeller.ps1`, `ukur-mab-player.ps1`
(berstatus "U"/untracked): jangan di-add, atau tambahkan ke `.gitignore`.

## 3. Yang SUDAH dikerjakan (patch v0.6 → v0.12)

Legenda: ✅ dikonfirmasi pengguna (screenshot/ucapan) · ⚠️ terpasang, **belum dikonfirmasi**.

### v0.6 — performa & fitur musik
- Waveform tidak membangun ulang widget tiap tick (kanvas `repaint:` + label per detik) ✅ (scroll lebih ringan)
- Baris lagu ringan (bukan `ListTile`), `itemExtent`, cache hasil cari/urut, stream id aktif ber-`distinct` ✅
- MiniPlayer bisa diketuk → `FullPlayerPage` ✅
- `PlaybackMemory`: antrean (`queue`), lagu & posisi terakhir (`last`) disimpan; dipulihkan **dalam keadaan jeda** ⚠️
- Warna aksen mengikuti cover (`AccentScope`, sampel 24 px) ✅
- Sleep timer 15/30/45/60 ⚠️; menu "Putar berikutnya / Tambah ke antrean / Tambah ke playlist" ✅ ("Ditambahkan ke antrean" terlihat)
- Dua pesan `info` di `audio_handler.dart` dibereskan ✅

### v0.7 — sistem tema & tampilan
- 6 tema: **Midnight, Neon, Aurora, Tosca, Pearl, Prism** (`core/theme/mab_theme.dart`, `MabTokens` ThemeExtension) ✅ (Neon/Tosca terlihat)
- Pengaturan tersimpan di `JsonStore` kunci `settings`: `{theme, layout, art, wave, motion}` (`features/settings/settings_provider.dart`).
  Memilih tema ikut memasang gaya cover & waveform bawaannya.
- Tata letak musik: **split / stage / compact** (+ otomatis), cover **square / circle / vinyl**, waveform **bars / mirror / line** ✅
- `AppearanceSheet` (ikon palet), `ThemedScope` (AnimatedTheme) + `Backdrop`, `playlist_page.dart` dibungkus tema
- Slider volume ✅, preset equalizer (filter `af` libmpv, **eksperimental**) ✅ ("equalizer dan volume oke")

### v0.8 — platform, lirik, logo, nama
- `core/platform.dart`: `FormFactor` (phone/tablet/desktop) berdasarkan **platform**, bukan lebar jendela.
  Ponsel: NavigationBar bawah, tata letak compact, tanpa slider volume. Desktop/tablet: NavigationRail, split/stage/compact.
- Lirik: `services/lyrics.dart` (`Lyrics{lines, synced}`, `parseLrc`, `loadLyricsFor`: `.lrc` → tersinkron, `.txt` → teks biasa,
  case-insensitive), `LyricsView` (3/5 baris), `LyricsList` + sheet, `QueueList` + sheet ✅ (lirik `.txt` tampil di panel kanan)
- Pemutar penuh desktop dua kolom (pemutar + panel Lirik/Antrean) ✅
- Logo baru dari gambar pengguna: `windows\runner\resources\app_icon.ico`, `android\...\mipmap-*\ic_launcher.png`,
  logo dalam aplikasi (`core/branding/mab_logo.dart`, `logo_data.dart` = base64 PNG 128 px) ✅ (ikon tampil di taskbar/rail)
- Nama aplikasi **MAB-Player**: `windows\CMakeLists.txt` (`BINARY_NAME`), `Runner.rc`, `main.cpp`, `AndroidManifest.xml` label ✅ (Task Manager menampilkan MAB-Player)
- Tuning mpv musik: `audio-display=no`, `demuxer-max-bytes=8MiB`, `demuxer-max-back-bytes=2MiB`; cache gambar 24 MB

### v0.9 — hemat GPU
- Cincin cover digambar di layer terpisah (`RepaintBoundary`), tanpa `BoxShadow` blur; hanya piringan vinyl yang berputar
- `core/app_activity.dart`: animasi hiasan dijeda saat jendela tidak aktif
- Ukuran cover menyesuaikan tinggi jendela (kontrol tidak terpotong)

### v0.10 — video & tema menyeluruh & tingkat animasi
- `app.dart` → `ConsumerWidget`: tema pilihan dipasang di `MaterialApp` (semua route ikut tema)
- Animasi 3 tingkat: **off / low (Hemat, bawaan) / full (Penuh)**; vinyl 8/16 fps, `EqBars` 6/11 fps (timer, bukan 60 fps)
- Progres waveform dibulatkan ke langkah terlihat (bukan tiap tick); `AppActivity` memakai event fokus `window_manager`
- **Video:** kotak pencarian + daftar ringan ✅ (pencarian "ari" berfungsi); overlay hanya dibangun saat terlihat;
  `_SeekRow` diperbarui ≤4×/dtk dan seek hanya saat slider dilepas; auto-hide tidak menjadwalkan ulang timer tiap gerak mouse;
  `demuxer-max-bytes=24MiB`/`back=8MiB`

### v0.11 — Skia bawaan di Windows
- `windows\runner\main.cpp`: `project.set_impeller_switch(flutter::ImpellerSwitch::Disabled)` kecuali env `MAB_USE_IMPELLER=1`
- `AppActivity`: env `MAB_ALWAYS_ACTIVE=1` memaksa animasi tetap aktif (untuk pengukuran tanpa menjaga fokus)

### v0.12 — uji mode decoding video
- `video_player_page.dart`: `hwdec` dapat diganti lewat env `MAB_HWDEC` (kosong = bawaan media_kit). Hanya untuk pengujian.

## 4. Hasil pengukuran (build RILIS, 4 core logis, tema Neon, pemutar penuh, lagu main)

| Skenario | CPU (satu core) | GPU | RAM |
|---|---|---|---|
| Skia, Animasi Hemat | 15,3% | 3,6% | 135 MB |
| Skia, Animasi Penuh | 20,7% | 8,2% | 148 MB |
| Impeller, Hemat | ±30% | ±15% | ±505 MB |
| Impeller, Penuh | 57,0% | 31,9% | 520 MB |
| Idle (Skia / Impeller) | ~0% | ~0% | ~116–130 / ~231–260 MB |

**Keputusan:** Skia tetap renderer bawaan Windows (RAM ≈3,5× lebih hemat, GPU ≈4×, CPU ≈2–3×).
Animasi bawaan tetap **Hemat** (Penuh juga ringan di Skia). Peringatan: opt-out Impeller
suatu saat bisa dihapus Flutter — **tinjau ulang baris di `main.cpp` bila Flutter diperbarui dari 3.47.9**.

**Video 720p (Skia, jendela terlihat, overlay tersembunyi), CPU satu core / GPU / RAM:**
- bawaan 60,2% / 16,7% / 224 MB · `d3d11va` 68,7% / 16,7% / 216 MB · `d3d11va-copy` 57,4% / 16,1% / 222 MB · `no` (software) 59,1% / 16,2% / 228 MB

**Kesimpulan sementara (inferensi, belum terbukti):** mode decoding **tidak berpengaruh** (keempatnya sama);
biaya terbesar kemungkinan **biaya per-frame Flutter/ANGLE/penyajian** di PC ini (≈2% satu core per frame:
vinyl 8 fps ≈ 15% core, video ~30 fps ≈ 60% core), bukan decoding. Total CPU 4 core ≈ 15% — wajar,
tetapi belum diketahui apakah pemutaran **terasa** lendet. (Catatan: satu pengukuran "video" sebelumnya
ternyata masih lagu; abaikan angka 24,9%.)

## 5. Struktur kode saat ini (`lib/`)

```
main.dart                       (tidak diubah; memakai MabApp)
app.dart                        ConsumerWidget, theme: themeFor(settings.theme)
providers.dart                  audioHandlerProvider, storeProvider, historyProvider, libraryProvider, audioLibraryProvider, videoLibraryProvider
core/app_activity.dart          AppActivity.instance.active (fokus jendela; env MAB_ALWAYS_ACTIVE)
core/platform.dart              isMobilePlatform, FormFactor, formFactorOf(context)
core/branding/{mab_logo,logo_data}.dart
core/theme/{mab_theme,themed_scope}.dart   (app_theme.dart lama: tidak dipakai lagi)
core/utils/format.dart          fmt(Duration)
data/models/media_entry.dart    MediaEntry{path,title,kind}; MediaKind
data/services/{json_store,library_scanner}.dart
data/repositories/{history_repo,playlist_repo}.dart
services/audio_handler.dart     lihat API di bawah
services/playback_memory.dart   kunci JsonStore: queue, last
services/lyrics.dart
features/home/home_shell.dart   NavigationBar (phone) / Rail (tablet,desktop), AnimatedSwitcher, cache gambar 24 MB, PlaybackMemory
features/music/{music_screen,now_playing,waveform_seek_bar,mini_player,full_player_page,accent_scope,album_art,eq_bars,lyrics_view,lyrics_panel,queue_panel}.dart
features/settings/{settings_provider,appearance_sheet}.dart
features/video/{video_screen,video_player_page}.dart
features/library/library_screen.dart      (BELUM dilihat sejak v0.5)
features/playlists/{playlist_actions,playlist_page,playlist_providers}.dart
```
Kunci `JsonStore`: `library`, `roots`, `history`, `bookmarks`, `playlists`, `settings`, `queue`, `last`.

**API `MabAudioHandler`:** `player`, `setQueue(List<MediaEntry>, {index, play})`, `restoreQueue(paths, {index})`,
`enqueue(entry, {next})`, `setSleepTimer(Duration?)`, `setEq(id)` (async, false bila gagal),
`cover`/`accent`/`sleepAt`/`eq`/`lyrics` (ValueNotifier), `trackInfo` (Stream<MediaItem?> ber-distinct).
Tag (judul/artis/album/cover/lirik) hanya dibaca untuk lagu yang sedang diputar (sengaja, agar scan ringan).

**File yang BELUM dilihat Claude** (minta isinya sebelum mengubah): `library_screen.dart`, `history_repo.dart`,
`playlist_repo.dart`, `playlist_actions.dart`, `playlist_providers.dart`, `json_store.dart`, `library_scanner.dart`,
`media_entry.dart`, `core/theme/app_theme.dart`, `core/utils/format.dart`, `main.dart` (sudah dilihat sekali, tidak berubah).

## 6. Alat ukur (berkas `.ps1` di folder Downloads pengguna — bukan bagian proyek)

- **`uji-renderer.ps1`** (mandiri): menutup & membuka ulang `MAB-Player.exe` dengan renderer yang dipilih, memberi 45 dtk menyiapkan keadaan, lalu 25 sampel CPU/RAM/GPU; hasil ke `hasil-<label>.txt`.
  Parameter: `-Renderer skia|impeller`, `-Label`, `-Anim`, `-Scene musik|video`, `-Hwdec <nilai>`, `-Setup`, `-Samples`, `-Exe`.
  Env yang diset skrip: `MAB_ALWAYS_ACTIVE=1`, `MAB_USE_IMPELLER=1`/`MAB_NO_IMPELLER=1`, `MAB_HWDEC`.
- `ukur-mab-player.ps1`, `ukur-latar.ps1`, `pasang-saklar-impeller.ps1`: usang (digantikan `uji-renderer.ps1`).
- Rencana yang belum dikerjakan: tambah `-Process` dan `-NoLaunch` pada `uji-renderer.ps1` agar bisa mengukur
  **pemutar lain (VLC / Media Player) sebagai pembanding** pada video 720p yang sama.

## 7. BELUM dikerjakan / belum terverifikasi

### A. Pertanyaan yang belum dijawab pengguna (tanyakan lagi di awal)
1. **Lag video**: terjadi saat **menggulir daftar video** atau saat **memutar video**? Apakah terasa patah (frame drop) atau hanya CPU yang tinggi?
2. Status commit/push v0.6–v0.12 (lihat bagian 2).

### B. Verifikasi uji (pengguna belum melaporkan)
- **Playlist (v0.5)**: tambah lagu, duplikat → "Sudah ada di …", putar semua & next mengikuti urutan, silang/ganti nama/hapus (dialog), playlist bertahan setelah restart.
- Pemulihan lagu & posisi terakhir saat aplikasi dibuka; sleep timer; resume posisi video; seek video "saat dilepas"
- Subtitle: satu blok putih tampil dua baris panjang (bug penggabungan baris atau memang isi `.srt`?)
- Lirik tersinkron `.lrc` (baru `.txt` yang terkonfirmasi); mode Penuh vs Hemat terasa halus?
- Lonjakan RAM sesaat (~640–830 MB) saat pemutar penuh pertama dibuka (Impeller; belum diselidiki pada Skia)

### C. Pekerjaan berikutnya (urutan disarankan)
1. **Video:** (a) tanyakan jawaban A1; (b) uji **layar penuh** (tekan `F`) — apakah CPU/GPU turun;
   (c) ukur **VLC/Media Player** sebagai pembanding; (d) bila biaya per-frame memang inti masalah, selidiki cara
   memangkasnya tanpa menurunkan kualitas (mis. `scale`, `vo`, ukuran jendela) — **jangan menurunkan resolusi tampilan tanpa izin**;
   (e) putuskan apakah override `MAB_HWDEC` dipertahankan atau dibersihkan. Opsional: info dekoder di overlay.
2. **Seret-lepas urutan lagu di playlist** — butuh `playlist_repo.dart` & `playlist_actions.dart` (belum dilihat).
3. **Polesan tema untuk Library/FolderPage** (route sudah ikut tema lewat `MaterialApp`, tetapi belum memakai token `context.mab`) — butuh `library_screen.dart`.
4. **Media key keyboard (v0.7 rencana lama):** cari paket hotkey ringan, **cek kompatibilitas dengan `window_manager 0.5.1`** di pub.dev; jangan paket berbasis Rust.
5. **Android (v0.8 rencana lama):** pasang Android Studio/SDK ke `E:\Android\Sdk`; izin; notifikasi (`artUri` cover → file sementara);
   scoped storage (SAF/`MediaStore`). Tata letak phone sudah disiapkan tetapi **belum pernah dibangun/diuji**; ikon launcher sudah diganti.
6. **v0.9 rencana lama:** tes unit/widget dasar, CI GitHub Actions (`flutter analyze` + test), `LICENSE` (periksa lisensi binari libmpv/FFmpeg di `media_kit_libs_video`).
7. **v1.0:** build rilis (`flutter build windows --release`, `flutter build apk --release --split-per-abi`) dan README final.

### D. Backlog tanpa urutan
- Cache tag seluruh pustaka (urut artis/album, antrean menampilkan judul asli); thumbnail video ber-cache terbatas;
  **waveform asli** (sekarang dekoratif dari hash path); enkripsi riwayat/bookmark (`flutter_secure_storage`);
  MPRIS di Linux; uji macOS/Linux (ikon macOS/Linux belum diganti); daftar Riwayat/Bookmark di Library baru menyegarkan
  saat halaman dibangun ulang; kilatan tema bawaan sesaat saat start (pengaturan dimuat asinkron);
  preset equalizer masih eksperimental; fitur dari gambar referensi yang belum ada: Radio/Browse, Liked Songs, Artists/Albums.
- Dokumen v2 bagian 8–9 ("rencana" lama) sudah digantikan oleh bagian 7 ini.

## 8. Perintah rutin

```powershell
cd "E:\0\MAB Project\mab-player"
flutter pub get
flutter analyze
flutter run -d windows --profile      # untuk debug cepat; jangan dipakai untuk mengukur beban
flutter build windows --release       # untuk mengukur & rilis
& "build\windows\x64\runner\Release\MAB-Player.exe"
Get-Process MAB-Player, mab_player -ErrorAction SilentlyContinue | Stop-Process -Force
git status ; git add <berkas> ; git commit -m "pesan" ; git push origin main
```
Jika error CMake aneh setelah mengubah `windows\`: `flutter clean` lalu `flutter pub get`.

## 9. Prompt pembuka yang disarankan untuk sesi baru

> Lanjutkan proyek MAB-Player (Flutter) sesuai dokumen serah terima v3 terlampir. Jawab dalam bahasa Indonesia.
> Hasil `git status`, `git log --oneline -n 8`, `git tag` saya: … Jawaban untuk pertanyaan 7.A: lag video terjadi saat … .
> Mulai dari butir 7.C-1 (video), lalu 7.B (uji yang tertunda).
