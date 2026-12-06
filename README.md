# Resto Terpadu - Sistem Manajemen Restoran

Aplikasi berbasis Python (GUI Tkinter dan CLI) untuk manajemen pesanan dan transaksi restoran. Proyek ini mengimplementasikan Object-Oriented Programming (OOP) dan arsitektur modular tanpa dependensi eksternal.

## Cara menjalankan

```bash
python main.py              # aplikasi GUI (Tkinter)
python main.py --cli        # versi terminal
python demo_prediksi.py     # demo riwayat -> prediksi (data sementara)
python -m unittest discover -s tests   # unit test
```

`main.py` menyusun backend (data JSON sesuai hari ini) lalu membuka tampilan; paket `gui/` hanya berisi tampilan.

## Struktur Direktori

* `main.py` : **Inti aplikasi.** Konfigurasi (.env), penyusunan backend, jendela utama GUI (`RestoApp`), dan versi terminal.
* `gui/` : Hanya tampilan Tkinter, satu file per layar: `kasir_view`, `meja_view`, `dapur_view`, `daftar_view`, `bahan_view`, `kas_view`, `laporan_view`, `evaluasi_view`, `pengaturan_view`, plus `dialog` dan `tema`.
* `models/` : Entitas domain (Menu/Makanan/Minuman, Pesanan, Transaksi, Bahan, Supplier, PurchaseOrder, Meja, ShiftKasir).
* `services/` : Logika bisnis (pesanan, pembayaran, kasir, dapur/KDS, meja, bahan baku, menu, kas/shift, laporan, prediksi, evaluasi, notifikasi WhatsApp, penyimpanan JSON).
* `utils/` : Validasi, kalender (penentu jenis hari), rumus prediksi, QRIS dinamis (simulasi), pembuat QR.
* `data/` : Semua file data JSON (lihat di bawah). `tests/` : unit test.

## Fitur (sesuai dokumen, tanpa split bill dan take away)

| Modul | Fitur |
|---|---|
| Kasir & Pemesanan | Pilih meja, pesanan per meja, **modifier/catatan menu** (mis. tanpa pedas), service 5% + pajak 10%, **Live Order Tracking** (Diterima, Dimasak, Siap Diantar), QR meja (simulasi) |
| Dapur (KDS) | Antrean per station (Dapur Utama / Bar), **timer berwarna** (hijau < 5, kuning < 10, merah >= 10 menit), **Smart Prep Grouping** (menu sama dari meja berbeda dimasak sekaligus) |
| Stok & Prediksi | **Resep digital (BOM)**, **Auto-Deduct** stok bahan saat lunas, wastage, stock opname, restock, prediksi kebutuhan bahan besok (pola hari + safety stock 20%), **draft PO otomatis** per supplier, notifikasi WhatsApp ke owner, tombol Pesan ke Supplier |
| Denah Meja | Status Kosong / Terisi / Dimasak / Belum Bayar, **gabung meja**, **pindah meja** |
| Pembayaran & Kas | Tunai, **QRIS dinamis** (nominal terkunci), E-Wallet, Debit; **kas shift**: modal awal, kas masuk/keluar, selisih kas saat tutup shift |
| Laporan Owner | Omzet, **Food Cost (HPP) dan laba kotor**, **Menu Engineering Matrix** (Star/Plowhorse/Puzzle/Dog), **laporan tutup toko** otomatis pukul 22.00 ke WA owner |

Tidak ada: split bill, split payment, dan take away.

## Data JSON (folder `data/`)

