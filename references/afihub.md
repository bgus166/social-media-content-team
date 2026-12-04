# AfiHub: brief awal untuk konten sosial media

**Status:** Draf kerja berdasarkan project lokal `afi` dan arahan pemilik, diperbarui 13 November 2026. Materi project menunjukkan positioning dan kemampuan yang dijelaskan di website, tetapi belum membuktikan semua fitur sudah tersedia, harga berlaku, atau hasil pelanggan sudah disetujui. Gunakan informasi terbaru yang dikonfirmasi pemilik atau tim produk. Brief ini hanya untuk AfiHub.

## Produk dan konteks bisnis

- Project menggambarkan AfiHub sebagai platform pelacakan afiliasi dan pembayaran komisi yang dikembangkan dalam ekosistem Afilabs. Afilabs diposisikan sebagai mitra pertumbuhan untuk brand D2C Indonesia. Sumber: [AboutVisuals.tsx](/Users/bgst/afi/app/about/AboutVisuals.tsx:115) dan [site.ts](/Users/bgst/afi/lib/site.ts:6).
- Untuk website D2C milik brand, project menjelaskan pelacakan yang menghubungkan referral kreator dengan klik, konversi, komisi, dan status payout. Pelacakan server-side juga disebutkan. Sumber: [affiliate-data.ts](/Users/bgst/afi/app/solutions/for-affiliate-brands/affiliate-data.ts:9) dan [d2c-data.ts](/Users/bgst/afi/app/solutions/for-d2c-brands/d2c-data.ts:22).
- Masalah yang diangkat: jaringan kreator bertambah, sementara tracking, perhitungan komisi, koordinasi, dan payout makin sulit dikelola secara manual. Sumber: [halaman solusi affiliate-led brands](/Users/bgst/afi/app/solutions/for-affiliate-brands/page.tsx:47).
- AfiCreator, AfiInsight, AfiAssist, dan AfiFlow adalah layanan terpisah dalam ekosistem Afilabs. Jangan menganggap fitur layanan tersebut otomatis menjadi fitur AfiHub; pastikan integrasi dan ketersediaannya sebelum membuat klaim publik.

## Audiens dan tujuan konten

- **Dikonfirmasi pemilik:** Instagram AfiHub ingin menjangkau brand dan afiliator. Kontennya lebih banyak ditujukan kepada brand; tujuan bisnis yang lebih penting adalah mendapatkan brand yang mau menggunakan AfiHub. Jangan menetapkan persentase pembagian konten tanpa arahan atau bukti yang memadai.
- **Audiens prioritas:** calon pengguna dari kalangan brand. Website menyebut segmen brand D2C, marketplace sellers, dan affiliate-led brands. Founder serta penanggung jawab afiliasi, marketing, dan operasional adalah kemungkinan pembaca, bukan persona pembeli yang sudah dipastikan. Sumber: [site.ts](/Users/bgst/afi/lib/site.ts:37).
- **Audiens kedua:** afiliator dan kreator. Siapkan juga konten yang menjawab kebutuhan dan pertanyaan mereka, sambil menjaga fokus bisnis pada akuisisi brand. Belum dipastikan apakah rekrutmen afiliator merupakan sasaran bisnis tersendiri.
- Ketika merancang kalender atau konten, jelaskan siapa audiens setiap ide dan tujuan yang dilayaninya. Ide awal untuk brand: edukasi pengelolaan program afiliasi, hambatan koordinasi, serta cara kerja referral dan komisi. Ide awal untuk afiliator: penjelasan alur kerja sama, tracking, dan payout. Ini hipotesis konten, bukan temuan riset audiens, fitur yang sudah dipastikan, atau janji hasil.
- Ukur tujuan akuisisi brand melalui data yang benar-benar tersedia, misalnya pertanyaan masuk dari calon brand, permintaan demo, atau pendaftaran bila jalurnya sudah ada. Jangan menganggap followers atau likes sebagai pelanggan, dan jangan mengarang angka atau target.

## Kanal, bahasa, dan identitas

