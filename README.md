# Laporan Praktikum — Analisis Performa Penjualan E-commerce

# 1. Business Question
Pertanyaan bisnis yang ingin dijawab dalam praktikum:
Bagaimana tren penjualan bulanan sepanjang tahun 2023?
Apakah ada bulan dengan lonjakan atau penurunan signifikan?
Siapa pelanggan terbaik kita?
Pelanggan mana yang paling sering, paling baru, dan paling banyak berbelanja?
Faktor apa yang paling memengaruhi total penjualan?
Apakah anggaran iklan (Ad_Budget) atau harga satuan (Price_Per_Unit) yang lebih berperan?
Produk mana yang memiliki stok tinggi tapi penjualan rendah?
(ilustrasi konsep menggunakan data dummy)
Apakah pemberian diskon besar (>20%) terbukti meningkatkan penjualan?
(ilustrasi konsep menggunakan data dummy)


# 2. Data Wrangling
Dataset Awal
KolomTipeKeteranganOrder_IDintID unik pesananCustomerIDintID pelangganOrder_DatestrTanggal pesananProduct_CategorystrKategori produk (5 kategori)QuantityintJumlah unit dibeliPrice_Per_UnitfloatHarga per unit (Rp)Ad_BudgetfloatAnggaran iklan (Rp)Total_SalesfloatTotal penjualan (Rp)
Proses Pembersihan
Shape awal  : (150, 8)
Shape bersih: (143, 8)
Langkah yang dilakukan:
Filter harga tidak valid — baris dengan Price_Per_Unit <= 0 dihapus (tidak ada yang ditemukan di dataset ini)
Hapus nilai kosong — ditemukan 7 baris null pada kolom Total_Sales, seluruhnya dihapus
Konversi tipe data — kolom Order_Date dikonversi dari string ke tipe datetime agar bisa diolah secara temporal
Dataset tidak memiliki kolom Region, Inventory, dan Discount_Percentage. Tugas yang memerlukan kolom tersebut menggunakan data dummy yang dibuat eksplisit di dalam kode.

# 3. Insights
Tren Penjualan Bulanan
![Tren Penjualan Bulanan](images/tren_bulanan.png)
BulanTotal PenjualanJanuari 2023Rp 19.910.000Februari 2023Rp 39.524.000Maret 2023Rp 24.003.000April 2023Rp 45.084.000Mei 2023Rp 50.372.000Juni 2023Rp 44.580.000Juli 2023Rp 21.909.000Agustus 2023Rp 83.500.000 ⬆️ tertinggiSeptember 2023Rp 42.062.000Oktober 2023Rp 23.454.000November 2023Rp 34.654.000Desember 2023Rp 29.025.000
Penjualan mencapai puncak tertinggi di bulan Agustus 2023 dengan total Rp 83,5 juta — hampir dua kali lipat bulan sebelumnya. Penjualan terendah terjadi di Januari 2023. Pola ini menunjukkan adanya musim atau event tertentu yang mendorong lonjakan di pertengahan tahun.

Heatmap Korelasi Antar Variabel
![Heatmap Korelasi](images/heatmap_korelasi.png)
VariabelTotal_SalesAd_BudgetPrice_Per_UnitTotal_Sales1.000.050.69Ad_Budget0.051.00-0.03Price_Per_Unit0.69-0.031.00
Price_Per_Unit memiliki korelasi kuat terhadap Total_Sales (r = 0.69), artinya semakin tinggi harga produk, semakin besar total penjualan. Sebaliknya, Ad_Budget hampir tidak berkorelasi (r = 0.05), menunjukkan bahwa pengeluaran iklan tidak otomatis meningkatkan penjualan dalam dataset ini.

Penjualan per Kategori Produk
![Penjualan Kategori](images/penjualan_kategori.png)
KategoriTotal PenjualanHome DecorRp 69.340.000GadgetRp 70.523.000FashionRp 96.550.000BooksRp 107.569.000ElectronicsRp 114.095.000 
Electronics menjadi kategori dengan total penjualan tertinggi, sementara Home Decor menjadi yang terendah.

