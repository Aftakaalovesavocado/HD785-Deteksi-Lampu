# Inspeksi lampu depan Komatsu HD785

Prototipe ini membantu pemeriksa mencatat lampu mana yang **teramati menyala**, **teramati padam**, atau **belum bisa dinilai** dari video atau kamera. Lampu yang tertutup atau keluar dari gambar tidak otomatis dicatat sebagai padam.

## Dari gambar ke rekap inspeksi

1. Detektor visual mengenali dua kelas: `Light on` dan `light off`. Nama fungsi lampu bukan prediksi model.
2. Dashboard mengaitkan pengamatan dengan posisi pada peta acuan. Untuk susunan lain, pemeriksa dapat menandai titik secara manual.
3. Pada jalur peta acuan, rekap membedakan keadaan saat ini dari bukti sesi: lampu yang pernah teramati menyala tidak berarti masih menyala. Untuk lampu sein dan hazard, sistem mencari pengulangan nyala–padam pada posisi yang sama.

**Batas penggunaan:** hasilnya adalah catatan visual, bukan diagnosis kerusakan rangkaian listrik atau keputusan kelaikan unit. Tidak ada klaim akurasi lapangan dalam portofolio ini.

## Cakupan publikasi

Repositori ini mendokumentasikan proyek, bukan paket instalasi. Kode aplikasi, bobot model, dataset, foto dan video lapangan, konfigurasi jaringan, serta dokumen internal tidak disertakan.

## Hak penggunaan

Dokumentasi orisinal ini dipublikasikan oleh Aftakaalovesavocado untuk ditinjau sebagai portofolio, tanpa lisensi open-source. Untuk penggunaan ulang di luar yang diizinkan hukum atau ketentuan GitHub, mintalah izin terlebih dahulu. Nama produk dan merek tetap milik pemiliknya masing-masing.
