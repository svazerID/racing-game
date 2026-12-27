# AGENTS.md — racing-game

Panduan untuk agen yang bekerja di repo ini.

## Bahasa
- Balasan ke user selalu **bahasa Indonesia**. Nama fungsi/path/command tetap aslinya.

## Struktur
- `index.html` — seluruh game (satu file, ~14 MB): CSS, markup, GLB (`#glb`) + HDR (`#hdr`) sebagai base64 di `<script type="text/plain">`, dan satu `<script type="module">` (Three.js 0.160 via import map CDN).
- `LICENSE` — MIT (©2026 Svazer).
- `docs/superpowers/plans/2026-12-27-fitur-besar-balapan.md` — rencana 12 task fitur besar (sudah selesai).
- Tidak ada build step, tidak ada dependency lokal, tidak ada test runner. Semua kode ada di dalam `index.html`.

## Arsitektur singkat
- Data: `TRACKS` + `buildTrack(i)` (3 sirkuit), `MODES` (`grand` 11 rival/3 lap, `duel` 1 rival/2 lap), `DIFFS` (`vmax/step/corner`), `CARS` (6 preset warna + `shape`), `SHAPES` (coupe/limo/buggy — skala bodi dari satu GLB), `RIVAL_COLORS`.
- Persistensi: `localStorage` key `cfg`, `ask`, `steer`, dan `best:<track>:<mode>:<diff>`.
- Loop: `R.setAnimationLoop`, state di variabel module (`x,z,h,vx,vz`, `go`, `cd`, `paused`, `finished`, `nit`, `nitOn`, `cam`, ...).
- UI utama: `#start` (tab `track|mode|diff|steer|car`), `#hud`, `#pedals` (gas/rem/drift/nitro), `#wheel`, `#cd`, `#pause`, `#finish`, `#rotate`, `#toast`, `#spd`, `#map`.
- Kamera: `cam` 0–4, `cam==4` = kokpit (sembunyikan `playerDriver`, putar `steerW`).
- Audio prosedural: `initAudio`, `beep`, `thud`, toggle `#snd`.

## Aturan kerja
- Edit `index.html` sekecil mungkin; jangan tambah dependency/aset baru tanpa izin.
- Karena file besar dan berisi base64, **jangan pakai edit yang menyentuh blok base64**. Pakai script Python dengan `assert s.count(a)==1` untuk string-replace, lalu verifikasi.
- Sebelum ubah fungsi, grep semua pemakainya (`applyCar`, `setupRace`, `reset`, `addRivalMesh`, `buildTrack`, `closeStart`, `syncStart`, `drawMap`, `showFinish`, `setPause`).
- Jangan hapus `#rotate` (overlay portrait), kredit `©2026-Svazer`, atau struktur HUD: speedometer di kiri cluster Drift/Rem/Gas/Nitro.
- Setelah selesai: commit di `main` dengan pesan singkat (gaya yang ada: `feat:`, `ui:`, `perf:`, `chore:`, `docs:`).

## Verifikasi
1. Ekstrak modul JS dan cek sintaks:
   ```sh
   /tmp/opencode/check.sh /root/racing-game/index.html
   ```
   (script mengekstrak `<script type="module">` ke `/tmp/opencode/mod.mjs` lalu `node --check`).
2. Uji jalan di headless Chrome/Playwright dengan SwiftShader (lihat `final.mjs`/`smoke.mjs` di `/tmp/opencode/`):
   ```js
   pw.chromium.launch({executablePath:'/usr/bin/google-chrome',args:['--use-gl=angle','--use-angle=swiftshader','--enable-unsafe-swiftshader']})
   ```
   Server statis: `python3 -m http.server <port>` dari root repo. Klik `#startGo` via `document.getElementById('startGo').click()` karena frame SwiftShader lambat (~1–6 dtk/frame di 12 mobil). Screenshot bisa butuh `timeout: 200000`. Selalu cek daftar `pageerror` = kosong.
3. Tidak ada hook debug tersisa (`window.__*` sengaja dihapus). Jangan tambah hook permanen.

## Jebakan yang sudah dikenal
- Base64 di `index.html` jangan sampai berubah/terpotong; selalu `node --check` dan buka di Playwright setelah edit.
- Rival di-clone dari `carModel`; `addRivalMesh` menyembunyikan mesh interior/rem untuk performa.
- `applyCar` dipanggil di `closeStart()` dan `reset()`; skala bodi lewat `carModel.scale`/`position.y`, driver ikut skala.
- Jangan andalkan frame-rate real-time di SwiftShader untuk logika waktu (countdown, drive).
