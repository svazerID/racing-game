# Lintas Senja — Racing Game

Game balap mobil 3D open-world di browser. Satu file `index.html`, tanpa build step dan tanpa dependency lokal. Three.js 0.160 dimuat lewat import map CDN; model mobil (GLB) dan environment (HDR) tertanam sebagai base64 di file yang sama.

## Cara main
Buka `index.html` langsung di browser, atau sajikan dengan server statis:

```sh
python3 -m http.server 8000
# lalu buka http://localhost:8000/index.html
```

Di HP: gunakan **mode landscape** (overlay akan meminta memutar layar bila portrait). Di desktop: keyboard (WASD/panah, Shift nitro, C kamera, Esc/P pause, R ulang) atau gamepad.

## Fitur
- **3 sirkuit**: Sirkuit Senja, Teluk Pasifik, Puncak Kabut — minimap menyesuaikan skala trek.
- **Mode**: Grand (12 mobil) dan 1 vs 1 (duel).
- **Kesulitan**: Mudah sampai Ekstrem (`vmax`, `step`, `corner` rival).
- **6 mobil pemain**: warna, rim, pakaian driver, dan 3 profil bodi (`coupe`, `limo`, `buggy`).
- **Countdown 3-2-1-GO** dengan bunyi; mobil terkunci sampai GO.
- **Nitro**: Shift/gamepad/tombol `#nit`, terisi saat drift, FOV dan api knalpot bertambah.
- **Drift & skor** dengan multiplier, indikator drift.
- **Kamera**: 5 mode, termasuk **kokpit** (setir ikut berputar, driver disembunyikan), kamera otomatis saat diam.
- **HUD**: speedometer, posisi, lap, waktu lap, waktu terbaik, panah rival terdekat, minimap.
- **Medali finis** (emas/perak/perunggu), rekor lap tersimpan per sirkuit/mode/kesulitan (localStorage).
- **Pause** (Esc/P/tombol + auto-pause saat tab tidak aktif) dengan menu lanjut/ulang/menu utama.
- **Audio prosedural**: mesin (pitch ikut rpm + nitro), ban melengking, benturan, beep.
- **Kontrol sentuh**: setir analog/tombol kiri-kanan, pedal gaya game balap (Gas, Rem, Drift, Nitro) yang responsif.
- **Grafis**: auto / rendah / sedang / tinggi / ultra (bayangan & resolusi shadow dinamis).

## Kontrol

| Aksi | Keyboard | Gamepad | Sentuh |
|---|---|---|---|
| Gas | W / ↑ | RT / A | tombol Gas |
| Rem | S / ↓ | LT / B | tombol Rem |
| Belok | A / D / ← / → | stick kiri | setir / tombol kiri-kanan |
| Drift | Spasi | RB / X | tombol Drift |
| Nitro | Shift | tombol 5/1 | tombol Nitro |
| Ganti kamera | C | Y / segitiga | tombol Kamera |
| Ulang | R | — | tombol Ulang |
| Pause | Esc / P | Start | tombol Pause |

## Struktur
- `index.html` — seluruh game (CSS, markup, GLB `#glb`, HDR `#hdr`, module JS).
- `docs/superpowers/plans/2026-12-27-fitur-besar-balapan.md` — rencana 12 task fitur besar.
- `AGENTS.md` — panduan untuk agen/developer yang mengubah repo ini.

## Verifikasi cepat
Tidak ada test runner. Cek sintaks modul JS dengan mengekstrak `<script type="module">` lalu `node --check`, dan uji di browser (lihat `AGENTS.md`).

## Lisensi
MIT — lihat [LICENSE](LICENSE).

## Kredit
©2026-Svazer