| File | Isi |
|---|---|
| `menu.json` | Satu menu untuk semua hari: harga, station, resep (BOM), sisa stok porsi |
| `bahan.json`, `supplier.json` | Bahan baku (sisa stok, harga beli, supplier) dan kontak WhatsApp supplier |
| `meja.json` | Denah meja dan statusnya |
| `hari_ini.json` | Pesanan & transaksi hari berjalan (+ pelacak stok hari itu) |
| `arsip/<tanggal>.json` | Data mentah hari yang sudah lewat (dibuat otomatis) |
| `hari_biasa.json`, `hari_libur.json` | **Riwayat harian untuk prediksi** per jenis hari: penjualan per menu, pemakaian bahan, jam ramai. `hari_libur.json` juga berisi daftar tanggal merah |
| `laporan.json` | **Laporan harian owner**: omzet, HPP, laba kotor, food cost %, metode bayar, menu terlaris |
| `log_stok.json` | Mutasi stok bahan manual (restock, wastage, opname) |
| `purchase_order.json` | Draft dan status PO ke supplier |
| `shift_kasir.json` | Shift kasir, kas masuk/keluar, selisih kas |

**Jenis hari** ditentukan dari tanggal: **Senin-Jumat masuk `hari_biasa.json`; Sabtu, Minggu, atau tanggal merah masuk `hari_libur.json`**. Data format lama (`senin.json` ... `sabtu.json`) otomatis digabung saat aplikasi dibuka. Daftar tanggal merah ada di `hari_libur.json` (isi 2027 mengikuti SKB 3 Menteri; 2026 hanya Natal). Tambahkan tanggal baru di `daftar` untuk tahun berikutnya. Set `cuti_bersama_ikut_holiday` ke `false` bila cuti bersama tidak dianggap hari libur.

**Stok realistis:** stok porsi dan stok bahan adalah sisa nyata dan tidak di-reset tiap hari. Bertambah lewat Tambah Stok / Restock, berkurang karena penjualan (bahan: otomatis dari resep saat lunas), dan bisa dikoreksi dengan Opname. Saat hari berganti, pesanan BARU yang tidak dibayar dibatalkan (stok porsi dikembalikan), denah meja dikosongkan, dan data hari lama diarsipkan.

## Prediksi & evaluasi
Prediksi = rata-rata pemakaian pada hari sejenis (maks 8 hari terakhir) + safety stock 20%. Bila belum ada riwayat jenis hari itu: rata-rata semua hari x pengali (hari libur 1,4). Hari ini tidak dihitung karena belum selesai. Ini statistik sederhana, bukan machine learning; makin banyak riwayat, makin akurat. Pukul 22.00 (atau tombol Evaluasi Tutup Toko) aplikasi menyimpan laporan, mengirim laporan tutup toko ke WA owner, dan bila ada stok kritis membuat draft PO + alert. Owner menekan **Pesan ke Supplier** untuk mengirim PO ke WA supplier.

## Notifikasi WhatsApp
Cara tanpa API berbayar: set `NOTIFIER=pywhatkit` dan `OWNER_WA` di `.env`, `pip install pywhatkit`. Browser default harus sudah login ke web.whatsapp.com, komputer menyala dan layar tidak terkunci. Saat pesan dikirim (+-20 detik) mouse/keyboard dikuasai program. Pesan diantrekan dan dikirim di thread terpisah; hasil `True` hanya berarti masuk antrean, bukan sudah terkirim.

Default `NOTIFIER=mock`: pesan dicetak di terminal. Untuk WhatsApp sungguhan salin `.env.example` ke `.env`, isi `WA_API_URL`, `WA_API_KEY`, `OWNER_WA`, dan set `NOTIFIER=whatsapp`. Payload `WhatsAppService` berformat JSON generik; sesuaikan dengan provider yang dipakai. `PredictorService` hanya bergantung pada `INotificationService`, jadi simulasi dan WhatsApp asli bisa ditukar tanpa mengubah kode lain (lihat `demo_coupling.py`).

## Catatan
- QRIS dinamis adalah simulasi (payload EMV + CRC16); produksi butuh payment gateway berlisensi.
- Pemesanan QR real-time dari banyak HP butuh server web; di sini satu meja memakai satu keranjang.
- Pesanan yang belum lunas dan data lain tersimpan otomatis di `data/` setiap ada perubahan.
- Aplikasi harus dibuka ulang setelah lewat tengah malam agar pergantian hari terdeteksi.
