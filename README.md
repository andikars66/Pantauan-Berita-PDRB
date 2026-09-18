# Tukang Koran

**Telusur Kabar Aktivitas Ekonomi Regional — Koleksi, Kategorisasi, dan Analisis PDRB**

Aplikasi Streamlit satu halaman untuk mengumpulkan berita dari Serper, Inside Lombok, Lombok Post, Radar Mandalika, Radar Lombok, Suara NTB, dan Pemkab Lombok Tengah, lalu mengklasifikasikannya secara rule-based ke taxonomy PDRB Lapangan Usaha dan Pengeluaran. Hasil hanya disimpan dalam session aktif dan dapat diunduh sebagai dua file Excel.

## Menjalankan secara lokal

Gunakan Python 3.11 atau 3.12. Dari root repository:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .streamlit\secrets.toml.example .streamlit\secrets.toml
```

Isi `.streamlit/secrets.toml` dengan satu atau beberapa key Serper:

```toml
SERPER_API_KEYS = ["key-pertama", "key-kedua"]
```

File tersebut sudah diabaikan Git. Jangan menaruh key pada kode, CSV, README, atau commit.

Jalankan aplikasi:

```powershell
streamlit run app.py
```

Tanpa key Serper, aplikasi tetap menjalankan seluruh portal aktif dan menandai Serper gagal secara terkontrol.

## Konfigurasi

Semua konfigurasi bisnis berada di `config/`:

- `taxonomy.csv`: hierarchy, kode, label, dan urutan resmi taxonomy.
- `serper_keywords.csv`: keyword pencarian Serper dalam format panjang. Setiap leaf memiliki 3–10 keyword; parent boleh lebih banyak dan harus mewakili setiap direct child.
- `classification_keywords.csv`: daftar `include_keywords`, `exclude_keywords`, `positive_keywords`, dan `negative_keywords` per taxonomy. Daftar dalam satu cell dipisahkan dengan koma `,`. Karena delimiter CSV juga koma, cell berisi beberapa keyword harus diapit tanda kutip ganda (contoh: `"padi,jagung,gabah"`). Excel akan menangani pengutipan ini saat menyimpan CSV. Pemisah lama `|` ditolak dengan pesan validasi.
- `global_exclude_keywords.csv`: term yang mencegah sebuah berita diklasifikasikan ke taxonomy mana pun.
- `geography.csv`: istilah Lombok Tengah, NTB, dan wilayah NTB lain.
- `portals.csv`: enam archive portal yang didukung dan guard `max_pages` per sumber.

Keyword pencarian dan klasifikasi sepenuhnya terpisah. Jika parent dipilih, Serper hanya memakai keyword parent; descendant yang ikut terpilih melalui hierarchy tidak membuat query tambahan. Keyword parent dibagi menjadi pack maksimal sepuluh term per request bila diperlukan.

Konfigurasi divalidasi saat aplikasi dibuka. Kode taxonomy duplikat, parent invalid, keyword Serper kurang, child yang belum terwakili pada keyword parent, rule klasifikasi invalid, atau taxonomy tanpa include rule akan menghasilkan pesan yang jelas.

## Tests

```powershell
python -m pip install -r requirements-dev.txt
python -m pytest -q
```

Tests menggunakan mock/fixture dan tidak mengonsumsi kuota Serper atau melakukan crawl portal live.

## Deploy ke Streamlit Community Cloud

1. Push repository ke GitHub tanpa `.streamlit/secrets.toml`.
2. Buat app baru di Streamlit Community Cloud dengan entrypoint `app.py`.
3. Tambahkan `SERPER_API_KEYS` melalui **App settings → Secrets** memakai format TOML di atas.
4. Deploy. Dependency Python murni pada `requirements.txt`; tidak diperlukan database, browser automation, atau service terpisah.

Perubahan HTML portal eksternal dapat membuat satu scraper berstatus warning/gagal, tetapi sumber lain dan ekspor hasil parsial tetap berjalan.

## Pengumpulan paralel

Serper dan portal aktif dikumpulkan bersamaan dengan maksimal empat pekerjaan sumber. Serper menjalankan maksimal tiga query bersamaan dalam batch kecil; jumlah query rencana dan batas hasil per query tetap sama. Key yang ditolak diingat selama satu run, dengan failover dan penghitung yang dilindungi lock. Timeout diulang pada key yang sama dan tidak menonaktifkan key. Tidak ada tambahan dependency untuk paralelisasi.

Tiap portal memakai session tersendiri dan pagination berurutan (satu request pada satu waktu per portal). Progress Streamlit diperbarui pada thread utama. Urutan hasil tetap mengikuti konfigurasi/query, dan kegagalan satu sumber tidak membatalkan sumber lain. Halaman gagal setelah sebagian hasil terkumpul menghasilkan warning beserta hasil parsial.

Portal yang tersedia pada `portals.csv`:

- `inside_lombok`: https://insidelombok.id/category/lombok-tengah/
- `lombok_post`: https://lombokpost.jawapos.com/tag/lombok-tengah
- `radar_mandalika`: https://radarmandalika.id/category/lombok-tengah/
- `radar_lombok`: https://radarlombok.co.id/daerah/lombok-tengah
- `suara_ntb`: https://suarantb.com/category/ntb/lombok-tengah/
- `pemkab_loteng`: https://lomboktengahkab.go.id/berita/

Sumber dapat dinonaktifkan melalui `active=false`. Pemkab memakai offset 15 artikel per halaman; detail artikel dalam periode diambil untuk melengkapi judul arsip yang terpotong. Radar Lombok mengambil tanggal dari detail hanya untuk kartu utama yang tidak mencantumkan tanggal. Sumber lain memakai judul dan cuplikan arsip. Kartu unggulan Radar Lombok/Suara NTB hanya dibaca pada halaman pertama agar tidak menghambat penghentian pagination untuk periode lama. Jika tanggal Suara NTB tidak tampil pada kartu utama, tanggal diambil dari struktur URL artikel bertanggal. Halaman tanpa struktur yang dikenali menghasilkan error/warning, bukan sukses dengan nol artikel.

Penambahan portal, delimiter koma, dan pengumpulan paralel mengikuti permintaan perubahan setelah PRD; `PRD.md` tetap dipertahankan.

## Sumber berita dan sisa kredit

Blok **Parameter pencarian** menyediakan checkbox **Sumber berita** untuk Serper dan setiap portal aktif. Semua dicentang secara default. Minimal satu sumber dan satu kategori harus dipilih. Hanya sumber terpilih yang dikumpulkan dan masuk diagnostics; jika Serper tidak dipilih, tidak ada query pencarian Serper yang dibuat atau dikirim. Pemeriksaan saldo akun untuk tag tetap dilakukan terpisah.

Tag **Credits left** menjumlahkan `balance` dari `GET https://google.serper.dev/account` untuk seluruh API key berbeda yang dikonfigurasi (key identik yang terulang dihitung sekali). Pemeriksaan memakai maksimal tiga request bersamaan, timeout terbatas, dan cache per session selama lima menit yang diperbarui pada interaksi berikutnya atau setelah pencarian Serper. Tidak ada key atau respons akun mentah yang ditampilkan/disimpan dalam cache. Jika salah satu saldo gagal diperiksa, total ditampilkan **Tidak tersedia**, disertai jumlah key yang berhasil diperiksa. Tanpa key, tag menampilkan 0 dengan keterangan konfigurasi belum tersedia. Angka merupakan saldo saat pemeriksaan terakhir, sehingga penggunaan dari aplikasi lain dapat membuatnya berubah.

