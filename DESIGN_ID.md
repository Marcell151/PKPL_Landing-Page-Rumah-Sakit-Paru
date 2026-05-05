# Sistem Desain Terinspirasi oleh Harmoni Napas

## 1. Tema Visual & Suasana

Sistem desain Harmoni Napas mewujudkan identitas merek layanan kesehatan yang profesional namun mudah didekati, berakar pada penyembuhan, kepercayaan, dan keunggulan medis modern. Bahasa visualnya menggabungkan warna-warna hijau kebiruan (teal) yang menenangkan dengan dasar netral yang canggih, membangkitkan nuansa alam (pernapasan, napas, kesehatan) serta presisi klinis. Estetika ini mengutamakan kejelasan dan keterbacaan, memastikan informasi medis yang penting dapat diakses tanpa mengorbankan kehangatan dan koneksi manusia. Setiap elemen desain mencerminkan komitmen merek terhadap perawatan pernapasan yang penuh kasih sayang, yang disampaikan melalui teknologi canggih dan dokter ahli.

**Karakteristik Utama**
- Palet utama hijau kebiruan (teal) melambangkan napas, vitalitas, dan kepercayaan medis
- Estetika yang bersih dan minimalis dengan ruang kosong (whitespace) yang luas untuk fokus dan kejelasan
- Desain tombol yang membulat dan bersahabat untuk melembutkan kesan formal medis
- Latar belakang aksen yang lembut dan redup untuk mengurangi beban kognitif
- Desain yang mengutamakan tipografi untuk menekankan hierarki informasi
- Lapisan bayangan (shadow) halus yang menambah kedalaman tanpa kebisingan visual

## 2. Palet Warna & Peran

### Warna Utama (Primary)

- **Teal Primary** (`#00796B`): Elemen interaktif utama, judul, titik sentuh merek utama; paling sering digunakan di seluruh tombol, tautan, dan navigasi
- **Teal Dark** (`#004D40`): Penekanan sekunder, interaksi yang lebih dalam, tautan teks; digunakan untuk teks tombol dan status interaktif sekunder
- **Teal Deep** (`#00332A`): Jarang digunakan, hanya untuk kontras tertinggi; disediakan khusus untuk penekanan kritis atau pertimbangan mode gelap (dark mode)

### Warna Aksen

- **Teal Light** (`#A7CCC7`): Aksen halus untuk lencana (badge), latar belakang ikon sekunder, sorotan redup; menciptakan daya tarik visual tanpa terkesan berlebihan
- **Teal Surface** (`#E0F2F1`): Warna latar belakang terang untuk seksi fitur, latar belakang ajakan bertindak (call-to-action) yang halus; mendorong pemindaian visual

### Skala Netral

- **Charcoal** (`#212121`): Warna teks utama untuk konten bodi, judul, informasi dengan kontras tinggi; memastikan keterbacaan di semua permukaan
- **Gray Secondary** (`#616161`): Teks sekunder, konten deskriptif, metadata yang diredam; memberikan hierarki visual di bawah teks utama

### Permukaan & Batas (Surface & Borders)

- **White** (`#FFFFFF`): Latar belakang kartu, permukaan utama untuk konten berlapis, status standar tombol
- **Off-White** (`#F0F4F4`): Warna latar belakang halus untuk pemisahan visual minimal; mengurangi kontras yang tajam
- **Lightest Gray** (`#FAFAFA`): Penggunaan langka untuk latar belakang yang sangat halus; mendekati putih untuk diferensiasi minimal

## 3. Aturan Tipografi

### Jenis Huruf (Font Family)

**Utama:** Outfit (sans-serif) – `font-family: 'Outfit', sans-serif; font-weight: 400, 500, 700`  
**Cadangan:** Arial, Helvetica Neue, sans-serif

### Hierarki

