# Notebook Euler Math Toolbox (EMT) - Aplikasi Komputer

Nama: Syaluna Alga Saputri  
NIM: 25030630012  
Program Studi: Matematika  
Kelas: E  
Mata Kuliah: Aplikasi Komputer

Repositori ini berisi hasil pekerjaan notebook Euler Math Toolbox (EMT) beserta versi LaTeX, Markdown, dan PDF-nya.

## Daftar Hasil Pekerjaan

**Berkas gabungan seluruh tugas:** [pdf/Tugas_Akhir_Aplikom.pdf](pdf/Tugas_Akhir_Aplikom.pdf) (sampul, daftar isi, dan semua tugas dalam satu PDF)

| Pekan | Judul | Notebook EMT (.en) | LaTeX (.tex) | Markdown (.md) | PDF |
|-------|-------|--------------------|--------------|----------------|-----|
| 1-2 | Pendahuluan dan Pengenalan Cara Kerja EMT | [.en](notebook/TugasAplikom1Syaluna25030630012.en) | [.tex](tex/TugasAplikom1Syaluna25030630012.tex) | [.md](markdown/TugasAplikom1Syaluna25030630012.md) | [PDF](pdf/TugasAplikom1Syaluna25030630012.pdf) |
| 3-4 | Menyelesaikan Masalah-Masalah Aljabar dengan EMT | [.en](notebook/TugasAplikom2Syaluna25030630012.en) | [.tex](tex/TugasAplikom2Syaluna25030630012.tex) | [.md](markdown/TugasAplikom2Syaluna25030630012.md) | [PDF](pdf/TugasAplikom2Syaluna25030630012.pdf) |
| 5-6 | Menggambar Kurva dan Grafik Dua Dimensi (2D) dengan EMT | [.en](notebook/TugasAplikom3Syaluna25030630012.en) | [.tex](tex/TugasAplikom3Syaluna25030630012.tex) | [.md](markdown/TugasAplikom3Syaluna25030630012.md) | [PDF](pdf/TugasAplikom3Syaluna25030630012.pdf) |
| 7-8 | Menggambar Plot 3D dengan EMT | [.en](notebook/TugasAplikom4Syaluna25030630012.en) | [.tex](tex/TugasAplikom4Syaluna25030630012.tex) | [.md](markdown/TugasAplikom4Syaluna25030630012.md) | [PDF](pdf/TugasAplikom4Syaluna25030630012.pdf) |
| 9-10 | Penerapan EMT dalam Perhitungan Kalkulus | [.en](notebook/TugasAplikom5Syaluna25030630012.en) | [.tex](tex/TugasAplikom5Syaluna25030630012.tex) | [.md](markdown/TugasAplikom5Syaluna25030630012.md) | [PDF](pdf/TugasAplikom5Syaluna25030630012.pdf) |
| 11-12 | Visualisasi dan Perhitungan Geometri dengan EMT | [.en](notebook/TugasAplikom6Syaluna25030630012.en) | [.tex](tex/TugasAplikom6Syaluna25030630012.tex) | [.md](markdown/TugasAplikom6Syaluna25030630012.md) | [PDF](pdf/TugasAplikom6Syaluna25030630012.pdf) |
| 13-14 | Analisis dan Visualisasi Data Statistika dengan EMT | [.en](notebook/TugasAplikom7Syaluna25030630012.en) | [.tex](tex/TugasAplikom7Syaluna25030630012.tex) | [.md](markdown/TugasAplikom7Syaluna25030630012.md) | [PDF](pdf/TugasAplikom7Syaluna25030630012.pdf) |

Catatan:
- File `.en` adalah notebook EMT asli, file `.tex` adalah hasil ekspor EMT (memakai `eumat.sty`), dan PDF adalah hasil kompilasinya. File `.md` disusun dari file `.en` dan memuat teks, rumus, perintah, hasil perhitungan, dan gambar.
- Folder `images/` memuat gambar hasil grafik yang dipanggil oleh `.tex` dan `.md`. Gambar diambil dari PDF hasil ekspor (resolusi 448 px). Jika file asli folder `images` tersedia, gantikan isi folder ini dengan file aslinya.
- Pekan 1-2 dan 3-4 tidak memuat gambar grafik.
- `eumat.sty` pada folder `tex/` sudah diperbaiki: kesalahan ketik `\ttfamiliy` diganti `\ttfamily` pada lingkungan `euleroutput`.

## Struktur Folder

```
notebook/   file notebook EMT (.en)
images/     file gambar pendukung notebook
tex/        file LaTeX (.tex) dan eumat.sty
markdown/   file Markdown (.md)
pdf/        file PDF hasil akhir
README.md   penjelasan repositori
```

## Cara Menggunakan

1. **Notebook EMT.** Buka file `.en` di Euler Math Toolbox melalui menu File, lalu jalankan command dari atas ke bawah. File data (`table.dat`, `table1.dat`, `excel-data.csv`, `sample.csv`) harus berada satu folder dengan notebook statistika.
2. **LaTeX.** Folder `tex/` memuat `eumat.sty`. Jalankan `pdflatex nama_file.tex` dari dalam folder `tex/` (gambar dicari di `../images/`). Untuk Overleaf, unggah folder `tex/` dan `images/` bersama-sama. File `Tugas_Akhir_Aplikom.tex` menyusun PDF gabungan dan memerlukan folder `pdf/` di sebelahnya.
3. **Markdown.** File `.md` dapat dibaca langsung di GitHub. Rumus ditulis dengan `$$ ... $$`.

## Alamat

- Repositori GitHub: https://github.com/syalunaalga2025-sys/Proyek-Akhir-EMT
- Halaman Web (GitHub Pages): https://syalunaalga2025-sys.github.io/Proyek-Akhir-EMT/
