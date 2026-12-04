|       Elemen        |                 LAB-UC03 — Ajukan peminjaman                  |
|---------------------|---------------------------------------------------------------|
|       Tujuan        |       Menghasilkan pengajuan peminjaman yang tersimpan        |
|     Aktor_utama     |                           Mahasiswa                           |
|  Sumber_kebutuhan   |                      LAB-R03 dan LAB-R04                      |
|       Pemicu        |         Mahasiswa memilih fungsi pengajuan peminjaman         |
|      Prasyarat      |    Mahasiswa telah terautentikasi; data peralatan tersedia    |
|Pascakondisi_berhasil|Pengajuan tersimpan dengan nomor dan status Menunggu keputusan |
| Pascakondisi_gagal  |       Tidak ada pengajuan baru yang berhasil tersimpan        |
|       Include       |                LAB-UC04 — Periksa ketersediaan                |
|   Extensionpoint    |           Bukti pengajuan tersedia, pada langkah 6            |
|       Extend        |            LAB-UC05 jika [mahasiswa memilih cetak]            |

Alur Utama:
|Langkah|             Tindakan_mahasiswa             |                     Respons_sistem                     |
|-------|--------------------------------------------|--------------------------------------------------------|
|   1   |             Membuka_pengajuan              |                  Menampilkan formulir                  |
|   2   |Memilih_alat,jumlah,rentang_waktu,dan_tujuan|                    Menampung isian                     |
|   3   |             Mengirim_pengajuan             |               Memeriksa kelengkapan data               |
|   4   |                     —                      |                  Menjalankan LAB-UC04                  |
|   5   |                     —                      |Jika tersedia, menyimpan pengajuan dan memberikan nomor |
|   6   |             Melihat_konfirmasi             | Menampilkan nomor dan status; mencapai extension point |
|   7   |            Mengakhiri_pengajuan            |                Menutup proses pengajuan                |
