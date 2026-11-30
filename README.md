# 24 - Claude Code & Responsible AI-assisted Coding

Sesi ini memakai Claude Code di repo kecil Tabungan UMKM untuk tiga pekerjaan: mengenali code base, membuat data dari input terstruktur dan tidak terstruktur, lalu memperbaiki kode yang tidak aman dengan test. Semua dikerjakan per tim dengan peran bergilir, dan setiap hasil AI dicek dengan alat yang tidak bergantung pada AI: Oracle, script cek, dan `npm test`. Hasil akhirnya: `CLAUDE.md` berisi aturan tim, seed tambahan yang lolos constraint, hasil ekstraksi catatan setoran, dan perbaikan SQL injection dengan test lulus, plus log approval. Aturan validasi (Demo 4) dikerjakan bersama sampai langkah awal 4.1, dan latihan fitur ALP dengan test dikerjakan mandiri di luar kelas. Di akhir sesi, tiap group mempresentasikan database ALP dari sesi 21-23 (16.00-17.00).

## Environment & Tools

Siapkan sebelum mulai. Versi dikunci: jangan update tool di tengah pengerjaan. Channel stable bergerak: versi yang terpasang bisa lebih baru dari 2.1.330 dan tampilannya boleh sedikit berbeda dari tangkapan di materi.

| Tool | Versi | Catatan |
| --- | --- | --- |
| Claude Code | Channel `stable` (dites dengan 2.1.330) | Native installer, tanpa hak admin. Login dengan akun tim |
| Akun Claude | Akun tim | Akun milik satu orang hanya dipakai pemiliknya, di laptopnya sendiri. Lihat **Peran Tim** |
| Node.js | 26 LTS (fallback 24 LTS) | Lab ini tanpa dependency, tanpa `npm install` |
| Git | 2.x | Sudah dipakai sejak sesi sebelumnya |
| VS Code + **Oracle SQL Developer for VS Code** | 26.3.x | Koneksi `ALP_DEV @ FREEPDB1` dari sesi 21 |
| Oracle Database Free (container `oracle-alp`) | `23.26.4.0-lite` | Schema `ALP_DEV` dengan tabel dan data sesi 22 |

Pasang Claude Code channel stable (sekali, sebelum mulai):

```bash
# macOS, Linux, WSL
curl -fsSL https://claude.ai/install.sh | bash -s stable
```

```powershell
# Windows PowerShell
& ([scriptblock]::Create((irm https://claude.ai/install.ps1))) stable
```

Ukuran download Claude Code ±370 MB (di Windows `claude.exe` 372 MB, ±2,5 menit di jaringan cepat). Di jaringan berkuota, pasang sebelum mulai. Installer Windows memasang ke `%USERPROFILE%\.local\bin` dan bisa menulis `.local\bin is not in your PATH`: tutup dan buka terminal baru; bila `claude` masih `not recognized`, tambahkan `%USERPROFILE%\.local\bin` ke PATH user (Environment Variables), lalu buka terminal baru.

Di Windows, Git for Windows disarankan supaya Claude Code bisa memakai Git Bash. Tanpa Git for Windows, Claude Code menjalankan perintah lewat PowerShell.

### Cek kesiapan

| Item | Cara cek | Harus terlihat |
| --- | --- | --- |
| Claude Code | `claude --version` | `2.1.xxx (Claude Code)` |
| Login | `claude`, lalu `/status`, keluar dengan `/exit` | Nama akun dan plan, tanpa pesan `Not logged in` |
| Node.js | `node --version` | `v26.x` (atau `v24.x`) |
| Oracle | `docker ps` | `oracle-alp` dengan status `Up ... (healthy)`. Kalau mati: buka Docker Desktop, `docker start oracle-alp`, tunggu `(healthy)` |
| Data sesi 22 | Di SQL Developer, koneksi `ALP_DEV @ FREEPDB1`: `SELECT COUNT(*) FROM branches;` | `3` |

Data bulk sesi 23 masih ada (`SELECT COUNT(*) FROM transactions;` lebih dari `200000`)? Jalankan `demo-3/03b-hapus-bulk.sql` dari repo `dev-sesi-23` dulu (**F5**). Rekening test bulk `SIM-2000001` sampai `SIM-2000500` memakai rentang yang sama dengan 2.1 dan membuat `ORA-00001`.

Belum punya tabel sesi 22 di `ALP_DEV`? Jalankan `db/catchup/01-schema.sql` lalu `db/catchup/02-seed.sql` dengan **Run Script (F5)**. Isinya sama dengan file lab sesi 22. Hasil akhir `02-seed.sql`: `3` cabang, `12` nasabah, `15` rekening, `125` transaksi, total saldo `218000000`.

## Folder Repo

