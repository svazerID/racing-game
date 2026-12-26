# Fitur Besar Lintas Senja — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ubah Lintas Senja dari balapan 4 mobil di satu sirkuit menjadi game balap arcade lengkap: 3 sirkuit, 12 mobil / mode 1v1, 4 tingkat kesulitan, 6 mobil pemain, kamera kokpit first-person, countdown, nitro, pause, layar finis + medali, suara lengkap, rekor tersimpan.

**Architecture:** Semua tetap di satu file `index.html` (tanpa build). Sirkuit statis di-refactor menjadi `buildTrack(i)` yang mengganti geometri jalan/stand/banner/pohon di `trackGroup`. Semua pilihan pemain disimpan di objek `cfg` (localStorage `cfg`) dan dipakai oleh `setupRace()`. Loop game yang ada diperluas dengan flag `paused`/`finished`, countdown, nitro, kamera ke-5.

**Tech Stack:** Three.js 0.160 (modul inline + importmap), Canvas 2D untuk HUD, AudioContext prosedural, Playwright (di `/tmp/opencode`) untuk verifikasi.

**Spec:** permintaan user 2026-12-27 + rekomendasi putaran sebelumnya (semua kecuali #7 slipstream dan #9 rambu tikungan).

## Global Constraints

- Satu file `/root/racing-game/index.html`; tanpa dependency baru.
- Bahasa UI Indonesia; teks kredit tetap `©2026-Svazer`.
- Mobile landscape-only: portrait menampilkan `#rotate`, game pause (`blocked`).
- Semua pilihan di layar mulai: sirkuit, mode, kesulitan, mobil, cara belok; checkbox "Ingat pilihan saya" menyimpan `cfg` + `ask`.
- Posisi speedometer tetap di kiri cluster Drift/Rem/Gas (`fitUI()` menghitung `--ped-w`).
- Verifikasi tiap task: `node --check` modul (extract ke `/tmp/opencode/mod.mjs`) + skrip Playwright `/tmp/opencode/verify.mjs` tanpa `pageerror`.

## Review Focus

- `buildTrack` dipanggil ulang saat ganti sirkuit: mesh/geometry lama harus dibuang, `PT/NR/N/LEN/STEP` global ikut ter-update, minimap tidak overflow.
- Pause/finish/rotasi: loop tidak boleh memajukan fisika/waktu (`last=now`), tombol keyboard tidak bocor ke kontrol saat overlay terbuka.
- Rival 12 mobil: tidak saling tumpuk di grid, rank `x/12` benar, lap selesai tidak salah hitung.
- Kamera kokpit: driver pemain tidak menutupi kamera; balik ke chase driver terlihat lagi.
- localStorage penuh/diblokir: semua akses tetap dibungkus `try/catch`.

---

### Task 1: Mesin sirkuit — 3 sirkuit + minimap dinamis

**Files:** Modify `index.html` baris 183–197 (ground, curve, ribbon, crowd, start line, banner, trees), 227 (`I0`), 303–304 (`drawMap`), CSS/markup baris 141–150.

**Interfaces:**
- `const TRACKS=[{id,name,desc,theme,pts:[[x,z],...]}, ...]` — 3 entri:
  - `senja` "Sirkuit Senja" (pts lama, baris 185).
  - `teluk` "Teluk Pasifik": `[[0,-150],[0,0],[0,170],[40,280],[150,330],[270,300],[350,220],[360,110],[300,30],[330,-70],[420,-130],[440,-250],[350,-340],[220,-330],[140,-250],[60,-280],[-40,-360],[-160,-340],[-240,-260],[-200,-160],[-270,-80],[-360,-50],[-420,50],[-340,150],[-200,130],[-120,60],[-130,-60],[-70,-170],[-20,-200]]`
  - `puncak` "Puncak Kabut": `[[0,-150],[0,0],[0,170],[30,275],[120,330],[220,300],[250,210],[200,140],[250,70],[350,80],[430,0],[410,-110],[320,-160],[290,-250],[200,-310],[110,-270],[60,-340],[-30,-390],[-140,-360],[-190,-270],[-130,-190],[-180,-110],[-290,-90],[-390,-40],[-430,70],[-370,170],[-250,200],[-150,150],[-110,60],[-140,-40],[-90,-140],[-20,-195]]`
  - Semua diawali `[0,-150],[0,0]` (garis start lurus +z di x≈0, z∈[-150,0]); tribun lama aman (centerline |x|<3 di z∈[-25,105]).
  - `theme`: `{sand:[r,g,b,a], grass:0x9aa080}` (senja: sand 176,156,118,44 / 0x9aa080; teluk: 214,196,150,36 / 0x8f9c6e; puncak: 150,158,140,40 / 0x7f8f7a).
- `let trackGroup` — `T.Group()` di `S`.
- `function buildTrack(i)`: set `curve=new T.CatmullRomCurve3(...,true,'centripetal')`, `N=1000`, `LEN`, `STEP`, `PT`, `NR`; `trackGroup.clear()` + dispose geometry; bangun ke `trackGroup`: ground `box(1100,1,1100,...)`, semua `ribbon(...)` (ubah `ribbon` untuk `S.add(me)` → parameter `parent=trackGroup`), tribun/crowd (baris 194), garis start (195), gapura+spanduk (239–241) dengan teks `TRACKS[i].name.toUpperCase()`, pohon (197) memakai `near`; hitung `mapK=100/Math.max(|x|,|z|)` atas `PT` + `mapCx/mapCz=(min+max)/2`; panggil `I0=near(0,0).i`.
- `let curve,N=1000,LEN,STEP,PT,NR,mapK,mapCx,mapCz,I0;` (ganti `const`). `let near` & `ribbon` tetap fungsi yang membaca global.
- Muat semua `makeTree` + `trunk`/`crown` di dalam `buildTrack`; `tg/seed` di-reset `seed=7` tiap panggilan supaya deterministik.
- `drawMap()`: `const px=(a,b)=>[120+(a-mapCx)*mapK,120+(b-mapCz)*mapK]`; dot rival & pemain pakai `px`.
- Kanvas `#map` tetap 240×240; skala 100 px dari tengah agar tidak terpotong.

**Steps:**
- [ ] Ekstrak modul → `node --check`.
- [ ] Refactor `buildTrack` seperti di atas; panggil `buildTrack(0)` saat init.
- [ ] Playwright: muat halaman, 0 `pageerror`; evaluasi `window.__dbg={trackIdx:0,LEN}` (debug hook `window.__ls=()=>({LEN,trackIdx,PT:PT&&PT.length,mapK})`) → `LEN≈3036`, `PT.length=1000`.
- [ ] `buildTrack(1)` lalu `buildTrack(2)` lewat hook debug `window.__setTrack=i=>{buildTrack(i);reset();}` → tidak ada error, screenshot minimap penuh.
- [ ] Commit `feat: 3 sirkuit + buildTrack`.

### Task 2: Layar mulai bertab (segmen) + `cfg` tersimpan

**Files:** markup `#start` (131–140), CSS `#start` (90–125), JS 256–267.

**Interfaces:**
- `const cfg={track:0,mode:'grand',diff:'normal',car:0,steer:'analog'}`; `cfgLoad()` dari localStorage `cfg` (JSON, try/catch), `cfgSave()`.
- `const MODES={grand:{label:'12 mobil',rivals:11,laps:3},duel:{label:'1 vs 1',rivals:1,laps:2}};`
- `const DIFFS={easy:{label:'Mudah'},normal:{label:'Normal'},hard:{label:'Sulit'},extreme:{label:'Ekstrem'}};`
- `const CARS=[6 preset]` (Task 11 mengisi warna; sementara `{name,color}`, minimal 6).
- Markup: di dalam `.card` ganti `.opts` jadi `<div class="seg" data-group="steer">` (2 `.opt[data-val="analog|button"]`), `data-group="track"` (3 `.opt[data-val="0|1|2"]` berisi nama + deskripsi singkat), `data-group="mode"` (2), `data-group="diff"` (4 kolom, `<small>` tersembunyi di layar pendek), `data-group="car"` (6 swatch `.sw` dengan `--c`).
- JS: klik `.opt`/swatch → `aria-pressed` satu grup saja + `cfg[group]=val`; `openStart()` menyorot berdasar `cfg`; `#startGo` → `cfgSave()`, `if(cfg.track!==trackIdx)buildTrack(cfg.track)`, `setSteer(cfg.steer)`, `reset()`, `startEl.hidden=true`.
- `#start .card{width:min(560px,100%)}`, `.seg{display:grid;grid-template-columns:repeat(auto-fit,minmax(110px,1fr));gap:6px}`; di `@media(max-height:440px)` `#start .card{width:min(680px,100%);padding:10px}` agar muat landscape pendek.
- `remember` menyimpan `cfg` + `ask='0'`; saat load, kalau `ask==='0'` → `cfgLoad()` sudah diterapkan, langsung tutup start (setelah `buildTrack(cfg.track)`).

**Steps:**
- [ ] Ganti markup/CSS; tulis handler generik grup.
- [ ] `node --check`.
- [ ] Playwright desktop 1280×720: screenshot start; assert 5 grup punya satu `[aria-pressed=true]`; klik opsi lalu `#startGo` → `#start` hidden, 0 error.
- [ ] Playwright 800×360 & 640×320: kartu tidak overflow horizontal (`scrollWidth<=clientWidth`).
- [ ] Commit `feat: layar mulai berbagi pilihan cfg`.

### Task 3: Grid, 12 peserta / 1v1, posisi dinamis, lap per mode

**Files:** JS 226–235, 251–252, 330–331, markup `#hud` (123).

**Interfaces:**
- `const RIVAL_COLORS=[0x0b3d91,0xe8a800,0x111316,0x1f9d55,0x8a3ffc,0xff7a1a,0xe5127d,0x12b5cb,0xf2f4f7,0x6b6f7a,0x7a1c1c,0xffd400];`
- `let rivals=[],laps=3;` `function setupRace(){laps=MODES[cfg.mode].laps; const n=MODES[cfg.mode].rivals+1; const slot=i=>({off:i%2?4:-4,z0:-6-Math.floor(i/2)*7}); rivals=[]; ... buat n-1 rival dari RIVAL_COLORS[i], g=new T.Group() di S, {c,off,z0,g,s,v,max}; kloning model GLB bila sudah siap};`
- `slot(i)` dipakai juga pemain: `reset()` → `const p=slot(n-1); x=p.off; z=p.z0; h=0; vx=vz=0; pp=p.z0/STEP; pi0=I0; ...`.
- `rank=()=>1+rivals.filter(r=>r.s>pp).length;` `$('rankOf').textContent='/'+(rivals.length+1)`; `$('lapOf').textContent='/'+laps` (tambah `<span id="lapOf">/3</span>` ganti `<small>/3</small>`).
- Kloning model: simpan `let carModel=null` dari callback GLTF; `addCarMesh(r)` clone model + `paint.clone()` warna `r.c` + driver `makeDriver(0x24272d,r.c)`; saat callback GLTF selesai panggil `for(const r of rivals)addCarMesh(r)`; saat `setupRace` sebelum model ada, mesh ditambahkan nanti.
- `resetR()` set `r.s=r.z0/STEP; r.v=0; place(r)`.
- `place(r)` tidak berubah.

**Steps:**
- [ ] Implementasi; `node --check`.
- [ ] Playwright: pilih mode `grand` → `__ls().rivals===11`, `rankOf` = `/12`; posisi rival unik (set `(off,z0)` unik).
- [ ] Mode `duel` → 1 rival, lap `/2`.
- [ ] Commit `feat: grid 12 mobil dan mode 1v1`.

### Task 4: Kesulitan (rival pace)

**Files:** JS 228 (rivals), 340 (AI rival).

**Interfaces:**
- `DIFFS` lengkap: `easy:{label:'Mudah',vmax:42,step:1.2,corner:30}`, `normal:{label:'Normal',vmax:50,step:3,corner:38}`, `hard:{label:'Sulit',vmax:57,step:3.5,corner:32}`, `extreme:{label:'Ekstrem',vmax:64,step:3.8,corner:24}`.
- Di `setupRace`: `r.max=D.vmax+i*D.step`.
- Di loop rival: `want=Math.max(22,r.max-bend*D.corner)`; tambahan rubber-band ekstrem: `if(cfg.diff==='extreme'&&r.s<pp) r.v+=Math.min(6*dt, ...)` → hanya `want+=4` bila tertinggal lebih 15 m.
- Rival memakai `r.max` dari diff saat ini; ganti sirkuit/diff = `setupRace` baru.

**Steps:**
- [ ] Implementasi; `node --check`.
- [ ] Playwright: `__ls().rvMax` untuk `easy` vs `extreme` beda (42 vs 64); balapan berjalan 8 dtk tanpa error.
- [ ] Commit `feat: 4 tingkat kesulitan`.

### Task 5: Countdown 3-2-1-GO dengan bunyi

**Files:** JS 324–325, 331; markup tambah `<div id="cd" aria-live="assertive"></div>`; CSS `#cd`.

**Interfaces:**
- `function armCountdown(){go=false;finished=false;cd=3.99;msg='';lastCd=0;}` dipanggil di akhir `reset()` dan dari `#startGo`.
- Loop: `if(cd>0){cd-=dt;x-=vx*dt;z-=vz*dt;vx=vz=0;const c=Math.ceil(cd);if(c!==lastCd&&c<=3){lastCd=c;beep(660,.09);$('cd').textContent=c;$('cd').classList.remove('go');void $('cd').offsetWidth;$('cd').classList.add('on')}if(cd<=0){go=true;t0=lapT=now;$('cd').textContent='GO!';$('cd').classList.add('go','on');beep(990,.25);setTimeout(()=>$('cd').classList.remove('on'),700)}}`
- Hapus `if(!go&&cd===null&&gas)cd=3;` dan toast "Gas dalam N"; `#cd` big italic gradient text center, `.on` animasi pop, pointer-events none.
- `beep(f,d)` dipanggil walau audio belum di-init (jika `ac` belum ada → skip, lihat Task 8 `beep`).

**Steps:**
- [ ] Implementasi; `node --check`.
- [ ] Playwright: setelah `#startGo`, `#cd` terlihat berisi 3 lalu 2 lalu 1 lalu GO; `__ls().go` true setelah ~4 dtk; mobil tidak bergerak (`x` tetap) selama countdown walau tombol Gas ditekan.
- [ ] Commit `feat: countdown mulai`.

### Task 6: Layar finis + medali + rekor lap tersimpan

**Files:** JS 229–231, 330–331; markup `#finish`; CSS medali.

**Interfaces:**
- `let best=0, bestKey='';` `bestKey='best:'+cfg.track+':'+cfg.mode+':'+cfg.diff`; `setupRace()` memuat `best=+localStorage.getItem(bestKey)||0`.
- Saat lap: `if(!best||t<best){const nb=!best;best=t;setItem;if(!nb){toast('Rekor lap baru! '…);rekord pulse}}` dan `$('tBest')` tetap.
- `let finished=false;` selesai: `finished=true;go=false;showFinish(rank(),now-t0,best)`; pesan `msg` lama dihapus.
- Markup `#finish[hidden]` (z-index 35, `.p`), isi: `.eyebrow` "Hasil balapan", `#medal` (medali CSS: `.gold/.silver/.bronze/.none`), `<h1 id="finTitle">`, `<p id="finSub">`, baris info `#finPos`, `#finTime`, `#finBest`, tombol `#finAgain` (cta "Balapan lagi") dan `#finMenu` ("Ganti pilihan").
- `showFinish(pos,total,bestLap)`: judul `pos===1?'Juara 1!':'Finis ke-'+pos`; medali `pos===1?'gold':pos===2?'silver':pos===3?'bronze':'none'` (di mode duel hanya gold/silver/none); sub `TRACKS[cfg.track].name+' · '+DIFFS[cfg.diff].label+' · '+MODES[cfg.mode].label`; waktu `fmt(total)`, best `best?fmt(best):'--'`.
- `finAgain.onclick`: `$('finish').hidden=true;reset()`; `finMenu.onclick`: `$('finish').hidden=true;openStart()`.
- Loop guard: `const blocked=rot||!$('start').hidden||!$('finish').hidden;`.

**Steps:**
- [ ] Implementasi; `node --check`.
- [ ] Playwright: paksa selesai lewat hook `window.__finish=()=>{showFinish(1, 123456, 40123)}` → `#finish` terlihat, `#medal` class `gold`, judul `Juara 1!`; klik `#finAgain` → tertutup, countdown ulang.
- [ ] `localStorage` key `best:0:grand:normal` terisi saat lap selesai (simulasikan `best=0;` → panggil handler lap manual atau biarkan hook `__lap(t)`).
- [ ] Commit `feat: layar finis, medali, rekor lap`.

### Task 7: Pause menu + auto-pause

**Files:** JS 253–254, 308–310; markup `#pause` + tombol `#bar`.

**Interfaces:**
- `let paused=false;` `function setPause(v){if(!$('start').hidden||$('finish').hidden===false)return; paused=v; $('pause').hidden=!v; if(v)for(const k in keys)keys[k]=0;}`
- `onkeydown`: `if(e.code==='Escape'||e.code==='KeyP'){setPause(!paused);e.preventDefault();return}` sebelum kontrol lain; saat `paused` abaikan input gas/setir.
- `onblur`/`document.visibilitychange`(hidden) → `if(go)setPause(true)`.
- Loop guard `blocked||paused` → `last=now; R.render(S,C); return`.
- Markup `#pause[hidden]` (z-index 34): judul "Jeda", tombol `#pauResume` "Lanjut", `#pauRestart` "Ulang", `#pauMenu` "Menu utama".
- `#bar` tambah tombol `#pbtn` ikon ⏸ / title "Jeda (Esc)".

**Steps:**
- [ ] Implementasi; `node --check`.
- [ ] Playwright: mulai lari, tekan Escape → `#pause` tampil, `__ls().go` tetap true tapi waktu berhenti (x,z diam 500 ms); Escape lagi → lanjut; `window.dispatchEvent(new Event('blur'))` → pause.
- [ ] Commit `feat: pause menu dan auto-pause`.

### Task 8: Audio lengkap (mesin, ban, benturan, beep)

**Files:** JS 282–284, 339, collision 323, drift 343.

**Interfaces:**
- `let ac,eng,engG,engF,skG,skF,master,snd=false,noiseBuf;`
- `function initAudio(){if(ac)return;ac=new AudioContext();master=ac.createGain();master.gain.value=.6;master.connect(ac.destination); noiseBuf=1 dtk noise; eng=osc saw + engF lowpass 500 + engG; skSrc=noise loop → skF bandpass 1900 Q2 → skG;}`.
- `snd` toggle memanggil `initAudio();ac.resume();` lalu set flag; teks tombol sama.
- `function beep(f,d=.1){if(!ac||!snd)return;const o=ac.createOscillator(),g=ac.createGain();o.frequency.value=f;g.gain.setValueAtTime(.25,ac.currentTime);g.gain.exponentialRampToValueAtTime(.001,ac.currentTime+d);o.connect(g).connect(master);o.start();o.stop(ac.currentTime+d)}`
- `function thud(v){if(!ac||!snd)return;const s=ac.createBufferSource();s.buffer=noiseBuf;s.connect(master);... gain .3*clamp(v/15)}`
- Loop: `eng.frequency.setTargetAtTime(45+(Math.abs(vf)%18)*5+Math.abs(vf)+(nitOn?40:0),ac.currentTime,.05); engG.gain.setTargetAtTime(snd&&!document.hidden?.03+gas*.04:0,...)`; `skG.gain.setTargetAtTime(snd&&drift?.08:0,...)`; wall hit `if(vn>6){thud(vn);shake=...}` (shake di Task 10).
- Saat pause/tab hidden semua gain 0.

**Steps:**
- [ ] Implementasi; `node --check`.
- [ ] Playwright: klik `#snd` (headless AudioContext ok) → tidak error; `__ls().snd===true`.
- [ ] Commit `feat: audio mesin, ban, benturan, beep`.

### Task 9: Nitro

**Files:** markup `#pedals` (150), CSS `#nit` + `#nbar`, JS kontrol 248–255, fisika 317–323, HUD, efek 343–345.

**Interfaces:**
- `let nit=0,nitHeld=false,nitOn=false;`
- Input: `ShiftLeft/ShiftRight` keyboard, gamepad `btn(5)`/`btn(1)`, tombol `#nit` (pointerdown/up di loop handler seperti `#hb`).
- Loop: `nitOn=nitHeld&&nit>.02&&gas>0&&go;` drain `nit=Math.max(0,nit-(nitOn?.38:0)*dt)`; isi `if(drift)nit=Math.min(1,nit+dt*.22);` plus bonus `nit=Math.min(1,nit+Math.min(.05,chain*.00002))` saat drift hold selesai.
- Fisika: `const cap=off?45:70*(nitOn?1.3:1); if(gas)vf+=gas*24*dt*(nitOn?1.6:1)*Math.max(0,1-vf/cap); if(nitOn&&!gas)...` → nitro hanya butuh gas.
- Flame: 2 sprite aditif oranye di belakang knalpot (`x-fx*2.1±.35`) opacity `nitOn?.9:0`, skala acak; `C.fov` +8 saat nitOn (gabung rumus fov).
- HUD: bar tipis `#nbar` di atas `#spd` (lebar 100%, tinggi 4px, isi gradient biru→ungu lebar `nit*100%`) atau di dalam canvas gauge (arc kecil kanan-bawah) — pilih elemen `.p` `#nbar` di dalam wrapper `#nitWrap` tak perlu; cukup `<div id="nbar"><i></i></div>` positioned top: calc(100% ...). Simplest: `#nbar` di dalam `#hud` sebagai kolom ke-5 "Nitro" dengan bar `<i style="width:%">`. HUD `.col:last-of-type{display:none}` di mobile menyembunyikan ini, jadi pakai elemen fixed di atas `#spd`? Simpel: tambah kolom Nitro di `#hud` dan ubah CSS mobile agar hanya kolom Terbaik yang disembunyikan (`.col:nth-of-type(...)`) — atau tampilkan bar di atas pedal. Pilih: bar tipis fixed `#nbar` tepat di atas `#pedals` (`right:12px;bottom:calc(pedal height + 14px)`) lebar 120px.
- Tombol `#nit` di `#pedals` (order 1, setelah Drift) label "Nitro", `.on` biru-ungu.

**Steps:**
- [ ] Implementasi; `node --check`.
- [ ] Playwright: `__ls().nit` naik setelah simulasi drift (paksa `chain`/`nit` lewat hook `window.__nit=v=>{nit=v}`), tahan Shift+W 1.5 dtk → `__ls().nitOn` true saat gas, `vf` > baseline; tombol `#nit` ada dan terlihat di mobile landscape; tidak overlap `#spd` (rekursi cek rect).
- [ ] Commit `feat: nitro`.

### Task 10: Kamera kokpit, shake, indikator rival

**Files:** JS 249–250 (`nextCam`), 332–337 (kamera), 343 (drift)/323 (collision), markup `#riv`, CSS.

**Interfaces:**
- `const nextCam=()=>cam=(cam+1)%5;` urutan: 0 chase dekat, 1 chase jauh, 2 hood/bumper (lama cam2), 3 orbit (lama cam3), 4 kokpit.
- Simpan `let playerDriver=null,steerW=null;` di callback GLTF (`playerDriver=driver; steerW=m.getObjectByName('steering_wheel')`).
- `if(cam==4)`: posisi mata lokal `(0.35,1.14,0.0)` (ruang mobil: x kanan, z depan): `ex=x+Math.cos(h)*.35+Math.sin(h)*.0; ez=z-Math.sin(h)*.35; want.set(ex,1.14,ez); look.set(ex+Math.sin(h+st*.18)*10,1.08,ez+Math.cos(h+st*.18)*10);` FOV 74 + kecepatan. `playerDriver.visible=(cam!==4)`; `if(steerW)steerW.rotation.z=-st*1.8;`.
- Jangan ikut `body.rotation.z` (body miring) untuk kamera — boleh diabaikan.
- Shake: `let shk=0;` collision `if(vn>6){shk=Math.min(1,shk+vn/28)}`; off-road `if(off&&Math.abs(vf)>15)shk=Math.max(shk,.25*Math.abs(vf)/70)`; setiap frame `if(shk>.001){want.x+=(Math.random()-.5)*shk*.6;want.y+=(Math.random()-.5)*shk*.4;want.z+=(Math.random()-.5)*shk*.6;shk*=Math.exp(-5*dt)}`.
- Indikator rival: `<div id="riv" hidden><svg arrow…></svg></div>` fixed dekatan HUD pojok kiri atas (di bawah `#hud`, kiri `12px`, top `64px`); tiap frame cari rival terdekat (`e` jarak); bila `e<70` tampil, panah diputar `Math.atan2(ex,ez)-h` (derajat), warna `--hot`; selain itu `hidden`.
- Tombol `#cam` title/aria `Kamera: <nama>` dengan `CAM_NAMES=['Chase','Chase jauh','Hood','Orbit','Kokpit']`.

**Steps:**
- [ ] Implementasi; `node --check`.
- [ ] Playwright: tekan `KeyC` 5× kembali ke cam 0; set `cam=4` lewat hook `window.__cam=c=>{cam=c}` dan screenshot → interior terlihat, driver tidak menutupi; `__ls().drvVis===false` di cam 4 dan `true` di cam 0; `#riv` tampil saat rival dekat (mode grand).
- [ ] Commit `feat: kamera kokpit, shake, indikator rival`.

### Task 11: 6 mobil pemain (preset warna/livery)

**Files:** JS 200 (`paint`), 224 (`driver`), `CARS` definisi.

**Interfaces:**
- `const CARS=[{name:'Rosso Senja',color:0x8c0a10,accent:0xffffff,rim:0xdfe2e6,suit:0x24272d},{name:'Biru Teluk',color:0x0b3d91,accent:0xffffff,rim:0xdfe2e6,suit:0x101522},{name:'Kuning Puncak',color:0xe8a800,accent:0x111316,rim:0x1a1c20,suit:0x1c1c22},{name:'Hijau Hutan',color:0x1f7a45,accent:0xf2f4f7,rim:0x2a2d33,suit:0x14201a},{name:'Ungu Neon',color:0x7a2ff2,accent:0xffffff,rim:0x161616,suit:0x1b1230},{name:'Putih Salju',color:0xe9ecef,accent:0x8c0a10,rim:0xb8bcc4,suit:0x2a2d33}];`
- `function applyCar(c)`: `paint.color.set(c.color);` driver suit/helmet — driver sudah dibuat; perubahan suit butuh rebuild driver: hapus `playerDriver` dari `body`, `playerDriver=makeDriver(c.suit,c.color)`, posisi sama; `steerW` tetap dari model; `chrome.color.set(c.rim)`.
- Swatch di layar mulai menampilkan warna; `startGo` memanggil `applyCar(CARS[cfg.car])`.
- Rival warna ambil dari `RIVAL_COLORS` (tetap).

**Steps:**
- [ ] Implementasi; `node --check`.
- [ ] Playwright: pilih mobil ke-4 (indeks 3) di start, mulai, `__ls().car===3`; screenshot chase menunjukkan body hijau; ganti ke indeks 5 → putih.
- [ ] Commit `feat: 6 pilihan mobil`.

### Task 12: Verifikasi akhir menyeluruh + laporan

**Files:** `/tmp/opencode/verify.mjs` (baru), tidak mengubah `index.html` kecuali bug.

**Steps:**
- [ ] Jalankan server `python3 -m http.server 8731` di worktree; `node --check`.
- [ ] Skrip verifikasi: desktop 1280×720 (start → pilih semua opsi → mulai → countdown → lari 6 dtk → pause → lanjut → screenshot cam kokpit, nitro, finish hook, medali), mobile landscape 800×360 (semua tombol terlihat, rect `spd.right < brk.left < nit.left < gas.left`?), mobile portrait 360×800 (overlay putar aktif). Kumpulkan `pageerror` = 0 di semua.
- [ ] Rekam screenshot sebelum/sesudah di `/tmp/opencode/besar-*.png`, tampilkan di laporan.
- [ ] Commit `chore: verifikasi akhir` (bila ada perbaikan → commit perbaikan).
- [ ] Laporan akhir bahasa Indonesia: file diubah, verifikasi, asumsi, risiko.
