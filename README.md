# Pelayanan — Data Parkiran Mataram

## Masalah yang Diselesaikan

Melihat pola jam keluar kendaraan dari data parkiran Mataram (`Data/dataset_parkiran_mataram.csv`, 1.860 baris, 4–11 November 2026) per hari dan interval 15 menit.

## Cara Menjalankan

```bash
pip install pandas seaborn matplotlib jupyter
jupyter notebook m.ipynb
```

Sebelum menjalankan, ganti path absolut Windows di sel pembacaan data menjadi path relatif `Data/dataset_parkiran_mataram.csv`.

## Contoh Output

Jumlah kendaraan keluar per hari: Rabu 654, Kamis 390, Senin 382, Selasa 334, Jumat 100. Jam keluar umumnya 12.32–17.00, kecuali Jumat yang hanya tercatat 14.18–15.08.

![Visualisasi parkiran Mataram](visualisasi_parkiran_mataram.png)

## Keputusan Teknis

- pandas untuk agregasi jumlah kendaraan per tanggal, hari, dan `interval_15mnt`.
- Tanggal dan jam keluar digabung menjadi `datetime` untuk pengurutan dan plotting.
- Visualisasi per hari memakai matplotlib/seaborn dalam satu figure berisi 5 panel.

## Batasan

- Notebook membaca data dari path absolut `C:\Users\Haidar\...`, jadi tidak langsung jalan di komputer lain.
- Data hanya 6 hari dari satu lokasi, dan Jumat hanya 100 baris dengan rentang jam sempit, sehingga perbandingan antarhari belum setara.
- Hanya ada jam keluar; tanpa jam masuk, durasi parkir dan okupansi tidak bisa dihitung. File `visualisasi_parkiran_mataram.png` juga tidak dihasilkan oleh sel `savefig` di notebook.

## Issue Berikutnya

1. Ganti path absolut menjadi path relatif, tambahkan `requirements.txt` dan sel `savefig` untuk gambar output.
2. Tambahkan tabel jam puncak per hari berdasarkan `interval_15mnt`.
3. Lengkapi data beberapa minggu penuh dan kolom jam masuk agar durasi serta okupansi bisa dianalisis.