| Peran | Font | Ukuran | Ketebalan (Weight) | Tinggi Baris (Line Height) | Jarak Huruf | Catatan |
|------|------|------|--------|-------------|-----------------|-------|
| Tampilan (H1) | Outfit | 54px | 700 | 64.8px | 0px | Judul utama Hero, judul halaman |
| Judul Besar (H2) | Outfit | 39.6px | 700 | 47.52px | 0px | Judul seksi, subseksi utama |
| Judul Sedang (H3) | Outfit | 25.2px | 700 | 30.24px | 0px | Judul kartu, header subseksi |
| Judul Kecil (H4) | Outfit | 18px | 700 | 21.6px | 0px | Label fitur, judul komponen |
| Span/Penekanan | Outfit | 28.8px | 700 | 46.08px | 0px | Sorotan statistik atau info penting |
| Teks Bodi | Outfit | 19.8px | 400 | 31.68px | 0px | Konten paragraf utama, deskripsi |
| Item Daftar | Outfit | 18px | 400 | 28.8px | 0px | Poin (bullet), daftar bernomor |
| Kecil/Keterangan | Outfit | 16.2px | 500 | 25.92px | 0px | Label, metadata, teks sekunder |
| Teks Tombol | Arial | 13.3333px | 400 | normal | 0px | Tombol dan label interaktif |

### Prinsip

- **Utamakan Kejelasan:** Tinggi x-height yang besar dan tinggi baris yang lega memastikan keterbacaan bahkan pada layar kecil dan dalam konteks medis
- **Kontras Ketebalan:** Ketebalan 700 (bold) pada judul menciptakan hierarki yang jelas; ketebalan 400 pada bodi mempertahankan kesan bersahabat
- **Jarak Baris (Leading) Lega:** Rasio tinggi baris 1.2–1.5x mengurangi beban kognitif dan mendukung aksesibilitas
- **Skala Konsisten:** Setiap langkah ukuran memberikan pemisahan visual yang berbeda tanpa lompatan yang sembarangan
- **Karakter Netral:** Desain modern dan geometris dari Outfit menghindari kesan medis yang terlalu kaku sambil mempertahankan profesionalisme

## 4. Gaya Komponen

### Tombol

#### Tombol Solid Utama (Primary Solid Button)
- **Background:** `#00796B`
- **Warna Teks:** `#FFFFFF`
- **Ukuran Font:** `20.7px`
- **Ketebalan Font:** `700`
- **Jenis Font:** `Outfit`
- **Padding:** `18px 35px`
- **Border Radius:** `30px`
- **Border:** `0px none`
- **Box Shadow:** `rgba(0, 121, 107, 0.3) 0px 8px 20px 0px`
- **Tinggi:** `69px` (dihitung otomatis)
- **Tinggi Baris:** `33.12px`
- **Saat Hover:** Background `#006B62`, shadow `rgba(0, 121, 107, 0.4) 0px 10px 24px 0px`
- **Saat Aktif:** Background `#005550`, shadow `rgba(0, 121, 107, 0.2) 0px 4px 12px 0px`

#### Tombol Garis Tepi Sekunder (Secondary Outline Button)
- **Background:** `transparent` atau `rgba(0, 0, 0, 0)`
- **Warna Teks:** `#00796B`
- **Ukuran Font:** `18px`
- **Ketebalan Font:** `700`
- **Jenis Font:** `Outfit`
- **Padding:** `10px 25px`
- **Border Radius:** `30px`
- **Border:** `2px solid #00796B`
- **Box Shadow:** `none`
- **Tinggi:** `52px` (dihitung otomatis)
- **Tinggi Baris:** `28.8px`
- **Saat Hover:** Background `#E0F2F1`, border color `#004D40`
- **Saat Aktif:** Background `#A7CCC7`, text color `#004D40`

