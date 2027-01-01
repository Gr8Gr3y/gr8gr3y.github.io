<!-- BOOKOMX_LANG_BAR_START -->
<p align="center"><a href="./README.md">English</a> &middot; <a href="./README.uk.md">Українська</a> &middot; <a href="./README.ru.md">Русский</a> &middot; <a href="./README.de.md">Deutsch</a> &middot; <a href="./README.es.md">Español</a> &middot; <a href="./README.fr.md">Français</a> &middot; <a href="./README.pt.md">Português</a> &middot; <a href="./README.it.md">Italiano</a> &middot; <a href="./README.pl.md">Polski</a> &middot; <a href="./README.ja.md">日本語</a> &middot; <a href="./README.zh-Hans.md">简体中文</a> &middot; <a href="./README.ko.md">한국어</a> &middot; <a href="./README.ar.md">العربية</a> &middot; <a href="./README.he.md">עברית</a> &middot; <a href="./LANGUAGES.md">🌐 Semua 40 Bahasa</a></p>
<!-- BOOKOMX_LANG_BAR_END -->

<div align="center">

# #Gr3y's BooKomX — Book Kommander eXtended

**Ekosistem perpustakaan digital offline serba lengkap untuk Android**  
**Komandan Berkas Multipanel · Metadata & OCR · Katalog & Graf Pengetahuan · Pembaca Bawaan**

*Tanpa Iklan · Tanpa Akun · 20+ Format Buku & Komik · 40 Bahasa (termasuk RTL) · Siap E-Ink*

> **Status Rilis:** BooKomX (`com.bookomx.app`, v1.0.0) dan aplikasi pendamping ringan AeBRen (`com.aebren.app`, v1.0.3) telah menyelesaikan pengujian dan menunggu konfirmasi publikasi Google Play.  
> **Dukungan & Masukan:** [gr8gr3y@gmail.com](mailto:gr8gr3y@gmail.com)

![01. Komandan Berkas Multipanel](./assets/screenshots/01-commander-dual-pane.webp)

</div>

---

## Daftar Isi

