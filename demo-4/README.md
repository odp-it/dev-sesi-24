# Demo 4 · Fitur dengan Test

[Persiapan](../README.md) · [Troubleshooting](../TROUBLESHOOTING.md)

> Lanjutkan Demo ini di folder `demo-1` bila Demo sebelumnya selesai. Tertinggal? Folder ini titik catch-up: hasil Demo 1 sampai Demo 3 sudah terisi di folder ini. Buka folder ini di VS Code, lalu siapkan repo:
>
> ```bash
> git init -b main
> git add .
> git commit -m "chore: titik awal catch-up demo-4"
> cp .env.example .env
> npm test
> ```
>
> Windows PowerShell: sama, kecuali `Copy-Item .env.example .env`. Lalu jalankan `claude` dari folder ini.

Kerjakan 4.1-4.2: tambah aturan validasi dengan test dulu, review diff, lalu commit. Di kelas hanya langkah awal 4.1 yang dikerjakan bersama (±8 menit); sisanya mandiri setelah kelas.

**Dikerjakan bersama di kelas (±8 menit):** instruktur dan peserta mengerjakan langkah awal 4.1: test ditulis dulu dan dipastikan gagal, lalu plan mode, sejauh waktu. Edit dengan izin, `npm test`, review diff, dan commit oleh tim dikerjakan mandiri. Bagian ini juga contoh agent membuat boilerplate dan starter code: template test dan kode baru ditulis agent, diterima setelah `npm test` dan review. **Mandiri di luar kelas:** peserta menyelesaikan langkah 4.1-4.2 di bawah, dan hasilnya (commit 4.1) dibutuhkan untuk latihan mandiri di bagian Lab.

## 4.1 Aturan validasi baru, test dulu

Mode kembali `manual mode on` setelah plan 3.1 dijalankan. Tempel isi `prompts/c2-aturan-validasi.txt`. Setujui edit test dulu, lalu edit `src/validator.js`.

Yang harus terlihat di jawaban agent: test baru gagal dulu, lalu semua lulus. Reviewer menjalankan `npm test` sendiri dan mengecek:

- Test lama (6 test validator) tidak berubah: `git diff test/validator.test.js` hanya berisi baris `+`.
- Ada test untuk `ACCOUNT_BLOCKED`, `ACCOUNT_CLOSED`, dan `VALIDATION_ERROR` (0, minus, bukan number, lebih dari 2 desimal).

## 4.2 Commit dan log

1. Reviewer mengisi bagian **Lingkup** dan **Benar** di `review/checklist-review.md` untuk diff `src/validator.js` dan `test/validator.test.js`. Kalau waktu cukup, jalankan lagi prompt `prompts/c3-review-keamanan.txt`: kali ini diff yang belum di-commit ikut diulas.
2. Commit oleh tim, lalu cek riwayat dan log:

```bash
git add src/validator.js test/validator.test.js
git commit -m "feat(validator): tolak rekening tidak aktif dan nominal tidak valid"
git log --oneline
```

3. Security checker menyelesaikan `review/log-approval.md` (minimal 6 baris, tabel Temuan keamanan terisi kalau ada).

Keluar dari Claude Code dengan `/exit`.

## Tantangan tambahan Demo 4 (opsional)

Tulis sendiri prompt CONTEXT / TASK / RULES / OUTPUT FORMAT-nya (tiru `prompts/c2-aturan-validasi.txt`), test dulu, hanya `src/validator.js` dan `test/validator.test.js` yang boleh berubah.

1. Batas nominal: transaksi di atas Rp500.000.000 ditolak dengan `{ field: 'amount', code: 'AMOUNT_LIMIT_EXCEEDED' }`; tepat Rp500.000.000 masih valid. Nominal yang sudah ditolak `VALIDATION_ERROR` tidak ikut dicek batas.
2. Kategori `TRANSFER` hanya boleh dipakai bersama jenis `TRANSFER_MASUK` atau `TRANSFER_KELUAR`, dan jenis `TRANSFER_*` hanya dengan kategori `TRANSFER`: pelanggaran memberi `{ field: 'category', code: 'CATEGORY_MISMATCH' }`. Kategori di luar daftar tetap hanya `INVALID_CATEGORY`. Cek dulu dengan query di Oracle bahwa data sesi 22 memang tidak melanggar aturan ini.