#### Tombol Transparan/Tautan (Ghost/Link Button)
- **Background:** `transparent` atau `rgba(0, 0, 0, 0)`
- **Warna Teks:** `#00796B`
- **Ukuran Font:** `18px`
- **Ketebalan Font:** `700`
- **Jenis Font:** `Outfit`
- **Padding:** `0px`
- **Border Radius:** `0px`
- **Border:** `0px none`
- **Box Shadow:** `none`
- **Tinggi Baris:** `28.8px`
- **Saat Hover:** Warna teks `#004D40`, text-decoration underline
- **Saat Aktif:** Warna teks `#005550`

#### Tombol Ikon Lingkaran
- **Background:** `#FFFFFF`
- **Warna Teks:** `#004D40`
- **Ukuran Font:** `13.3333px`
- **Ketebalan Font:** `400`
- **Jenis Font:** `Arial`
- **Padding:** `0px`
- **Border Radius:** `50%`
- **Border:** `0px none`
- **Box Shadow:** `rgba(0, 0, 0, 0.1) 0px 4px 15px 0px`
- **Tinggi:** `55px`
- **Lebar:** `55px`
- **Tinggi Baris:** `normal`
- **Saat Hover:** Background `#F0F4F4`, shadow `rgba(0, 0, 0, 0.15) 0px 6px 18px 0px`
- **Saat Aktif:** Background `#E0F2F1`, shadow `rgba(0, 0, 0, 0.08) 0px 2px 8px 0px`

### Kartu & Kontainer (Cards & Containers)

#### Kartu Fitur Layanan
- **Background:** `#FFFFFF`
- **Warna Teks:** `#212121`
- **Ukuran Font:** `18px`
- **Ketebalan Font:** `400`
- **Jenis Font:** `Outfit`
- **Padding:** `50px 40px`
- **Border Radius:** `16px`
- **Border:** `0px none`
- **Box Shadow:** `rgba(0, 77, 64, 0.05) 0px 10px 30px 0px`
- **Tinggi Baris:** `28.8px`
- **Saat Hover:** Shadow `rgba(0, 77, 64, 0.08) 0px 12px 36px 0px`, transform translateY -2px
- **Jarak Konten:** Ikon 24px di bawah padding atas, judul 16px di bawah ikon, deskripsi 12px di bawah judul

#### Kontainer Konten (Seksi Hero)
- **Background:** `transparent` dengan overlay gambar latar belakang
- **Warna Teks:** `#00796B` (untuk judul), `#616161` (untuk teks deskriptif)
- **Ukuran Font:** Bervariasi per elemen anak
- **Ketebalan Font:** Bervariasi
- **Jenis Font:** `Outfit`
- **Padding:** `80px 40px`
- **Border Radius:** `0px`
- **Border:** `0px none`
- **Box Shadow:** `none`
- **Tinggi Baris:** Bervariasi

#### Kontainer Lencana (Badge)
- **Background:** `#E0F2F1`
- **Warna Teks:** `#004D40`
- **Ukuran Font:** `16.2px`
- **Ketebalan Font:** `500`
- **Jenis Font:** `Outfit`
- **Padding:** `8px 16px`
- **Border Radius:** `20px`
- **Border:** `0px none`
- **Box Shadow:** `none`
- **Tinggi Baris:** `25.92px`

### Navigasi

#### Navigasi Header
- **Background:** `transparent` atau `#FFFFFF`
- **Warna Teks:** `#212121`
- **Ukuran Font:** `18px`
- **Ketebalan Font:** `400`
- **Jenis Font:** `Outfit`
- **Padding:** `0px` (per item nav); padding kontainer `16px 40px`
- **Border Radius:** `0px`
- **Border:** `0px none`
- **Box Shadow:** `rgba(0, 0, 0, 0.03) 0px 4px 15px 0px` (pada status scroll/sticky)
- **Tinggi Baris:** `28.8px`
- **Jarak Item:** `32px` celah antar item nav
- **Warna Tautan Aktif:** `#00796B`
- **Saat Hover:** Warna teks `#00796B`, underline opacity 0.5