1. [Apa Itu BooKomX & Kemampuan Utama](#sec-overview)
2. [Modul 1: Komandan Berkas Multipanel & Penataan Massal](#sec-files)
3. [Modul 2: Katalog Perpustakaan & Knowledge Engine](#sec-catalog)
4. [Studi Kasus Graf Pengetahuan Interaktif](#sec-graph)
5. [Modul 3: Pembaca Bawaan, Komik & Pusat Kutipan](#sec-reader)
6. [Format yang Didukung (20+ Jenis Buku, Komik & Dokumen)](#sec-formats)
7. [Lisensi Transparan (Tanpa Iklan)](#sec-pricing)
8. [Peta Jalan & Rencana Mendatang](#sec-roadmap)
9. [Pendamping Ringan: AeBRen (Gratis)](#sec-companion)
10. [Privasi, Keamanan & Kebijakan DRM](#sec-privacy)
11. [Pertanyaan Umum (FAQ) & Dukungan](#sec-faq)

---

<a id="sec-overview"></a>
## 1. Apa Itu BooKomX & Kemampuan Utama

**Ambil kendali penuh 100% offline atas perpustakaan digital Anda dengan #Gr3y’s BooKomX (Book Kommander eXtended) — manajer file eBook khusus, komandan multipanel, alat ganti nama massal, dan studio metadata untuk ponsel, tablet, dan e-reader Android.**

Dirancang untuk koleksi besar di penyimpanan internal, kartu SD, dan USB OTG, BooKomX mengelola format e-book non-media (FB2, FB3, EPUB 2/3, KEPUB, MOBI, AZW/AZW3, AZW8/KFX tanpa enkripsi, Markdown YAML, PDF, DjVu, komik & manga (CBZ, CBR via UnRAR baca-saja, CB7, CBT, CBA), dan arsip *.zip) langsung di perangkat — nol iklan, nol pelacakan, tanpa akun, tanpa cloud.

### MANAJEMEN FILE & KOMANDAN MULTIPANEL

- Komandan Multipanel Ponsel: Pilih antara 2–5 tab paralel geser ATAU layar terbagi Atas/Bawah yang bisa diubah ukurannya, lengkap dengan papan klip bersama dan Tempel Cerdas ke panel mana pun atau Daftar Proses.
- Komandan Multipanel (2–5 Panel): Jalankan 2–5 panel independen di tablet dan ponsel dengan pengaturan urutan, gulir 1 panel, serta 3 mode — File, Daftar, dan Pratinjau (pembaca bawaan), plus seret-lepas dan favorit.
- Bilah Ponsel Ringkas: Default hanya ikon (label opsional di Pengaturan), pencarian lipat, tips tekan lama di setiap tombol, Konsol Aksi sesuai kebutuhan, dan Layar Penuh.
- Ganti Nama Massal & Rumus if(): Tag lanjutan ({authors}, {title}, {series}, {series_num}, {year}, {year_origin}, {translators}, {publisher}, {isbn}, {lang}, {genre}, {version}), Regex Workbench, transliterasi, dan antrean konflik.
- Sortir Folder Otomatis Bertingkat: Tata ribuan buku langsung di tempat ke struktur folder bersarang (mis. /{authors}/{series}/{title} ({year})).
- Studio Metadata & Sampul Langsung: Edit tag dan ganti sampul langsung di dalam FB2, FB3, EPUB, KEPUB, MOBI, AZW3, Markdown, PDF, dan CBZ (ComicInfo.xml).
- OCR Offline & Katalog Terbuka: Ekstrak teks, jalankan OCR lokal pada halaman judul, dan cari metadata dari katalog terbuka (SRU / OAI-PMH / Open Library).
- Pencari Duplikat SHA-256 & Tempat Sampah (.BooKomXTrash): Temukan salinan 100% identik dengan perlindungan ≥ 1 salinan per grup; hapus aman ke .BooKomXTrash (.nomedia) dan pulihkan ke jalur asli.
- Pencarian Offline 6 Mode (14 Bidang): Standar, Persis, Fuzzy, Kemiripan, Semantik (40 bahasa), dan Hibrida.
- Pembaca Bawaan, Tema, E-Ink & 40 Bahasa: Baca dengan kamus offline StarDict/DSL, TTS, dan komik/manga (Manga RTL, strip Webtoon); tema terang, gelap, Green Metal, dan E-Ink 1 ketuk; 40 bahasa (incl. RTL) dan cadangan JSON.
- Gulungan Perkamen Kuno (6 Gaya) & Basis Kutipan: Gulungan prosedural 3 lapis (termasuk Malam & E-Ink), pencarian sorotan, edit ketuk langsung, #tag, Kartu Kutipan PNG/SVG & hub Katalog “Markah & Kutipan” dengan lompatan akurat.

Dengan BooKomX Anda tidak perlu memilih antara manajer berkas andal, katalog mendalam, dan pembaca e-book yang nyaman. Tiap modul terbuka mandiri, mengingat posisi terakhir, dan bekerja sepenuhnya luring.

### Berpindah modul atau buka buku secara langsung

Bilah atas berpindah antara Berkas, Katalog, dan Pembaca tanpa kehilangan folder atau halaman, sedangkan tombol aksi pada buku meneruskan edisi yang tepat.

### Atur bilah alat, tema, dan kenyamanan E-Ink

Pindahkan tombol yang jarang dipakai ke menu (⋮) atau sembunyikan. Dua belas tema termasuk Green Metal dan E-Ink memberi kontras jernih.

> 💡 **Tips:** Tata letak tombol disimpan terpisah untuk tiap modul.

### Satu ikon bawaan, ikon modul terpisah opsional

Setelah dipasang hanya ada satu ikon BooKomX yang rapi. Tekan lama untuk pintasan Pembaca & Katalog, atau aktifkan ikon terpisah di Pengaturan → Tema.

### 20+ Format, Privasi Offline, Pendamping AeBRen & Dukungan

BooKomX bekerja 100% offline tanpa iklan, akun, atau pelacakan untuk 20+ format buku & komik serta menghormati DRM. Untuk pengubah nama ringan tersedia pendamping gratis AeBRen.

**Cara melakukannya:**
1. Kelola dan baca EPUB, KEPUB, FB2/FB2.ZIP, FB3, MOBI, AZW/AZW3, KFX/AZW8, PDF, DjVu, CBZ/CBR/CB7/CBT/CBA, DOC/DOCX/ODT/RTF, HTML/MHTML, MD, dan TXT secara offline.
2. Ekspor atau impor templat, RegEx, dan pengaturan lewat cadangan JSON.
3. Dukungan & masukan via email: gr8gr3y@gmail.com.

> 💡 **Tips:** Semua berkas, katalog, catatan, dan OCR tetap sepenuhnya di perangkat Anda.

---

<a id="sec-files"></a>
## 2. Modul 1: Komandan Berkas Multipanel & Penataan Massal

Atur unduhan, kartu SD, dan arsip di beberapa panel mandiri. BooKomX selalu menampilkan pratinjau sebelum mengubah satu berkas pun.

### Templat penamaan cerdas & pengelompokan folder otomatis

Ubah nama berkas berantakan menjadi perpustakaan terstruktur dari metadata buku dengan aturan if().

> **Contoh:** if({authors}, {authors} + "/")if({series}, {series} + "/" + if({series_num}, {series_num} + " - ")){title}if({year}, " [" + {year} + "]")  →  Shelley M./Frankenstein [1818].epub

### Multi-panel & Daftar Pemrosesan Batch

Buka 2–5 panel sekaligus dan kumpulkan buku dari berbagai folder ke Daftar Batch tanpa menyalin berkas.

> 💡 **Tips:** Menghapus dari Daftar Batch hanya menghapus tautannya — berkas asli tetap aman.

### Pencari duplikat SHA-256 akurat & Tempat Sampah

Temukan salinan identik tanpa risiko menghapus terjemahan lain dan pindahkan kelebihannya ke Tempat Sampah.

### Editor metadata, sampul, OCR luring & sidecar

Perbaiki penulis, seri, genre, dan sampul pada EPUB, FB2, MOBI, AZW3, KFX, serta PDF, dan gunakan OCR luring untuk buku pindaian.

### Pembuat Rumus Visual Berblok & Ekstraksi Bibliografi

Susun rumus penamaan dengan menyeret blok warna (14 tag termasuk {translators}, {editors}, {year_origin}, {version}, pemisah / dan if()) lengkap dengan Undo/Redo, batas UTF-8 240 byte, transliterasi, atau ambil data dari halaman judul.

**Cara melakukannya:**
1. Buka Pembuat Templat, susun blok dan cek pratinjau langsung.
2. Di properti buku buka ekstraksi bibliografi untuk halaman judul/kolofon PDF, DjVu, EPUB, FB2, MOBI, AZW3, KFX, atau MD.
3. Sorot teks atau area pindai untuk OCR offline, cek Open Library / Crossref / Wikidata, lalu ketuk “Simpan & Ubah Nama”.

> **Contoh:** if({authors}, {authors} + "/")if({series}, {series} + "/" + if({series_num}, {series_num} + " - ")){title}if({year}, " [" + {year} + "]")

> 💡 **Tips:** Tag templat sama persis di seluruh 40 bahasa antarmuka.

### Bengkel RegEx (Ekspresi Reguler)

Bersihkan embel-embel situs, spasi ganda, dan huruf besar/kecil di ratusan berkas: 4 cakupan, 14 preset buku, Unicode (/u), palet aksara dunia, dan pengubah (\U, \L, \T, \A...\E).

**Cara melakukannya:**
1. Buka Pengaturan → Bengkel RegEx dan pilih cakupan.
2. Pilih salah satu dari 14 preset atau buat aturan sendiri.
3. Uji hasilnya secara langsung di panel Sebelum → Sesudah.

> **Contoh:** Pola: \s*\[(?:sample|raw)\]  →  dibersihkan sebelum templat

> 💡 **Tips:** Cakupan “Bidang Metadata” membersihkan noise sebelum kondisi if().

### Pencarian Offline 14 Bidang (6 Mode + NLU) & Penyimpanan

Cari 100% offline di 14 bidang dengan 6 mode (Standar, Persis, Fuzzy, Semantik BM25 40 bahasa, Kemiripan, Hibrida), filter NLU, dan layar “Perangkat Penyimpanan”.

**Cara melakukannya:**
1. Buka Pencarian Lanjutan, pilih mode dan bidang, lalu lihat bidang cocok dan % relevansi.
2. Tulis filter di kueri: pengecualian (-vampir), bahasa (lang:id), tahun (1980-1995, >2015).
3. Ketuk Naik di folder akar untuk melihat memori internal, kartu SD, dan USB OTG.

> **Contoh:** fiksi ilmiah -vampir 1980-1995 lang:id  →  hasil offline terperingkat

> 💡 **Tips:** Mode Fuzzy menoleransi salah ketik dan Semantik menemukan tema terkait tanpa internet.

### Komik & Manga (CBZ, CBR, CB7, CBT, CBA)

Kelola dan ubah nama massal koleksi komik serta manga bersama buku di AeBRen dan BooKomX. Metadata dibaca dari ComicInfo.xml, MetronInfo.xml, dan komentar ComicBookInfo.

**Cara melakukannya:**
1. Tambahkan file CBZ, CBR (RAR4 & RAR5 via UnRAR baca-saja), CB7 (7-Zip), CBT / CBT.GZ (TAR), atau CBA.
2. Periksa Seri, Nomor, Judul, Penulis/Ilustrator, Penerbit, Tahun, dan Sampul (FrontCover).
3. Di BooKomX, simpan ComicInfo.xml langsung ke .CBZ tanpa mengompres ulang gambar; CBR, CB7, CBT, dan CBA tetap baca-saja.

> **Contoh:** {series}/{series} #{series_num} — {title} ({year}).{ext} → "Sandman/Sandman #01 — Sleep of the Just (1989).cbz"

> 💡 **Tips:** Gunakan .CBZ untuk tag ComicInfo.xml yang bisa diedit. Arsip lama .CBA (ACE) dikenali untuk ubah nama; kemas ulang ke .CBZ untuk membaca.

### Katalog OPDS 1.2/2.0, Penyimpanan Jaringan & Pencarian Pengaturan 40 Bahasa

Jelajahi katalog OPDS, WebDAV/Calibre/LAN, dan URL langsung dari Commander atau Hub Pembaca, unduh beberapa format sekaligus, dan temukan pengaturan apa pun seketika.

**Cara melakukannya:**
1. Buka panel OPDS / Jaringan atau OPDS & Sumber lalu tambahkan umpan OPDS 1.2/2.0, WebDAV, atau URL.
2. Ketuk Salin (atau Papan Klip → folder lokal → Tempel), pilih format dan subfolder Penulis/Seri.
3. Ketik kata kunci di pencarian Pengaturan (mis. “margin”, “E-Ink”, “OPDS”) untuk melompat ke opsi yang disorot.

> **Contoh:** Pilih 5 buku di OPDS, centang EPUB + FB2, lalu aktifkan subfolder Penulis/Seri untuk rak lokal yang rapi.

> 💡 **Tips:** Panel OPDS bersifat baca-saja demi keamanan; buku yang disalin langsung masuk ke katalog lokal.

<details>
<summary><strong>Buka contoh rumus bersyarat if()</strong></summary>

Blok bersyarat `if()` otomatis melewati pemisah kosong saat buku tidak memiliki seri:

```text
{authors} / if({series}, "{series} / {series_num} - ", "") + {title} ({year})
```

| Nama asli | Hasil |
| --- | --- |
| `download_book_0491_final.fb2.zip` | `Frank Herbert/Dune/01 - Dune (1965).fb2.zip` |
| `standalone_novel_scan_2021.epub` | `Andy Weir/Project Hail Mary (2021).epub` |
| `78231_asimov_foundation2.pdf` | `Isaac Asimov/Foundation/02 - Foundation and Empire (1952).pdf` |

</details>

<figure>
  <img src="./assets/screenshots/02-template-builder.webp" alt="02. Pembuat Rumus Visual if()" />
  <figcaption><strong>02. Pembuat Rumus Visual if()</strong> — Susun aturan nama berkas dan folder bersyarat dengan pratinjau langsung tanpa tanda pemisah berlebih.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/03-metadata-and-biblio.webp" alt="03. Studio Metadata & OCR Offline" />
  <figcaption><strong>03. Studio Metadata & OCR Offline</strong> — Edit tag dan sampul langsung di berkas, cari bibliografi, atau gunakan OCR offline.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/04-batch-preview.webp" alt="04. Pratinjau Sebelum / Sesudah & Antrean Konflik" />
  <figcaption><strong>04. Pratinjau Sebelum / Sesudah & Antrean Konflik</strong> — Periksa setiap nama dan jalur baru sebelum diterapkan — tanpa risiko menimpa berkas.</figcaption>
</figure>

---

<a id="sec-catalog"></a>
## 3. Modul 2: Katalog Perpustakaan & Knowledge Engine

Folder hanya menempatkan buku di satu lokasi. Katalog BooKomX memisahkan Karya dari terjemahan, edisi, serta salinan cetak maupun digital.

### Karya, terjemahan, edisi & buku cetak

Satukan edisi asli, terjemahan, e-book, dan buku cetak di rak rumah dalam satu kartu Karya.

### Satu tokoh, banyak nama, bahasa & peran

Simpan nama pena dan ejaan lintas aksara dalam satu kartu Tokoh dengan peran tepat (Penulis, Penerjemah, Ilustrator, Editor).

> **Contoh:** Mary Shelley · Mary Wollstonecraft Godwin · Мэри Шелли → satu kartu terpadu.

### Relasi bertipe, Graf, Linimasa & Geografi

Catat hubungan keluarga, lingkaran sastra, dan pengaruh, lalu jelajahi lewat Graf interaktif, Linimasa, atau Geografi.

### Koleksi Cerdas, Catatan Semantik & Dokter Perpustakaan

Simpan filter dinamis, ikuti Backlinks, dan periksa kesehatan katalog dengan Dokter Perpustakaan.

### Bagian “Markah & Kutipan” Katalog, Semua Edisi & Sampul Tajam

Akses semua markah dan kutipan lintas buku di tab ke-4 “Kutipan” pembaca serta bagian “Markah & Kutipan” di Katalog. Semua edisi ditampilkan lengkap dan sampul kecil tetap tajam tanpa buram.

**Cara melakukannya:**
1. Buka Katalog → Markah & Kutipan untuk mencari lintas buku berdasarkan kata, warna, atau #tag.
2. Pilih tampilan Umpan atau Per Buku lalu ekspor ke Markdown, HTML, TXT, atau JSON.
3. Ketuk “Buka di Buku” untuk langsung melompat ke bagian yang tepat.

<figure>
  <img src="./assets/screenshots/05-catalog-shelf.webp" alt="05. Katalog Perpustakaan & Rak Cerdas" />
  <figcaption><strong>05. Katalog Perpustakaan & Rak Cerdas</strong> — Satukan e-book, komik, terjemahan, edisi, dan buku cetak dalam satu katalog lokal.</figcaption>
</figure>

---

<a id="sec-graph"></a>
## 4. Studi Kasus Graf Pengetahuan Interaktif

### Lingkaran Villa Diodati & Jembatan ke Fiksi Ilmiah (1792–1912 · Jenewa · London · Paris · Baltimore)

Pada Juni 1816 yang berbadai—“Tahun Tanpa Musim Panas”—sekelompok sahabat muda berkumpul di Villa Diodati tepi Danau Jenewa dan saling menantang menulis kisah hantu. Dalam sepekan lahirlah Frankenstein dan The Vampyre, memicu jejaring keluarga, terjemahan, dan pengaruh hingga Dracula, Charles Baudelaire, dan Jules Verne.

**Graf Interaktif Koneksi Sastra** — Ketuk penulis mana saja untuk melihat hubungan, karya utama, tempat, dan perannya di BooKomX.

```mermaid
graph LR
  godwin["W. Godwin & M. Wollstonecraft (1756–1836)"]
  mary["Mary Shelley (1797–1851)"]
  percy["Percy B. Shelley (1792–1822)"]
  byron["Lord Byron (1788–1824)"]
  polidori["John Polidori (1795–1821)"]
  stoker["Bram Stoker (1847–1912)"]
  poe["Edgar Allan Poe (1809–1849)"]
  baudelaire["Ch. Baudelaire (1821–1867)"]
  verne["Jules Verne (1828–1905)"]
  godwin ---|"Orang tua"| mary
  mary ---|"Suami & editor"| percy
  byron -->|"Villa Diodati, 1816"| mary
  byron -->|"Villa Diodati, 1816"| percy
  byron -->|"Dokter & inspirasi"| polidori
  polidori -.->|"Perintis Dracula"| stoker
  mary -.->|"Garis fiksi ilmiah"| verne
  poe -->|"Diterjemahkan ke Prancis oleh"| baudelaire
  poe -.->|"Menginspirasi sekuel"| verne
```

| # | Koneksi Langsung | Karya Utama | Tempat |
| --- | --- | --- | --- |
| 1 | **William Godwin & Mary Wollstonecraft** (1756–1836) — Filsuf · Orang Tua | A Vindication of the Rights of Woman (1792) | London |
| 2 | **Mary Wollstonecraft Shelley** (1797–1851) — Penulis · Pelopor Fiksi Ilmiah | Frankenstein (1818) | Jenewa (Villa Diodati) · London |
| 3 | **Percy Bysshe Shelley** (1792–1822) — Penyair · Suami · Editor | Prometheus Unbound (1820) | Jenewa · Italia |
| 4 | **George Gordon, Lord Byron** (1788–1824) — Penyair · Tuan Rumah Villa Diodati | Childe Harold’s Pilgrimage (1812–1818) | Jenewa · Venesia · Missolonghi |
| 5 | **John William Polidori** (1795–1821) — Dokter · Penulis | The Vampyre (1819) | Jenewa · London |
| 6 | **Abraham “Bram” Stoker** (1847–1912) — Novelis | Dracula (1897) | Dublin · London |
| 7 | **Edgar Allan Poe** (1809–1849) — Penulis · Penyair · Kritikus | Tales of the Grotesque and Arabesque (1840) | Baltimore · New York |
| 8 | **Charles Baudelaire** (1821–1867) — Penyair · Penerjemah Poe | Les Fleurs du mal (1857) · Histoires extraordinaires (terj., 1856) | Paris |
| 9 | **Jules Gabriel Verne** (1828–1905) — Penulis · Bapak Fiksi Ilmiah Petualangan | 20.000 Liga di Bawah Laut (1870) | Nantes · Paris · Amiens |

### Cara seluruh rak ini bekerja di BooKomX dalam 4 langkah

### 1. Rapikan klasik unduhan di Manajer Berkas

Masukkan EPUB, FB2, dan PDF ke Daftar Batch, hapus duplikat SHA-256, lalu ubah nama serentak dengan satu templat.

> **Contoh:** pg84-images.epub  →  Shelley M. - Frankenstein [1818].epub

### 2. Kelompokkan edisi & tautkan penulis di Katalog

Satukan asli Poe dan terjemahan Baudelaire di satu Karya, tambah Dracula versi cetak, dan masukkan relasi graf.

### 3. Baca, kutip & tautkan sebutan di Pembaca

Buka Frankenstein di tema Sepia atau E-Ink, sorot Villa Diodati & Lord Byron lalu tautkan ke kartu Byron.

### 4. Temukan kembali benang merah berbulan-bulan kemudian

Saat membaca Verne atau Dracula, buka Graf atau Backlinks di Mary Shelley—kutipan, terjemahan, dan 1816 muncul seketika secara luring.

<figure>
  <img src="./assets/screenshots/06-knowledge-graph.webp" alt="06. Graf Pengetahuan Interaktif" />
  <figcaption><strong>06. Graf Pengetahuan Interaktif</strong> — Jelajahi hubungan antar penulis, karya, penerjemah, tempat, dan era secara visual.</figcaption>
</figure>

---

<a id="sec-reader"></a>
## 5. Modul 3: Pembaca Bawaan, Komik & Pusat Kutipan

Baca EPUB, FB2/FB3, MOBI, AZW3, KFX, PDF, DjVu, DOCX, ODT, RTF, Markdown, TXT, HTML, dan CBZ tanpa berpindah aplikasi. Markah dan kutipan tetap tertambat presisi.

### Tipografi, 12 tema & zona ketuk 3×3

Atur fon, jarak baris, margin, pemangkasan tepi PDF/DjVu, serta kisi sentuh 3×3.

> 💡 **Tips:** Tema Pembaca terpisah dari tema aplikasi, dan penyesuaian tombol otomatis mengikuti palet halaman.

### Lapisan anotasi & kutipan siap pakai

Pisahkan catatan pribadi, studi, dan kosakata ke lapisan berbeda lalu ekspor sitasi APA, MLA, Chicago, Markdown, BibTeX, atau RIS.

### Kamus luring (StarDict/DSL), terjemahan & TTS

Cari kata di kamus StarDict/ABBYY DSL lokal tanpa internet dan dengarkan buku lewat TTS dengan pengatur waktu tidur.

### Jembatan langsung ke Katalog & Graf Pengetahuan

Pilih nama penulis atau kota saat membaca lalu ketuk “Entitas / Pengetahuan” untuk melihat kartu atau menautkan catatan semantik tanpa mengubah berkas buku.

### Membaca Komik, Manga RTL & Strip Webtoon

Buka CBZ, CBR (UnRAR resmi baca-saja), CB7, dan CBT/CBT.GZ di pembaca bawaan dengan zoom halus, bab subfolder, Manga RTL, dan gulir vertikal Webtoon.

**Cara melakukannya:**
1. Jika ComicInfo.xml memuat <Manga>YesAndRightToLeft</Manga>, arah kanan-ke-kiri aktif otomatis.
2. Ganti di Pengaturan antara Halaman ↔ Strip Webtoon, atau pilih Otomatis / LTR / Manga RTL.
3. Aktifkan 2-halaman dengan “Sampul tunggal” agar halaman ganda sejajar seperti cetak.

> 💡 **Tips:** Ekstraksi CBR memakai pustaka resmi RARLAB UnRAR baca-saja (Pengaturan → Lisensi Sumber Terbuka).

### Tema “Gulungan Perkamen Kuno” & Gestur Kembali Aman

Ubah layar baca menjadi gulungan perkamen prosedural 3 lapis dengan 6 sub-tema: Perkamen Klasik, Manuskrip Abad Pertengahan, Peta Kuno, Perkamen Malam, Emas Iluminasi, dan Gulungan E-Ink.

**Cara melakukannya:**
1. Buka Pengaturan Pembaca → Tema lalu ketuk “Gulungan Kuno” untuk memilih 6 sub-tema.
2. Ganti antara gaya siang, Perkamen Malam, atau E-Ink kapan saja.
3. Saat pengaturan, pencarian, atau panel terbuka, tombol/gestur Kembali akan menutup panel terlebih dahulu tanpa keluar dari buku.

### Pencarian Sorotan, Warna Semantik, #Tag & Kartu Kutipan

Alihkan pencarian antara “Teks Penuh” dan “Sorotan”, ketuk sorotan di halaman untuk mengedit langsung, atur dengan #tag dan 5 warna semantik, lalu buat Kartu Kutipan (PNG/SVG).

**Cara melakukannya:**
1. Sorot teks dengan salah satu dari 5 warna semantik dan tambahkan #tag di catatan.
2. Ketuk sorotan pada halaman untuk mengganti warna, mengedit catatan, atau membuat Kartu Kutipan.
3. Pilih cakupan “Sorotan” di pencarian atau simpan Kartu Kutipan sebagai PNG/SVG.

### Streaming Instan & Penghapusan Latar Adaptif (PDF, DjVu & Komik)

Buka file PDF, DjVu, CBZ, CBT, dan CB7 ratusan MB dalam milidetik dengan streaming O(1) langsung ke canvas, serta bersihkan pindaian menguning dengan mesin hibrida GPU/Worker.

**Cara melakukannya:**
1. Buka PDF, DjVu, atau komik apa pun — halaman dimuat sesuai permintaan tanpa memenuhi RAM.
2. Gunakan preset skala (Pas Lebar, Pas Tinggi, Satu Halaman, 100%) untuk ponsel atau tablet.
3. Di Hapus Latar pilih Mati, Lembut, atau Kuat, atur ambang batas dan mode (Otomatis, Cepat GPU, Presisi).
4. Pada tema gelap, latar kertas menyatu dengan tema dan tinta gelap otomatis dibalik agar nyaman dibaca.

> **Contoh:** Buku teks DjVu 180 MB membuka halaman 1 seketika; Lembut + Otomatis (GPU) menghilangkan bintik abu-abu di Sepia atau Gelap.

> 💡 **Tips:** Pada perangkat E-Ink lama filter otomatis dinonaktifkan agar kontras tajam dan pergantian halaman instan.

### Studio Desain Buku & GlyphArt, Art Core 7.0 & .DOC Bawaan

Rancang inisial 3D dan bingkai halaman dengan Rust/WASM Art Core 7.0, impor paket alfabet lokal, atur margin persentase terpadu, dan baca .doc / .doc.zip secara luring.

**Cara melakukannya:**
1. Buka Studio Desain & GlyphArt di pengaturan pembaca untuk lilitan 3D, optik permata, dan 10 peran dekorasi.
2. Pilih SVG Klasik, 3D PBR, atau Musiman (10 motif) dan bagikan preset melalui token BKA1/BKT1.
3. Impor paket .alphabet.bookomx.zip di pengelola paket alfabet.
4. Atur margin persentase terpadu (0–25%) untuk EPUB, FB2, DOC, PDF, DjVu, dan Gulungan Perkamen.

> **Contoh:** Aktifkan Gotik + Salju 40% di Art Core 7.0, salin token BKA1, lalu tempel di tablet lain dalam satu ketukan.

> 💡 **Tips:** File Microsoft Word .doc dan .doc.zip lama terbuka sepenuhnya luring dengan parser OLE2 bawaan.

<figure>
  <img src="./assets/screenshots/07-reader-main.webp" alt="07. Pembaca Bawaan & Gulungan Perkamen Kuno" />
  <figcaption><strong>07. Pembaca Bawaan & Gulungan Perkamen Kuno</strong> — Baca EPUB, FB2, PDF, DjVu, komik, dan manga dengan 12 tema (termasuk Perkamen & E-Ink), kamus, dan TTS.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/08-reader-quotes-hub.webp" alt="08. Markah, #Tag & Kartu Kutipan" />
  <figcaption><strong>08. Markah, #Tag & Kartu Kutipan</strong> — Cari sorotan di seluruh perpustakaan, buat Kartu Kutipan PNG/SVG, dan lompat langsung ke halamannya.</figcaption>
</figure>

---

<a id="sec-formats"></a>
## 6. Format yang Didukung (20+ Jenis Buku, Komik & Dokumen)

<details>
<summary><strong>Buka tabel kompatibilitas format lengkap</strong></summary>

| Format | Baca & Ganti Nama | Edit Tag & Sampul | Pembaca Bawaan |
| --- | :---: | :---: | :---: |
| `EPUB 2 / 3, KEPUB` | Ya | Ya | Ya |
| `FB2, FB2.ZIP, FB3` | Ya | Ya | Ya |
| `MOBI, AZW, AZW3, AZW8 / KFX (unencrypted)` | Ya | Ya | Ya |
| `PDF` | Ya | Ya | Ya |
| `DjVu` | Ya | Hanya baca | Ya |
| `CBZ (ComicInfo.xml)` | Ya | Ya | Ya |
| `CBR (official UnRAR), CB7, CBT, CBA` | Ya | Hanya baca | Ya |
| `Markdown (.md, YAML Frontmatter)` | Ya | Ya | Ya |
| `TXT, RTF, HTML, DOC, DOCX, ODT` | Ya | Hanya baca | Ya |
| `ZIP archives (*.zip)` | Ya | Ya | Ya |

</details>

---

<a id="sec-pricing"></a>
## 7. Lisensi Transparan (Tanpa Iklan)

- Gratis diunduh & dijelajahi: Jelajahi folder, periksa sampul & metadata, uji pratinjau ganti nama, dan buka di pembaca eksternal tanpa biaya.
- Buka semua fitur tanpa batas lewat Google Play Billing:
- — Langganan fleksibel (bulanan atau tahunan dengan uji coba gratis 3 hari — batalkan kapan saja), ATAU
- — Lisensi Seumur Hidup (Lifetime) sekali bayar tanpa biaya berulang.

### BooKomX v1.0.0

- Komandan Multipanel Ponsel: 2–5 tab geser atau layar bagi Atas/Bawah + Tempel Cerdas.
- Bilah ringkas ponsel: ikon default, pencarian lipat, Konsol Aksi & tips tekan lama di tiap tombol.
- Komandan multipanel (2–5 panel, File / Daftar / Pratinjau), pembaca bawaan, kamus offline & E-Ink.
- Studio metadata/sampul langsung, OCR lokal, duplikat SHA-256, .BooKomXTrash & 40 bahasa (RTL).
- Gulungan Kuno (6 gaya), pencarian sorotan, #tag, Kartu Kutipan PNG/SVG & hub Kutipan Katalog.

---

<a id="sec-roadmap"></a>
## 8. Peta Jalan & Rencana Mendatang

BooKomX terus dikembangkan sebagai platform perpustakaan offline jangka panjang:

- Perluasan Knowledge Engine: filter Graf lebih kaya, linimasa, dan ekspor.
- Preset tipografi tambahan, gaya Gulungan Perkamen, dan paket inisial 3D Art Core.
- Peningkatan katalog OPDS, folder jaringan, dan pencadangan.
- Tutorial video langkah demi langkah di YouTube (setelah rilis Google Play).
- Penyempurnaan parser format dan terjemahan dalam 40 bahasa.

---

<a id="sec-companion"></a>
## 9. Pendamping Ringan: AeBRen (Gratis)

Jika Anda hanya butuh pengganti nama berkas massal offline yang ringan dan gratis, gunakan pendamping kami **AeBRen** (`com.aebren.app`). Templat AeBRen berpindah ke BooKomX dengan satu ketukan.

> **AeBRen (`com.aebren.app`, v1.0.3):** #Gr3y’s Advanced eBook ReNamer (AeBRen) adalah manajer file offline ringan dan alat ganti nama massal khusus e-book. AeBRen membaca metadata internal buku dan membuat nama rapi dengan rumus bersyarat if().

<details>
<summary><strong>Bandingkan BooKomX (Utama) vs AeBRen (Pendamping Gratis)</strong></summary>

| Fitur | BooKomX (Aplikasi Utama) | AeBRen (Pendamping Gratis) |
| --- | --- | --- |
| **Iklan** | Tanpa iklan (uji coba 3 hari atau lisensi seumur hidup sekali bayar) | Gratis dengan iklan AdMob yang tidak mengganggu |
| **Manajer Berkas** | Multipanel (2–5 panel), Seret & Lepas, Sampah lokal | Manajer berkas offline panel tunggal |
| **Ganti Nama Massal** | Semua tag, bengkel RegEx, pohon folder kustom | 6 tag inti, rumus if(), folder penulis |
| **Metadata, Sampul & OCR** | Edit langsung di berkas, studio sampul, OCR offline | Tampilan hanya-baca + ganti nama manual |
| **Katalog & Graf** | Karya/Edisi/Tokoh/Tempat/Linimasa/Graf + Pusat Kutipan | Tidak termasuk |
| **Pembaca Bawaan** | EPUB/FB2/PDF/DjVu/Komik/Manga, Perkamen, TTS, StarDict | Membuka buku di pembaca eksternal |

</details>

---

<a id="sec-privacy"></a>
## 10. Privasi, Keamanan & Kebijakan DRM

- 100% lokal. Hanya bekerja dengan file bebas DRM dan tidak pernah menghapus atau melewati DRM.

📄 [Baca Kebijakan Privasi & Ketentuan Penggunaan (EULA) Lengkap](./TERMS_AND_PRIVACY.md)

---

<a id="sec-faq"></a>
## 11. Pertanyaan Umum (FAQ) & Dukungan

<details open>
<summary><strong>Buka jawaban FAQ</strong></summary>

**Apakah BooKomX memerlukan internet atau akun?**  
Tidak. Semua operasi berkas, ganti nama, metadata, OCR, katalog, Graf, dan membaca berjalan 100% lokal di Android.

**Apakah BooKomX menghapus atau membobol DRM?**  
Tidak pernah. Berkas ber-DRM dilewati dengan aman.

**Apakah cocok untuk pembaca E-Ink dan tablet?**  
Ya. Tersedia tema E-Ink kontras tinggi tanpa animasi serta tata letak 2–5 panel adaptif untuk tablet.

**Bisakah saya memindahkan templat dari AeBRen ke BooKomX?**  
Ya, cukup satu ketukan secara lokal.

**Ke mana melapor bug atau perbaikan terjemahan?**  
Kirim email langsung ke gr8gr3y@gmail.com.

</details>

**Dukungan & Masukan:** [gr8gr3y@gmail.com](mailto:gr8gr3y@gmail.com)

---

*Catatan terjemahan: mohon maaf atas kemungkinan ketidaktepatan — lokalisasi bahasa Indonesia dibuat dengan terjemahan mesin (lokalisasi resmi adalah bahasa Ukraina, Rusia, Inggris AS, dan Inggris India).*