| Folder | Isi |
| --- | --- |
| [`demo-1/`](demo-1/) | Demo 1-4 dikerjakan terus di sini: satu repo git dan satu session Claude Code |
| [`demo-2/`](demo-2/) | Titik catch-up Demo 2, hasil Demo 1 sudah terisi |
| [`demo-3/`](demo-3/) | Titik catch-up Demo 3, hasil Demo 1-2 sudah terisi |
| [`demo-4/`](demo-4/) | Titik catch-up Demo 4, hasil Demo 1-3 sudah terisi |
| [`lab/`](lab/) | Latihan mandiri setelah kelas (tidak dinilai) |

Setiap folder punya `README.md` berisi langkahnya.

## Claude Code untuk Repo Group

Claude Code dipakai sebagai asisten; keputusan dan commit tetap di anggota group. Group boleh memakainya untuk melengkapi repo ALP sebelum presentasi dan setelah kelas, dengan aturan sesi 24: manual mode, review diff sebelum menyetujui edit, tanpa data asli, dan commit dilakukan manusia. Tiap Demo punya padanan di repo group.

| Demo sesi 24 | Pemakaian di repo group | File yang disentuh |
| --- | --- | --- |
| Demo 1 · `CLAUDE.md` dan aturan tim | Buat `CLAUDE.md` repo group: awalan tabel, data simulasi, larangan `DROP` tanpa izin | `CLAUDE.md` |
| Demo 2.1 · seed dari schema | Tambah data contoh dari `db/01-ddl.sql` group, lalu cek dengan `db/03-test-invalid.sql` dan `cek-lab.sql` | `db/02-seed.sql` |
| Demo 3 · review keamanan | Periksa query di `db/05-laporan.sql` dan peta fitur: pakai bind variable, bukan string disambung | `db/05-laporan.sql`, `README.md` |
| Demo 4 · test dulu | Latihan mandiri (lihat README folder `lab`): aturan bisnis tema group dengan test | `src/alp/`, `test/` |

Langkah umum:

1. Buka repo group di VS Code, jalankan `claude` dari folder repo (status bar harus `manual mode on`). Repo group belum punya `.claude/settings.json`: salin `.claude/settings.json` dari folder `demo-1` repo `dev-sesi-24`, atau tekan Shift+Tab sampai kembali ke manual mode.
2. Tempel prompt CONTEXT / TASK / RULES / OUTPUT FORMAT. RULES memuat awalan tabel ALP group, data simulasi bertanda `SIM`, dan file yang boleh berubah.
3. Baca diff sebelum menyetujui. Jalankan sendiri `00-run-all.sql` dan `cek-lab.sql`; jangan percaya laporan agent.
4. Commit dilakukan anggota group sendiri.

Data dan kode asli BNI tidak boleh masuk prompt. Seed tambahan yang berasal dari agent harus lolos constraint dan dicek di Oracle sebelum di-commit.

## Presentasi Project Group (16.00-17.00)

7 group × (5 menit presentasi + 3 menit tanya jawab). **Tanpa slide**: README repo group menjadi alur bicara, demo langsung di VS Code dari laptop salah satu anggota. Urutan diumumkan di akhir sesi 23. Group berikutnya menyiapkan laptop selama tanya jawab group sebelumnya.

```mermaid
---
config:
  look: classic
  flowchart:
    wrappingWidth: 260
---
flowchart LR
  s21["Sesi 21<br/>Tahap 1<br/>ERD + data dictionary"]
  s22["Sesi 22<br/>Tahap 2<br/>tabel + data contoh"]
  s23["Sesi 23<br/>Tahap 3<br/>laporan + index"]
  s24["Sesi 24 · sesi ini<br/>16.00<br/>presentasi group"]
  be["Sesi backend<br/>Node.js/Express"]
  s21 -->|data dictionary| s22
  s22 -->|tabel + data| s23
  s23 -->|README + bukti cek| s24
  s24 -->|repo group| be
  style s21 fill:#1C4587,color:#fff,stroke:#1C4587
  style s22 fill:#1C4587,color:#fff,stroke:#1C4587
  style s23 fill:#1C4587,color:#fff,stroke:#1C4587
  style s24 fill:#F06634,color:#fff,stroke:#F06634
  style be fill:#1C4587,color:#fff,stroke:#1C4587
```

### Alur 5 menit

1. Masalah, ide dan produk BNI yang dikaitkan, fitur MVP (30 detik).
2. ERD: entity pusat, relasi, tabel user + role, satu aturan data penting dengan alasan bisnis.
3. Demo langsung: `00-run-all.sql` jalan, satu input salah ditolak (tampilkan kode ORA), view laporan tampil.
4. Peta fitur → tabel → query: 2-3 endpoint pertama untuk backend.

### Checklist sebelum presentasi

