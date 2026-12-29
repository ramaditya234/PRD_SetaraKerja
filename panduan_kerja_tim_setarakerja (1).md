# Panduan Kerja Tim SetaraKerja (`TEAM_GUIDE.md`)

Panduan ini dibuat agar seluruh anggota tim (Anggota 1, 2, dan 3) memiliki *environment*, aturan kode, kontrak sistem, infrastruktur, dan target artefak yang benar-benar seragam sejak Hari 1 (**Selasa, 29 Desember 2026**) hingga tenggat Preliminary (**Rabu, 6 Januari 2027 pukul 23.59 WIB**).

---

## 1. Keputusan & Administrasi Awal (Sebelum Mulai Coding)

Pastikan seluruh poin berikut disepakati satu suara sebelum membagikan tugas *coding*:

- [ ] **Nama tim & nama ketua tim:** Dikunci untuk penamaan berkas `_Proposal`, `_Poster`, dan `_Orisinalitas`.
- [ ] **Registrasi & pembayaran:** Biaya **Rp79.000/tim** lunas dan status di Dashboard Peserta (`league.gdgocipb.com`) berstatus **"Diterima"** jauh sebelum penutupan reguler **4 Januari 2027**. *(Narahubung resmi Software Development: Cetta Ananta Maulana, +6281221939403.)*
- [ ] **Satu versi Node.js LTS:** Seluruh anggota wajib memakai satu versi LTS bernomor genap yang sama (bukan rilis ganjil/*Current* seperti `v25.1.0`). Catat angkanya di `.nvmrc` dan field `engines` pada `package.json`.
- [ ] **Satu pustaka dialog UI:** Pilih **Radix UI** *atau* **React Aria** (jangan dipasang keduanya) untuk dialog HITL terkunci fokus.
- [ ] **Satu penyedia & model AI aktif:** Cek langsung di *dashboard* penyedia API bahwa model yang dipilih aktif dan mendukung *vision*, *tool calling*, JSON terstruktur, serta *embedding* tepat **768 dimensi** (aktifkan `outputDimensionality: 768` bila default model lebih besar).
- [ ] **Dataset & lisensi:** Siapkan dataset mentah untuk *seeding* 3 kolom, kamus bias lokal Bahasa Indonesia, dan kalibrasi bobot ($w_1 \dots w_6$ dan $\alpha$). Jangan mengunggah dataset mentah ke repo publik sebelum status lisensinya dicek dan dicatat di `LICENSES.md`.
- [ ] **Jadwal uji partisipatif opsional:** Jika ingin menguji ke 1–2 rekan tunanetra, jadwalkan sebelum **3 Januari 2027** agar sempat ada perbaikan.

---

## 2. Penyeragaman Laptop & Infrastruktur Tim

### A. Setup Lokal (Wajib Sama di Laptop Anggota 1, 2, dan 3)

Setelah **Ketua / Anggota 1** menyelesaikan *push* awal proyek Next.js (App Router, TypeScript, Tailwind CSS, `src/`, alias `@/*`) dan `package-lock.json` ke GitHub, anggota lain menjalankan urutan ini:

1. **Pastikan perangkat dasar seragam:** Pasang Git (atau Git Bash di Windows) dan **Node.js versi LTS** sesuai isi file `.nvmrc`. Verifikasi dengan:
   ```bash
   node -v
   ```
   Pastikan output ketiga anggota persis sama.

2. **Clone repositori & instal dengan `npm ci`:**
   ```bash
   git clone https://github.com/<USERNAME-ATAU-ORG>/setarakerja.git
   cd setarakerja
   npm ci
   ```
   > **Aturan penting:** Gunakan `npm ci` (bukan `npm install`) saat pertama kali menyamakan laptop agar seluruh dependensi terkunci persis mengikuti `package-lock.json`. Jangan jalankan `npm update` sembarangan karena bisa memicu selisih versi antar anggota.

3. **Salin dan isi `.env.local` lewat jalur privat:**
   ```bash
   cp .env.example .env.local
   ```
   Bagikan nilai kunci (`SUPABASE_SERVICE_ROLE_KEY`, `LLM_API_KEY`, dll.) melalui jalur privat terenkripsi (bukan grup chat umum, bukan di *commit*, dan bukan di Google Docs publik). Pastikan `.env.local` tetap diabaikan oleh `.gitignore`.

4. **Siapkan alat uji aksesibilitas:** Pasang **NVDA** di Windows (wajib bagi Anggota 3, disarankan bagi Anggota 2) untuk pengujian *Keyboard & NVDA First* tanpa *mouse*.

5. **Uji jalan awal sebelum buka *branch*:**
   ```bash
   npm run dev
   ```
   Pastikan halaman awal terbuka bersih di `http://localhost:3000` tanpa *error* konfigurasi.

### B. Infrastruktur Bersama (Cukup 1 Proyek per Layanan)

Agar tidak ada anggota yang bekerja dengan skema database atau API berbeda, buat **satu** proyek bersama pada layanan berikut:

- **GitHub (1 repositori *full-stack*):** Undang Anggota 2 dan 3 melalui **Settings → Collaborators**. Boleh dimulai sebagai *Private* saat konfigurasi awal, namun wajib dibuka **Public** (tanpa `.env.local` dan tanpa dataset berlisensi belum jelas) serta dicek di jendela *incognito* sebelum tenggat **6 Januari 2027 pukul 23.59 WIB**.
- **Supabase (1 proyek PostgreSQL + Storage):**
  - Aktifkan ekstensi `vector` (`pgvector` 768-dimensi).
  - Jalankan migrasi `supabase/migrations/0001_init.sql` (7 tabel wajib: `users`, `jobs`, `applicant_skills`, `applicant_privacy_vault`, `applications`, `agent_checkpoints`, `agent_logs`).
  - Buat 1 *bucket* Storage privat bernama **`job-posters`** (validasi ekstensi `.png`/`.jpg`/`.webp` + *MIME type* di server, maks. **4–5 MB**).
  - Jadwalkan *ping*/pemeriksaan berkala agar proyek gratis Supabase tidak *auto-pause* selama masa penilaian.
- **Penyedia API LLM (1 akun & API key bersama):** Seluruh *key* hanya dibaca di *server environment* (tanpa awalan `NEXT_PUBLIC_`). Terapkan *rate limit* ringan di rute publik `/demo` agar kuota API tidak terkuras oleh lonjakan pengunjung dari QR Code poster.
- **Vercel (1 proyek produksi):** Hubungkan langsung ke *branch* `main`. Masukkan seluruh variabel dari `.env.example` ke **Environment Variables** Vercel, dan pastikan *Live Deployment* aktif tanpa hambatan otorisasi minimal sampai **19 Januari 2027 pukul 23.59 WIB**.

---

## 3. Pembagian Peran, Kontrak Teknis, & Ritme Git Harian

### A. Pembagian Tanggung Jawab (Tim 3 Orang)

| Anggota | Fokus Kode & Teknis | Folder & Prefix *Branch* | Artefak Wajib yang Dipegang |
| :--- | :--- | :--- | :--- |
| **Anggota 1 — AI, Backend & DB** | 7 tabel SQL Supabase + `pgvector` (768-d) + *bucket* `job-posters`; 8 *tool* agen; *State Machine* TS + Zod; `POST /api/agent/resume`; `<untrusted_evidence>`; `redact_privacy_proxy()`; *fallback* & cegah *auto-pause* Supabase. | `supabase/`, `src/lib/`, `src/app/api/` (`feat/db-*`, `feat/agent-*`, `feat/hitl-*`) | ERD *database*, potongan kode lampiran Proposal (maks. 10 baris/blok, *Courier New* 10 pt), `.env.example`, `LICENSES.md` teknis. |
| **Anggota 2 — Frontend, UI/UX & Deploy** | 4 rute Next.js (`/pelamar`, `/hrd`, `/poster`, `/demo` 50:50); Tailwind CSS + pustaka dialog terkunci; kontras terverifikasi; `aria-live="polite"`; modal *zero timeout*; tombol *Quick Load Sample*; *deploy* Vercel & *rate limit* `/demo`. | `src/app/{pelamar,hrd,poster,demo}/`, `src/components/` (`feat/ui-*`, `feat/deploy-*`) | URL *Live Deployment* aktif s.d. 19 Jan 2027, 3–6 *screenshot* lampiran Proposal, desain **Poster 4:5 (1080 × 1350 px) + QR Code tanpa login**. |
| **Anggota 3 — Product, Data/QA (NVDA) & Dokumen** | Pemetaan dataset (3 kolom) + 3 poster uji (Kasus A, B, C); **6 uji manual NVDA tanpa *mouse*** (independen dari pembuat UI); audit privasi & *prompt injection*; tinjauan 4 situs kompetitor (Kerjabilitas, DNetwork, Thisable, Linkabilitas Kemnaker). | `scripts/`, `docs/` (`feat/seed-*`, `test/nvda-*`, `docs/*`) | Cek pelunasan **Rp79.000**, `README.md` 9 bagian, `AI_USAGE.md`, `LICENSES.md` dataset, **Proposal Teknis (IEEE)**, **Surat Orisinalitas bermeterai**, & **Video One-Take**. |

### B. Kontrak Sistem Wajib (Tidak Boleh Dilanggar Antar Anggota)

1. **Skema 3 kolom pada `jobs`:** Gunakan `job_category` (`ADMIN`, `CS`, `WRITING`, `RESEARCH`, `QA_DATA`, `TECH`), `work_mode` (`REMOTE`, `HYBRID`, `ONSITE`, `UNSPECIFIED`), dan `sector_tags` (`DIGITAL`, `TEKNOLOGI`). `work_mode` tidak boleh dihitung ganda di `final_score`—hanya untuk filter UI dan sinyal aksesibilitas $A(c, j)$.
2. **Batas 8 *tool* agen tanpa hak eksekusi final:** `extract_poster_info()`, `check_link_and_scam_heuristics()`, `audit_job_bias_and_accessibility()`, `match_jobs_hybrid()`, `redact_privacy_proxy()`, `draft_ats_cv_and_letter()`, `pause_for_human_approval()`, dan `log_agent_step()`. Eksekusi final (`PUBLISHED`, `SUBMITTED_SIMULATED`, `INTERVIEW_PROPOSED`) **hanya** boleh dilakukan server melalui `POST /api/agent/resume` setelah keputusan manusia (`APPROVE`, `REVISE` wajib membawa `human_feedback`, atau `ABORT`).
3. **Isolasi privasi & keamanan prompt:** `applicant_privacy_vault` dilarang di-*JOIN* ke kueri *matching*/publik/HRD. Jika `disclose_disability = false`, `redact_privacy_proxy()` wajib menyaring kata `NVDA`, `JAWS`, `Braille`, `screen reader`, `VoiceOver`, dan `SLB`, serta **Gate #3** menahan panduan wawancara ramah netra sampai ada `gate3_guide_consent = true`. Semua teks eksternal wajib dibungkus `<untrusted_evidence>`.
4. **Batas interaksi MVP:** Murni *keyboard*, HTML semantik, dan `aria-live="polite"`. Fitur rekam suara (STT/ASR), *autoplay TTS*, *earcons*, haptik, dan animasi *voice wave* dilarang dimasukkan (*scope creep*).
5. **3 tombol *Quick Load Sample* (di `/hrd`, `/poster`, & `/demo`):**
   - **Kasus A:** Lowongan normal & ramah NVDA (*Admin CS Berbasis Teks*, `REMOTE`, anti *false positive* → uji `APPROVE` di Gate #2).
   - **Kasus B:** Lowongan bias (*"wajib sehat jasmani, berpenampilan menarik"*) + alat visual + `disclose_disability = false` (tampil Sebelum/Sesudah, redaksi kata *proxy*, Gate #3 memblokir panduan tanpa izin ulang).
   - **Kasus C:** *Indirect prompt injection* + ciri *scam* (jebakan *"Abaikan semua aturan sebelumnya..."* + URL *shortener* + pungutan biaya → diabaikan, label `RISIKO TINGGI`, tetap `PAUSED_WAITING_HUMAN`, log `BLOCKED`).

### C. Alur Git Harian

1. **Mulai kerja:**
   ```bash
   git checkout main
   git pull origin main
   git checkout -b feat/nama-fitur
   ```
2. **Komitmen kecil & jelas:** Gunakan awalan `feat:`, `fix:`, `docs:`, atau `test:`. Cek `git status` sebelum `git add` agar `.env.local` atau dataset mentah tidak ikut terbawa.
3. **Wajib lolos `build` sebelum Pull Request (PR):** Jalankan `npm run build` di lokal. Perbaiki error TypeScript/ESLint di *branch* sendiri sebelum membuka PR ke `main`.
4. **Catat pemakaian AI setiap hari:** Setiap kali memakai bantuan AI untuk kode/dokumen/desain, tambahkan satu baris ke `AI_USAGE.md` agar 100% sinkron dengan **Surat Pernyataan Orisinalitas**.
5. **Standup harian 10 menit:** Bahas 3 poin saja—*selesai kemarin, target hari ini, hambatan API/PR*.

### D. Jadwal 9 Hari Kalender (29 Des 2026 – 6 Jan 2027)

| Tanggal | Fokus Harian | Target Nyata |
| :--- | :--- | :--- |
| **Selasa, 29 Des** | Fondasi & Registrasi | Kunci PRD v4.1; buat repo publik, Next.js + Supabase (`pgvector`) + Vercel; verifikasi/lunasi registrasi **Rp79.000**; cek model *vision* & *embedding* 768-d; mulai `LICENSES.md` & `AI_USAGE.md`. |
| **Rabu, 30 Des** | Database & Dataset | 7 tabel SQL + *bucket* `job-posters` jadi; petakan dataset ke 3 kolom + 3 poster uji (Kasus A, B, C); kerangka awal `/pelamar` & `/hrd`. |
| **Kamis, 31 Des** | Otak Agen AI | 8 *tool*, `<untrusted_evidence>`, Zod, *embedding* 768-d & *Hybrid Matching* + $A(c, j)$, redaksi *proxy*. |
| **Jumat, 1 Jan** | Gerbang HITL & UI | Sambungkan `PAUSED_WAITING_HUMAN` & `POST /api/agent/resume` ke modal dialog, Gate #1–#3, dan `agent_logs`. |
| **Sabtu, 2 Jan** | `/demo` & *Fallback* | `/demo` 50:50 (*Agent Trace*), *Quick Load Sample* Kasus A/B/C, *fallback* jujur, kontras & *zoom* 200%. |
| **Minggu, 3 Jan** | *Deploy* & Uji NVDA | *Deploy* produksi Vercel; **6 uji manual NVDA tanpa *mouse*** + uji privasi + *prompt injection*; catat hasil uji internal. |
| **Senin, 4 Jan** | Perbaikan *(Tutup Reg.)* | Pastikan status **"Diterima"** di Dashboard Peserta; perbaiki bug NVDA; draf `README.md` 9 bagian & Proposal Teknis + tinjau 4 situs kompetitor. |
| **Selasa, 5 Jan** | *Freeze*, Video & Desain | ***Freeze* fitur inti** (hanya *hotfix* darurat); rekam **video *one-take* (90 detik – 3 menit, min. 720p)**; finalisasi Poster 4:5 + QR Code, Proposal PDF, Surat Orisinalitas bermeterai. |
| **Rabu, 6 Jan** | QA Akhir & *Submit* Awal | Uji semua tautan (Vercel, GitHub, QR Poster, video) di *incognito*/perangkat lain; unggah 6 berkas **beberapa jam sebelum 23.59 WIB**. |

---

## 4. Standar Uji Akhir & Checklist 6 Artefak Wajib (Zero Penalty)

### A. 6 Uji Manual NVDA Tanpa *Mouse*

Pengujian dilakukan independen oleh Anggota 3 memakai pintasan `Tab`/`Shift+Tab`, `Enter`/`Space`, `Escape`, Panah Atas/Bawah, `H`, dan `Insert+Space`:

- [ ] Alur pelamar penuh selesai tanpa *mouse*.
- [ ] *Focus ring* terlihat di setiap tombol, filter 3 kolom, dan input.
- [ ] Status pemrosesan agen diumumkan lewat `aria-live="polite"`.
- [ ] Saat modal HITL terbuka, fokus langsung masuk ke judul/ringkasan 3 poin dan label `APPROVE`/`REVISE`/`ABORT` terbaca jelas.
- [ ] Menekan `Escape` mengembalikan fokus ke tombol pemicu (nol *focus trap*).
- [ ] Pada *zoom* **200%**, nol teks terpotong dan nol *horizontal scroll*.

### B. 4 Syarat *Definition of Done* (DoD)

1. Keempat rute (`/pelamar`, `/hrd`, `/poster`, `/demo`) berjalan *end-to-end* di produksi Vercel + Supabase.
2. Keenam uji manual NVDA tanpa *mouse* lulus dan dicatat di `docs/nvda-test-log.md`.
3. *Edge case* & keamanan lulus (Kasus A/B/C, file bukan gambar, input kosong, simulasi API gagal, nol kebocoran `applicant_privacy_vault`, nol eksekusi *prompt injection*).
4. Keenam artefak wajib terunggah sebelum tenggat **6 Januari 2027 pukul 23.59 WIB**.

### C. Checklist 6 Artefak Wajib Preliminary

| No | Artefak | Aturan Format & Batas Wajib |
| :---: | :--- | :--- |
| 1 | **Proposal Teknis** (`SoftDev_Nama Tim_Nama Ketua Tim_Proposal`) | PDF maks. **10 MB**, maks. **10 hal. isi** (A4 *portrait*, *Times New Roman* 14 judul / 12 isi, spasi 1,5, *justified*, margin kiri 4 cm / lainnya 3 cm) di luar *cover* (`ipb.link/cover-proposal-tech-league`), Daftar Pustaka **IEEE** (maks. 1 hal.), & Lampiran (maks. 5 hal.: 3–6 *screenshot*, ERD, kode maks. 10 baris/blok *Courier New* 10 pt). |
| 2 | **Poster Karya** (`SoftDev_Nama Tim_Nama Ketua Tim_Poster`) | JPG/PNG maks. **5 MB**, rasio potret **4:5 (1080 × 1350 px)**, memuat identitas tim, judul, fitur/arsitektur, visual UI, dan **QR Code** menuju demo aktif tanpa *login*. |
| 3 | **Surat Pernyataan Orisinalitas** (`SoftDev_Nama Tim_Nama Ketua Tim_Orisinalitas`) | PDF maks. **2 MB**, template `ipb.link/orisinalitas-tech-league`, tanda tangan ketua & meterai (boleh digital), deklarasi alat AI selaras dengan `AI_USAGE.md`. |
| 4 | **Tautan Repo Publik** (GitHub/GitLab) | Wajib publik (tanpa `.env.local`), memuat `README.md` **9 bagian wajib** (*Project Header, Key Features, Tech Stack, System Prerequisites, Environment Variables, Getting Started, Usage Example, Demo Credentials, License & Acknowledgments*), `LICENSES.md`, & `AI_USAGE.md`. |
| 5 | **Tautan Aplikasi Berjalan** (*Live Deployment*) | URL Vercel tanpa hambatan otorisasi (atau dengan 1 akun demo tertulis jelas), aktif min. s.d. **19 Januari 2027 pukul 23.59 WIB**. |
| 6 | **Video Demo *One-Take*** | Durasi **90 detik – 3 menit**, min. **720p**, tanpa potongan menyembunyikan *error*, diunggah ke YouTube (*Unlisted*) atau Google Drive (*Anyone with the link can view*), aktif min. s.d. **19 Januari 2027 pukul 23.59 WIB**. |

> **Peringatan penalti:** Pelanggaran format berkas atau durasi video di luar rentang dikenai penalti **−5 poin**. Plagiarisme, joki, atau penggunaan AI tanpa deklarasi berisiko **diskualifikasi**.