Segmentasi Pelanggan — RFM Analysis
Analisis RFM (Recency, Frequency, Monetary) dilakukan menggunakan data asli dengan snapshot date 27 Desember 2023.
CustomerIDRecencyFrequencyMonetaryRFM Group5001213 hari4 orderRp 8.562.000143500277 hari3 orderRp 6.931.000333500815 hari6 orderRp 22.350.000555 ⭐500912 hari5 orderRp 9.334.000553
CustomerID 5008 memiliki skor RFM sempurna (555) — paling baru bertransaksi, paling sering belanja, dan total pengeluaran tertinggi. Ini adalah pelanggan paling bernilai (best customer).

Profit Margin per Wilayah (Data Dummy)
![Profit Margin Wilayah](images/profit_margin_wilayah.png)
Tiga wilayah dengan profit margin terendah adalah Papua (5.1%), Kalimantan (7.2%), dan Sumatera (9.8%) — ketiganya berada di bawah 10%. Wilayah dengan margin tertinggi adalah Jakarta (22.1%) dan Bali (20.4%).

Pengaruh Diskon terhadap Penjualan (Data Dummy)
![Pengaruh Diskon](images/pengaruh_diskon.png)
H₀ : Tidak ada perbedaan rata-rata penjualan antara diskon >20% dan ≤20%
H₁ : Diskon >20% menghasilkan penjualan lebih tinggi

Hasil uji t-test:
P-value > 0.05 → TIDAK SIGNIFIKAN
Dari uji hipotesis, pemberian diskon besar tidak terbukti secara statistik meningkatkan penjualan.

📉 Scatter Plot: Stok Tinggi vs Penjualan Rendah (Data Dummy)
![Scatter Stok vs Penjualan](images/scatter_stok_penjualan.png)
Produk yang masuk kategori bermasalah (stok > 250 unit tapi terjual < 50 unit):
ProdukStokTerjualElectronics50030Sports45025Automotive41020Home Decor30040

# 4. Recommendation
Berdasarkan seluruh analisis di atas, berikut rekomendasi yang dapat diberikan kepada perusahaan:
1. Manfaatkan momen puncak penjualan di pertengahan tahun
    Agustus mencatat penjualan tertinggi. Perusahaan sebaiknya menyiapkan stok lebih awal dan menjalankan kampanye promosi menjelang bulan Juli–Agustus untuk memaksimalkan momentum ini.
2. Fokus pada strategi penetapan harga, bukan hanya iklan
    Price_Per_Unit jauh lebih berpengaruh terhadap penjualan dibanding Ad_Budget (r = 0.69 vs 0.05). Perusahaan perlu mengevaluasi ulang efektivitas anggaran iklan dan mempertimbangkan strategi pricing yang lebih optimal.
3. Prioritaskan pelanggan dengan skor RFM tinggi
    Pelanggan seperti CustomerID 5008 (RFM: 555) adalah aset berharga. Berikan program loyalitas, early access produk baru, atau penawaran eksklusif untuk mempertahankan mereka.
4. Dorong penjualan kategori Electronics dan Books
    Kedua kategori ini memiliki total penjualan tertinggi. Fokuskan kampanye marketing dan kelengkapan stok pada dua kategori ini.
5. Evaluasi wilayah dengan profit margin rendah
    Papua, Kalimantan, dan Sumatera perlu dikaji lebih lanjut — apakah disebabkan biaya logistik tinggi, harga jual yang kurang kompetitif, atau volume penjualan yang rendah.
6. Tinjau ulang kebijakan diskon
    Uji hipotesis menunjukkan diskon besar tidak terbukti signifikan meningkatkan penjualan. Diskon sebaiknya ditargetkan secara spesifik (misal: hanya untuk pelanggan dengan Recency rendah) daripada diberikan secara luas. 