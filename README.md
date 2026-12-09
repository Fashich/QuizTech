# QuizTech

Game kuis berbasis web dengan 450 soal, dibangun dengan HTML dan CSS murni. Tidak ada framework dan tidak ada build step. Satu-satunya JavaScript ada di layar intro, untuk menyamakan bar loading dengan proses muat halaman yang sebenarnya.

Main: https://fashich.github.io/QuizTech/

## Isi game

Ada 3 jenjang dan 3 tingkat kesulitan. Tiap kombinasi punya 50 soal, jadi totalnya 9 x 50 = 450 soal.

| Jenjang | Tingkat | Folder |
| --- | --- | --- |
| Elementary (SD/MI) | Normal, Hard, Insane | `normal`, `hard`, `insane` |
| Intermediate (SMP/MTs) | Normal, Hard, Insane | `intermediate-normal`, `intermediate-hard`, `intermediate-insane` |
| Advanced (SMA/SMK) | Normal, Hard, Insane | `advanced-normal`, `advanced-hard`, `advanced-insane` |

- Normal: fleksibel, tapi tidak asal tebak.
- Hard: setara OSN, turnamen, atau ujian akhir.
- Insane: level final boss, nyaris mustahil.

## Cara kerja

Setiap soal adalah satu file HTML. Tidak ada state di JavaScript, semuanya lewat CSS dan link.

- Jawaban benar: tombol benar mengganti `class` pada `body` menjadi `answered`, lalu CSS menampilkan layar jawaban benar dan tombol lanjut ke soal berikutnya.
- Jawaban salah: tombol salah mengarah ke halaman `=N=false.html` milik soal itu.
- Setelah soal ke-50 ada halaman `=selesai.html` untuk hasil akhir.
- Posisi jawaban benar diacak seperti ujian, dengan batas maksimal 3 soal berturut-turut di posisi yang sama.

## Struktur folder

```
index.html                  halaman awal
<tingkat>/
  <tingkat>-mode.html       halaman pilih mode
  <tingkat>-question/
    =1.html ... =50.html    halaman soal
    =1=false.html ...       halaman jawaban salah
    =selesai.html           halaman selesai
```

File aset (gambar, video, audio) memakai nama hash di root repo, dan semua tautan memakai path relatif karena situs berjalan di subpath `/QuizTech/` pada GitHub Pages.

## Menjalankan lokal

Tidak perlu install apa pun. Buka `index.html` langsung di browser, atau pakai server statis apa saja, misalnya ekstensi Live Server di VS Code atau:

```
python -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Catatan

- Alamat dengan garis miring ganda (misalnya `.../normal-question//=selesai.html`) merusak path relatif, sehingga video latar dan tombol Main Menu gagal dimuat. Pakai tautan dari dalam game.
- Tampilan sudah responsif untuk layar penuh dan mobile.

## Pembuat

Dibuat oleh [Fashich](https://github.com/Fashich).