#### Logo/Tautan Merek
- **Background:** `transparent`
- **Warna Teks:** `#004D40`
- **Ukuran Font:** `28.8px`
- **Ketebalan Font:** `700`
- **Jenis Font:** `Outfit`
- **Padding:** `0px`
- **Border Radius:** `0px`
- **Border:** `0px none`
- **Box Shadow:** `none`
- **Tinggi Baris:** `46.08px`

### Input & Formulir

#### Input Teks
- **Background:** `#FFFFFF`
- **Warna Teks:** `#212121`
- **Ukuran Font:** `18px`
- **Ketebalan Font:** `400`
- **Jenis Font:** `Outfit`
- **Padding:** `12px 16px`
- **Border Radius:** `8px`
- **Border:** `1px solid #A7CCC7`
- **Box Shadow:** `none`
- **Tinggi Baris:** `28.8px`
- **Saat Fokus:** Warna border `#00796B`, shadow `0px 0px 0px 3px rgba(0, 121, 107, 0.1)`
- **Warna Placeholder:** `#616161`

#### Area Teks (Text Area)
- **Background:** `#FFFFFF`
- **Warna Teks:** `#212121`
- **Ukuran Font:** `18px`
- **Ketebalan Font:** `400`
- **Jenis Font:** `Outfit`
- **Padding:** `12px 16px`
- **Border Radius:** `8px`
- **Border:** `1px solid #A7CCC7`
- **Box Shadow:** `none`
- **Tinggi Baris:** `28.8px`
- **Tinggi Minimal:** `120px`
- **Saat Fokus:** Warna border `#00796B`, shadow `0px 0px 0px 3px rgba(0, 121, 107, 0.1)`

## 5. Prinsip Tata Letak (Layout)

### Sistem Spasi (Spacing)

Sistem spasi menggunakan unit dasar 8px dengan pengali yang konsisten untuk tata letak yang dapat diprediksi dan proporsional.

- **8px:** Jarak rapat antar elemen sejajar terkait, celah ikon-teks
- **16px:** Padding di dalam komponen, jarak antar field formulir
- **20px:** Jarak vertikal antar blok konten
- **24px:** Margin horizontal, jarak antar grup kartu
- **32px:** Celah antar seksi, jarak antar area konten utama
- **36px:** Pemisahan vertikal besar antar seksi
- **40px:** Padding kontainer, ruang bernapas horizontal
- **52px:** Padding internal besar di dalam kartu atau seksi
- **60px:** Jarak vertikal seksi utama
- **72px:** Pemisahan vertikal tingkat halaman
- **76px:** Ruang bernapas ekstra antar area yang berbeda
- **80px:** Padding maksimum untuk hero/seksi unggulan

### Grid & Kontainer

- **Lebar Maksimal Kontainer:** `1200px`
- **Strategi Grid:** Grid responsif 12 kolom yang beradaptasi dengan breakpoint
- **Lebar Kolom:** `~100px` per kolom pada lebar maksimum
- **Lebar Celah (Gutter):** `24px` antar kolom
- **Jarak Grid Kartu:** Tata letak 3 kolom di desktop (lebar kartu `373px`), 1–2 kolom di tablet/mobile
- **Padding Horizontal:** `40px` di semua breakpoint; berkurang menjadi `20px` di mobile

### Filosofi Ruang Kosong (Whitespace)

Harmoni Napas merangkul ruang kosong yang luas sebagai prinsip desain medis—mengurangi beban kognitif, memprioritaskan informasi, dan menyampaikan profesionalisme layanan kesehatan. Setiap seksi dipisahkan secara visual oleh margin vertikal 60–80px, memberikan ruang bernapas dan fokus. Padding horizontal 40px memastikan konten tidak pernah terasa sesak. Kartu dan komponen menyertakan padding internal 50px, membentuk hierarki melalui isolasi alih-alih kebisingan visual.