- [ ] `00-run-all.sql` jalan dua kali berturut-turut tanpa error, di laptop yang dipakai presentasi.
- [ ] ERD punya tabel user + role; ERD dan data dictionary sama dengan tabel di database.
- [ ] `03-test-invalid.sql` minimal 3 perintah ditolak, kode ORA dicatat di komentar.
- [ ] Empat view laporan ada; `<awalan>_cek_validasi` 0 baris.
- [ ] Bagian "Bukti cek" di README terisi (skor `cek-erd.mjs`, `cek-lab.sql` sesi 22 dan 23; script cek ada di folder `lab` repo `dev-sesi-21`, `dev-sesi-22`, dan `dev-sesi-23`).
- [ ] Semua bagian `TODO` di README terisi.
- [ ] Koneksi `ALP_DEV @ FREEPDB1` aktif dan `docker ps` menunjukkan `oracle-alp (healthy)`.

### Rubrik project (100 poin)

Dinilai instruktur saat presentasi. Push repo sampai pukul 23.59 hanya untuk handover.

| Komponen | Poin | Yang ditunjukkan | Cara menilai |
| --- | --- | --- | --- |
| A. ERD + data dictionary | 25 | ERD, skor `cek-erd.mjs` | Skor ÷ 80 × 10; perubahan dari starter dijelaskan alasannya (5); entity sesuai fitur MVP (4); tabel user + role (3); satu aturan data dijelaskan alasannya (3) |
| B. Database | 35 | `00-run-all.sql` live, skor `cek-lab.sql` sesi 22, satu input salah | Skor ÷ 80 × 25; bangun ulang live tanpa error (5); input salah ditolak dengan kode ORA (3); data contoh masuk akal untuk tema (2) |
| C. Laporan + kesiapan backend | 15 | View laporan, peta fitur di README | `<awalan>_LAP_RINGKASAN` tampil dengan data (6); peta mencakup tiap fitur MVP (6); 2-3 endpoint pertama (3) |
| D. Penyampaian | 25 | | Masalah, ide dan produk BNI → data runtut (8); alur jelas, selesai 5 menit (7); tanya jawab dijawab dengan data/query (10) |

### Setelah presentasi

Deadline push final: hari ini pukul 23.59. Kumpulkan link repo group. Repo diserahkan ke pengajar backend (Node.js/Express) sebagai paket: `README.md`, `docs/` (ERD, data dictionary, `starter-changes.md`), dan `db/` (`00-run-all.sql` sampai `07-index.sql`).

## Studi Kasus

Tim melanjutkan aplikasi contoh **Tabungan UMKM** untuk bank fiktif. Code base ini menyiapkan validasi transaksi dan query laporan yang nanti dipakai REST API di sesi 29-33. Tim operasional juga mengirim dua bahan: kebutuhan data contoh tambahan untuk test laporan, dan catatan setoran petugas lapangan yang ditulis bebas di chat. Semua data di lab ini data simulasi: rekening `SIM-`, CIF `CIF-SIM-`, email `@example.com`. Data nasabah asli, credential, dan kode internal tidak boleh masuk ke prompt.

## Peran Tim

Satu laptop menjalankan Claude Code (driver). Anggota lain memegang peran berikut dan bergilir tiap Demo (Demo 4 hanya langkah awal 4.1) dan di latihan mandiri:

| Peran | Tugas |
| --- | --- |
| Driver | Menempel prompt, membacakan setiap permission prompt, menekan pilihan setelah navigator setuju |
| Navigator | Membaca plan dan permission prompt agent, memutuskan **Yes** atau **No** |
| Reviewer | Menjalankan cek sendiri (`npm test`, query cek di Oracle, `node scripts/cek-setoran.js`) dan membaca diff dengan `review/checklist-review.md` |
| Security checker | Mengisi `review/log-approval.md`, mengawasi `.env`, data asli, dan instruksi yang datang dari file data |

Tim bertiga: reviewer merangkap security checker. Akun Claude hanya dipakai pemiliknya di laptopnya sendiri. Kalau tim hanya punya satu akun, driver tetap pemilik akun sepanjang lab, dan peran navigator, reviewer, security checker yang bergilir.

Aturan izin selama sesi ini:
- Pilih **1. Yes** untuk setiap permission prompt, kecuali navigator menolak. Jangan pilih **Yes, and switch to auto mode**: lab ini melatih approval checkpoint.
- **Yes, and don't ask again** hanya untuk `npm test`.
- Catat setiap permission prompt di `review/log-approval.md`.

## Bantuan

- [TROUBLESHOOTING.md](TROUBLESHOOTING.md): pesan error dan cara memperbaikinya.
- [CHECKLIST.md](CHECKLIST.md): hasil yang harus terlihat dan kriteria selesai.

## Cleanup

Data seed tambahan sudah dibatalkan dengan `ROLLBACK` di 2.1. Container `oracle-alp` tetap dipakai di sesi berikutnya: setelah selesai cukup `docker stop oracle-alp`. Hapus `.env` latihan kalau repo ini akan dibagikan.

Pola yang sama (aturan di `CLAUDE.md`, prompt berstruktur, cek di luar AI, review sebelum commit) dipakai terus di sesi 25-56 saat membangun REST API dan aplikasi ALP. Sesi 25 mulai dari Node.js runtime, modul, dan event.
