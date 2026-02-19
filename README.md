# SI-CAPEK (Sistem Informasi Catatan Pelaksanaan Kegiatan)

SI-CAPEK adalah aplikasi manajemen kinerja pegawai berbasis **Google Apps Script** yang terintegrasi dengan Google Sheets, Drive, dan Calendar. Aplikasi ini dirancang untuk Puskesmas IV Denpasar Selatan guna memantau logbook kegiatan, pengajuan cuti, dan lembur secara real-time.

## ✨ Fitur Utama
- **Input RPK (Rencana Pelaksanaan Kegiatan):** Terintegrasi otomatis ke Google Calendar.
- **Logbook Digital:** Pelaporan kegiatan harian disertai unggah foto dokumentasi ke Google Drive.
- **Manajemen Cuti & Sakit:** Pengajuan mandiri oleh pegawai dengan sistem approval admin.
- **Automated Document Generation:** Generate surat cuti otomatis dalam format PDF.
- **Rekapitulasi:** Export laporan bulanan ke format Excel atau Cetak langsung.

## 🛠️ Teknologi yang Digunakan
- **Frontend:** HTML5, CSS3, Bootstrap 5, FontAwesome.
- **Backend:** Google Apps Script (JavaScript V8 Engine).
- **Database:** Google Sheets API.
- **Storage:** Google Drive API.
- **Integrasi:** Google Calendar API.

## 📸 Tampilan Aplikasi
[Tambahkan screenshot aplikasi di sini]

## 🚀 Instalasi
1. Salin kode `Code.gs` dan `index.html` ke proyek Apps Script baru Anda.
2. Buat Spreadsheet dengan nama sheet sesuai konfigurasi: `DB_USER`, `DB_LOGBOOK`, `DB_CUTI`, `DB_JATAH`, dll.
3. Sesuaikan `SPREADSHEET_URL`, `FOLDER_FOTO_ID`, dan `CAL_ID` pada file `Code.gs`.
4. Deploy sebagai Web App.