### Skala Border Radius

- **0px:** Navigasi, header, seksi lebar penuh; presisi klinis
- **8px:** Input formulir, elemen interaktif kecil; pelembutan minimal
- **16px:** Kartu, kontainer, permukaan berukuran sedang; kelembutan utama
- **20px:** Latar belakang lencana (badge); kontainer bundar kecil
- **30px:** Tombol, elemen interaktif berbentuk pil; bersahabat, tidak mengancam
- **50%:** Tombol ikon lingkaran; membulat penuh untuk titik fokus

## 6. Kedalaman & Elevasi

| Tingkat | Perlakuan | Penggunaan |
|-------|-----------|-----|
| Datar (Flat) | Tanpa shadow | Teks, ikon, latar belakang tanpa pelapisan |
| Halus (sm) | `rgba(0, 77, 64, 0.05) 0px 10px 30px 0px` | Kartu, kontainer; kedalaman lembut untuk konten yang dikelompokkan |
| Sedang (md) | `rgba(0, 0, 0, 0.1) 0px 4px 15px 0px` | Tombol ikon lingkaran, elemen interaktif sekunder |
| Tinggi (lg) | `rgba(0, 121, 107, 0.3) 0px 8px 20px 0px` | Tombol ajakan bertindak (CTA) utama; penonjolan visual maksimal |
| Navigasi (xl) | `rgba(0, 0, 0, 0.03) 0px 4px 15px 0px` | Header lengket/scrolled; bayangan minimal untuk keamanan navigasi |

**Filosofi Bayangan (Shadow):**  
Bayangan pada Harmoni Napas dibuat redup dan disengaja, menggunakan warna teal-green merek untuk elevasi utama (mencerminkan kepercayaan dan otoritas medis) dan warna hitam netral digunakan secukupnya untuk elemen sekunder. Bayangan ada untuk memandu hierarki dan membangun interaktivitas yang dapat diklik, tidak pernah untuk mendominasi. Sistem ini lebih menyukai radius blur yang halus (15–30px) dan opasitas rendah (3–30%) daripada tetesan bayangan yang tajam dan dramatis, mempertahankan estetika yang tenang dan klinis.

## 7. Anjuran dan Larangan (Do's and Don'ts)

### Anjuran (Do)