- **Dikonfirmasi pemilik:** akun sosial media AfiHub belum ada; Instagram direncanakan sebagai kanal awal. Belum ada username, data performa akun, atau akses akun yang diberikan.
- **Dikonfirmasi pemilik:** hasil kerja untuk tim diinginkan dalam bentuk Google Sheets yang bisa diedit bersama. Setiap konten visual perlu prompt untuk menghasilkan gambar, dikaitkan dengan konten atau slide yang sesuai. Prompt bukan gambar yang sudah dibuat.
- **Arahan pemilik:** gunakan [DESIGN.md project afi](/Users/bgst/afi/DESIGN.md) sebagai dasar desain, warna, dan bahasa konten AfiHub. Dokumen sumber berfokus pada website; adaptasikan prinsipnya untuk format Instagram, bukan menyalin ukuran atau tata letak website. Pakai versi sumber terbaru jika dapat diakses dan ikuti arahan pemilik yang lebih baru.
- **Arah visual:** editorial yang terang dan rapi, tipografi yang jelas, ruang kosong, garis tipis, dan aksen biru yang punya fungsi. Gunakan ilustrasi, alur atau visual produk yang relevan untuk menjelaskan isi; variasikan komposisi sesuai kebutuhan konten dan jaga keterbacaan di ponsel. Jangan membuat tangkapan layar produk, logo, data, atau hasil pelanggan palsu.
- **Warna acuan:** biru utama `#1E3A8A`, latar terang `#FCFCFA`, teks `#111312`, teks pendukung `#687170`, biru lembut `#E9EDFF`, permukaan lembut `#F5F7FB`, dan putih `#FFFFFF`. Gunakan biru sebagai aksen dengan dasar netral, serta pastikan kontras memadai.
- **Tipografi acuan:** Raleway untuk judul, Onest untuk isi, dan IBM Plex Mono untuk label atau angka seperlunya. Atur ukuran sesuai kebutuhan konten sosial. Untuk prompt visual, bila teks akan ditambahkan dalam proses desain, jelaskan overlay dan font secara terpisah dari gambar.
- **Bahasa dan suara — interpretasi awal:** `DESIGN.md` terutama mengatur visual, jadi arah bahasa disarikan juga dari copy halaman AFI: Bahasa Indonesia yang jelas, ringkas, profesional, dan dekat dengan konteks bisnis; sapaan `kamu`; istilah seperti referral, tracking, komisi, dan payout digunakan seperlunya dengan penjelasan bila membantu. Jelaskan masalah dan langkah nyata tanpa jargon berlebihan atau klaim hasil yang belum terbukti. Sumber: [halaman solusi affiliate-led brands](/Users/bgst/afi/app/solutions/for-affiliate-brands/page.tsx:47). Sesuaikan lagi jika pemilik memberi contoh atau arahan suara yang lebih spesifik.
- Footer website punya ikon LinkedIn, Instagram, dan X, tetapi tautannya masih mengarah ke beranda platform; itu bukan bukti akun AfiHub. Penyebutan TikTok dan Instagram pada AfiCreator menjelaskan format konten layanannya, bukan akun AfiHub. Sumber: [Footer.tsx](/Users/bgst/afi/components/layout/Footer.tsx:51).

## Hal yang masih perlu dipastikan

Tanyakan yang relevan dengan tugas: segmen brand yang diprioritaskan, fitur dan integrasi AfiHub yang sudah tersedia, tahap peluncuran, harga, jalur calon brand untuk menghubungi atau mendaftar, logo dan bahan visual produk, kapasitas produksi konten, serta penyesuaian suara bila diperlukan.

Project memuat data dashboard ilustrasi dan beberapa kartu studi kasus yang ditandai draf. Perlakukan seluruh angka hasil, testimoni, dan klaim performa sebagai belum terverifikasi sampai pemilik memberi bukti dan izin penggunaan. Jangan mengarang performa Instagram, pelanggan, atau hasil kampanye.

Saat brief ini dipakai lagi, prioritaskan instruksi pemilik dan bahan produk yang lebih baru; perbarui pemahaman secara hati-hati jika ada perubahan.
