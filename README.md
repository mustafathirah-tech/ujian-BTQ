# Ujian BTQ

Kuis daring Ujian Akhir Semester **Baca Tulis Qur'an (BTQ)** SDN 44 Dampang, dibangun dari template [template-kuis](https://github.com/mustafathirah-tech/template-kuis) dengan struktur yang sama seperti [ujian-BTA](https://github.com/mustafathirah-tech/ujian-BTA).

| File | Isi |
|---|---|
| `index.html` | Halaman pilihan kelas |
| `kuis-btq-kelas6.html` | UAS BTQ Kelas VI: 20 soal pilihan ganda, 60 menit, KKTP 75 |
| `config-kuis.js` | URL Google Apps Script (kosong = mode mandiri) |
| `apps-script/` | Script penerima nilai ke Google Sheet dan cara memasangnya |

Soal disimpan di blok `window.KUIS_DATA` di dalam file kuis. Untuk mencoba tanpa mengirim nilai, buka `kuis-btq-kelas6.html?pratinjau`.

## Penskoran
- Semua soal (1–20) pilihan ganda dan dinilai otomatis. Jawaban benar = 1.
- **Nilai** = jumlah benar ÷ 20 × 100. Dibandingkan dengan KKTP 75.

## Kunci jawaban
| No | Kunci | No | Kunci | No | Kunci | No | Kunci |
|---|---|---|---|---|---|---|---|
| 1 | C | 6 | B | 11 | C | 16 | C |
| 2 | C | 7 | C | 12 | B | 17 | B |
| 3 | B | 8 | A | 13 | C | 18 | A |
| 4 | A | 9 | B | 14 | B | 19 | C |
| 5 | C | 10 | B | 15 | A | 20 | C |