- **Gunakan teal-green (#00796B) untuk semua elemen interaktif utama** — tombol, tautan, status navigasi aktif memastikan identitas merek yang konsisten dan kepercayaan pengguna
- **Pertahankan padding minimal 16px di dalam kartu** dan jarak `24px` antar grup kartu untuk ruang bernapas visual
- **Terapkan border radius 30px untuk semua gaya tombol** (kecuali tombol transparan/ghost) untuk nuansa bersahabat dan non-klinis
- **Gunakan bayangan kartu halus (tingkat sm) secara konsisten** untuk semua permukaan yang dinaikkan agar mempertahankan hierarki visual
- **Hormati unit dasar 8px pada semua nilai spasi** — gunakan pengali 8, 16, 24, 32, 40, 52, 60, 72, 80px untuk konsistensi proporsional
- **Prioritaskan ketebalan (weight) font Outfit 700 untuk judul** dan semua label interaktif — cetak tebal menciptakan hierarki visual yang jelas
- **Gunakan E0F2F1 (teal light surface) untuk warna latar belakang fitur** dan info (call-out) sekunder
- **Tumpuk konten dengan margin vertikal 60–80px** antar seksi utama untuk pemisahan informasi

### Larangan (Don't)

- **Jangan gunakan teal utama pada latar belakang gelap** — mengurangi kontras dan aksesibilitas; gunakan teks putih atau off-white sebagai gantinya
- **Jangan mencampur nilai border radius** — patuhi skala yang ditentukan (0, 8, 16, 20, 30, 50%) untuk menjaga koherensi sistem
- **Jangan terapkan bayangan lebih besar dari tingkat lg (20px blur)** kecuali dalam kondisi hover/aktif yang jarang terjadi; bayangan berlebihan mengganggu estetika yang tenang
- **Jangan gunakan abu-abu (#616161) sebagai warna teks utama untuk konten bodi** — gunakan hanya untuk teks sekunder, deskriptif, atau metadata
- **Jangan melebihi padding internal 52px dalam kartu** tanpa alasan kuat; padding berlebihan membuang-buang ruang dalam konteks medis
- **Jangan gunakan ukuran font sembarangan di luar tabel hierarki tipografi** — pertahankan sistem skala (16.2, 18, 19.8, 25.2, 28.8, 39.6, 54px)
- **Jangan membuat tombol dengan tinggi di bawah 48px** tanpa meninjau aksesibilitas; target sentuh harus memenuhi panduan WCAG
- **Jangan mencampur font Outfit dan Arial di blok teks yang sama** — gunakan Arial hanya untuk teks tombol kecil (13.3px); semua tulisan lain menggunakan Outfit

## 8. Perilaku Responsif

### Titik Putus (Breakpoints)

| Nama | Lebar | Perubahan Utama |
|------|-------|-------------|
| Mobile (XS) | 320–480px | Tata letak kartu 1 kolom, padding horizontal 20px, H1 36px, navigasi menyusut menjadi menu hamburger |
| Tablet (SM) | 481–768px | Grid kartu 2 kolom, padding horizontal 24px, H1 42px, navigasi penuh kembali muncul |
| Desktop (MD) | 769–1024px | Grid 2–3 kolom, padding horizontal 40px, H1 48px, spasi dioptimalkan |
| Besar (LG) | 1025–1280px | Grid 3 kolom penuh, padding horizontal 40px, H1 54px, lebar maksimal kontainer `1200px` |
| Ekstra Besar (XL) | 1281px+ | Kontainer `1200px` ditengah dengan sidebar, tata letak penuh dengan ruang bernapas |

### Target Sentuh

- **Target Sentuh Minimum:** `48px × 48px` untuk semua elemen interaktif (tombol, tombol ikon, tautan)
- **Tombol Ikon Lingkaran:** Diameter `55px × 55px` (melebihi batas minimum dengan margin keamanan 7px)
- **Tinggi Tombol Minimum:** `48px`; optimal `52–69px` untuk CTA utama yang menonjol
- **Padding Tautan:** Minimal `8px vertikal, 12px horizontal` untuk akurasi sentuhan
- **Jarak Tautan Navigasi:** Celah `32px` antar tautan untuk mencegah klik yang tidak disengaja
- **Tinggi Input Formulir:** Minimal `44px` untuk mobile, disarankan `48px` untuk desktop

### Strategi Penyusutan (Collapsing)

- **Seksi Hero:** Pada breakpoint SM, kurangi padding dari `80px 40px` menjadi `60px 24px`; ukuran judul menyusut dari 54px → 42px
- **Grid Kartu:** Desktop 3 kolom (373px) → Tablet 2 kolom (penyesuaian lebar 400px) → Mobile 1 kolom (lebar penuh dikurangi padding 20px)
- **Navigasi:** Horizontal flex pada Desktop → Menu hamburger pada Tablet/Mobile dengan panel geser keluar
- **Skala Spasi:** Margin vertikal berkurang ~20% pada MD, ~35% pada SM; padding horizontal dibagi dua pada XS (20px, bukan 40px)
- **Ukuran Ikon:** Skalakan ikon secara proporsional — ikon besar (32px) di desktop → 24px di tablet → 20px di mobile
- **Tipografi:** Kurangi ukuran tampilan (H1) ~2px setiap turun satu breakpoint; teks bodi tetap 19.8px (ukuran baca minimum)
- **Lebar Tombol:** Tombol utama berubah dari lebar tetap di LG menjadi responsif `100% max(200px)` di SM/XS

## 9. Panduan Prompt Agen

### Referensi Warna Cepat

- **CTA Utama:** Teal Primary (`#00796B`) — semua tombol utama, tautan aktif, elemen interaktif yang berfokus pada merek
- **CTA Sekunder:** Teal Outline Button — gunakan batas/border `#00796B` dengan latar belakang transparan
- **Teks Judul:** Charcoal (`#212121`) — semua teks H1–H4 untuk kontras dan keterbacaan maksimal
- **Teks Bodi:** Charcoal (`#212121`) — konten paragraf utama ukuran 19.8px
- **Teks Sekunder:** Gray Secondary (`#616161`) — metadata, deskripsi, informasi yang tidak terlalu kritis
- **Latar Belakang Kartu:** White (`#FFFFFF`) — permukaan utama untuk konten yang dikelompokkan
- **Warna Latar Belakang Halus:** Teal Surface (`#E0F2F1`) — seksi fitur, info/call-out terang, latar belakang sekunder
- **Latar Belakang Navigasi:** White (`#FFFFFF`) atau transparan dengan bayangan saat di-scroll
- **Latar Belakang Ikon (Badge):** Teal Light (`#A7CCC7`) — aksen lembut untuk kontainer ikon

### Panduan Iterasi

1. **Semua tombol harus menggunakan border-radius 30px** (kecuali tombol ghost di 0px) dan bayangan tingkat lg `rgba(0, 121, 107, 0.3) 0px 8px 20px 0px` untuk CTA solid utama.

2. **Hierarki tipografi tidak dapat ditawar** — terapkan secara ketat ukuran pada tabel (54px, 39.6px, 25.2px, 18px, 19.8px, 16.2px); penyimpangan apa pun memerlukan persetujuan desain.

3. **Spasi selalu menggunakan unit dasar 8px** — kalikan dari skala yang ditentukan (8, 16, 24, 32, 40, 52, 60, 72, 80px); jangan pernah menggunakan nilai sembarangan seperti 13px atau 45px.

4. **Padding kartu tetap di 50px 40px** untuk konsistensi; spasi elemen internal menggunakan celah 8–16px; celah horizontal antar kartu adalah 24px.

5. **Kontras warna harus memenuhi standar WCAG AA** — Charcoal (#212121) pada Putih (#FFFFFF) adalah pasangan kontras tinggi bawaan; hindari teks abu-abu muda di atas putih tanpa peninjauan.

6. **Semua elemen interaktif (tombol, tautan, input) harus memiliki status hover, active, dan focus** yang ditentukan; status fokus harus menggunakan cincin 3px dengan latar belakang rgba(0, 121, 107, 0.1).

7. **Titik putus (breakpoints) responsif sangat ketat** — ubah tata letak di 481px (SM), 769px (MD), 1025px (LG); uji grid kartu dengan menyusut 3 → 2 → 1 kolom pada ambang batas ini.

8. **Seksi Hero menggunakan gambar latar belakang memenuhi lebar layar (full-bleed)** dengan gradien overlay dari rgba(0, 77, 64, 0.6) ke rgba(0, 77, 64, 0.4) untuk memastikan teks dapat dibaca; pemosisian teks disejajarkan ke kiri-atas dengan padding 80px.

9. **Navigasi tetap lengket (sticky) saat di-scroll** dengan bayangan xl `rgba(0, 0, 0, 0.03) 0px 4px 15px 0px` hanya diterapkan saat di-scroll; logo dan tautan nav mempertahankan ukuran font 28.8px (bold) dan medium (weight 500) secara berurutan.

10. **Input formulir menggunakan border-radius 8px** dengan batas solid 1px `#A7CCC7`; saat fokus, warna batas bergeser ke `#00796B` dengan bayangan cincin 3px; teks placeholder adalah Gray Secondary (`#616161`).