## Tampilan dan Desain Sistem

Tukang Koran mengadopsi identitas visual modern berbasis standar institusi **Badan Pusat Statistik (BPS)** dengan palet warna bersih, kontras tinggi, dan hierarki visual yang terstruktur:
- **Latar Belakang:** Slate 50 netral (`#F8FAFC`) dengan gradien lembut bernuansa biru keperakan.
- **Aksen Utama & Tombol:** Royal Blue BPS (`#005FB8`) bergradien ke `#004C99`, tombol utama memakai teks putih bersih (`#FFFFFF`) dengan efek elevasi dinamis (*hover & active states*).
- **Kartu & Kontainer:** Kontainer putih murni (`#FFFFFF`) dengan radius 14 px, border halus (`#E2E8F0`), dan elevasi bayangan lembut (*soft shadow*).
- **Aksen Indikator Sentimen:** Hijau Zamrud (`#10B981`) untuk sentimen Positif, Merah Koral (`#EF4444`) untuk sentimen Negatif, dan Slate Baja (`#64748B`) untuk Netral.
- **Responsif & Tipografi:** Layout responsif hingga maksimum 1120 px dengan transisi kolom pada layar kecil, font sistem sans-serif modern berkecepatan muat instan tanpa ketergantungan CDN eksternal, serta fokus keyboard yang ramah aksesibilitas.
- **Konfigurasi Tema:** Token visual dipusatkan di `static/styles.css` dan dikonfigurasikan di `.streamlit/config.toml` (termasuk `enableStaticServing = true` untuk aset statis dan dokumen panduan).

## Buku Panduan Penggunaan

Pada bagian atas antarmuka (tepat di bawah header aplikasi), tersedia **📖 Buku Panduan Penggunaan** dalam bentuk panel yang dapat diciutkan/dibuka (*collapsible expander*, default tertutup). Dokumen panduan bersumber dari `static/Panduan_Penggunaan_Tukang_Koran.pdf`. Ketika dibuka, pengguna dapat:
- Mengunduh file PDF panduan langsung ke perangkat lokal melalui tombol unduh.
- Membuka file PDF pada tab peramban baru untuk membaca dengan tampilan penuh.
- Membaca pratinjau dokumen langsung di dalam aplikasi melalui penampil PDF tersemat (*embedded viewer* responsif).

## Identitas Instansi (BPS Kabupaten Lombok Tengah)

Aplikasi mengintegrasikan identitas resmi **Badan Pusat Statistik (khususnya BPS Kabupaten Lombok Tengah)** di seluruh elemen utama:
- **Header:** Lambang resmi BPS (vektor SVG 3 warna: Biru, Hijau, Oranye) bersanding dengan badge instansi *Badan Pusat Statistik Kabupaten Lombok Tengah*, judul *Tukang Koran*, subjudul peruntukan analisis PDRB, serta badge status kuota Serper real-time.
- **Panel Parameter:** Tata letak modular berikon tematik (`⚙️ Parameter Pencarian`, `🗓️ Periode Analisis`, `🏷️ Klasifikasi Taxonomy PDRB`, `🌐 Sumber Berita`) dengan selektor hierarkis berbasis popover dan badge ringkasan periode.
- **Buku Panduan:** Penandaan instansi dan pedoman teknis operasional bagi analis PDRB.
- **Footer:** Catatan atribusi resmi di bagian bawah halaman untuk mendukung kompilasi dan analisis fenomena ekonomi PDRB (Lapangan Usaha & Pengeluaran) di BPS Kabupaten Lombok Tengah.
