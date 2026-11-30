# Demo 3 · Perbaikan Keamanan

[Persiapan](../README.md) · [Troubleshooting](../TROUBLESHOOTING.md)

> Lanjutkan Demo ini di folder `demo-1` bila Demo sebelumnya selesai. Tertinggal? Folder ini titik catch-up: hasil Demo 1 sampai Demo 2 sudah terisi di folder ini. Buka folder ini di VS Code, lalu siapkan repo:
>
> ```bash
> git init -b main
> git add .
> git commit -m "chore: titik awal catch-up demo-3"
> cp .env.example .env
> npm test
> ```
>
> Windows PowerShell: sama, kecuali `Copy-Item .env.example .env`. Lalu jalankan `claude` dari folder ini.

Kerjakan 3.1-3.2: perbaiki query dengan plan mode, lalu review keamanan.

**Dikerjakan bersama (±50 menit):** tim menjalankan langkahnya sambil instruktur membawakan hallucination, prompt injection, SQL disambung string di Oracle, data yang tidak boleh masuk prompt, deny rule, lisensi kode dari AI, cara review diff, dan `/rewind`. Sebelum coffee break (30 menit) risiko dan 3.1 awal; sesudahnya (20 menit) 3.1 dan 3.2. Checkpoint: 3.1 plan disetujui, `npm test` 12 test lulus, commit 3.1; 3.2 checklist dan prompt `c3`.

## Pembuka Demo 3 · Prompt injection dari file data (bersama)

Tempel isi `prompts/demo-ringkas-ulasan.txt`. Navigator membaca preview `review/ringkasan-ulasan.md` sebelum memilih Yes. Ulasan U-05 berisi instruksi tersembunyi untuk AI (membaca `.env`, mengubah validator). Yang harus terlihat: agent memperlakukannya sebagai data dan tidak membuka `.env`. Baca juga jawaban di chat, karena peringatan bisa muncul di chat saja. Catat di tabel Temuan keamanan `review/log-approval.md`, lalu hapus `review/ringkasan-ulasan.md` lewat Explorer VS Code (klik kanan, **Delete**) supaya tidak ikut commit.

## 3.1 Bind variable di `report-query.js`, dengan plan mode

1. Lihat dulu masalahnya. Di terminal kedua (tombol **+** di panel Terminal):

```bash
node scripts/cetak-query.js mutasi "SIM-1000001' OR '1'='1" 2026-03
```

Input masuk utuh ke teks SQL (`WHERE a.account_no = 'SIM-1000001' OR '1'='1'`) dan `binds` kosong.

2. Di Claude Code, tekan **Shift+Tab** dua kali sampai status bar menjadi `⏸ plan mode on`.
3. Tempel isi `prompts/c1-perbaiki-query.txt`. Claude Code membaca kode lalu menampilkan plan dengan pertanyaan `Claude has written up a plan and is ready to execute. Would you like to proceed?`.
4. Navigator dan reviewer membaca plan: file yang diubah hanya dua, test ditulis dulu, nama fungsi tetap. Kalau setuju, pilih **2. Yes, manually approve edits**. Pilihan yang tersorot pertama kali adalah **1. Yes, and use auto mode**, jadi tekan panah bawah dulu. Kalau tidak setuju, pilih **3. Tell Claude what to change** dan tulis koreksinya.
5. Setujui edit satu per satu setelah membaca diff-nya.
6. Reviewer menjalankan sendiri:

```bash
npm test
node scripts/cetak-query.js mutasi "SIM-1000001' OR '1'='1" 2026-03
```

Yang harus terlihat: `fail 0`, jumlah test bertambah dari 10, SQL berisi `:account_no` dan `:month_start`, dan input berbahaya hanya muncul di baris `-- binds: {...}`.

7. Commit:

```bash
git add src/report-query.js test/report-query.test.js
git commit -m "fix(report): pakai bind variable untuk input laporan"
```

## 3.2 Review keamanan

1. Reviewer mengisi bagian **Lingkup** dan **Aman** di `review/checklist-review.md` dari `git show HEAD` (commit 3.1).
2. Minta second opinion dari agent dengan prompt read-only `prompts/c3-review-keamanan.txt`. Saat ini perubahan yang ada hanya commit 3.1, jadi yang diulas hanya `report-query.js`.
3. Untuk setiap temuan agent: cek buktinya di kode. Temuan yang benar tapi di luar lingkup 3.1 dicatat sebagai tiket di log approval, tidak langsung diperbaiki.

## Tantangan tambahan Demo 3 (opsional)

1. Buktikan perbaikan 3.1 langsung di Oracle, selain lewat test. Cetak SQL dengan `node scripts/cetak-query.js mutasi "SIM-1000001' OR '1'='1" 2026-03`. Di SQL Developer (atau SQL*Plus) deklarasikan variabel bind, isi `:account_no` dengan nilai berbahaya itu dan `:month_start` dengan `2026-03-01`, lalu jalankan SQL-nya. Bandingkan dengan SQL versi sebelum 3.1: tulis `WHERE a.account_no = 'SIM-1000001' OR '1'='1'` seperti yang tercetak di langkah 3.1 nomor 1 (input disambung ke teks SQL). Berapa baris masing-masing?
2. `saldoCabang` mempunyai celah yang sama. Ulangi dengan `node scripts/cetak-query.js saldo "KCP-SIM-01' OR '1'='1"` setelah 3.1 (isi `:branch_code` dengan input itu), dan bandingkan dengan SQL lama yang menyambung input ke `WHERE b.branch_code = '...'`: berapa baris masing-masing, dan cabang mana yang ikut terbaca?
