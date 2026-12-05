# Panduan Kontribusi 🤝

Terima kasih sudah mau berkontribusi di **Kitab Telegram (Infra Nol Rupiah)**! Repo ini dikurasi untuk membantu developer Indonesia menemukan *library*, *bot framework*, Mini Apps, perkakas notifikasi, dan infrastruktur Telegram *open-source* terbaik.

## Cara Menambahkan Tools/Template

1. **Fork** repositori ini.
2. Tambahkan entri Anda ke kategori yang sesuai di `README.md` dalam format tabel:
   ```markdown
   | [owner/repo](https://github.com/owner/repo) ![](https://img.shields.io/github/stars/owner/repo?style=flat&label=%E2%98%85&color=229ED9) | Deskripsi singkat berbahasa Indonesia. |
   ```
   Untuk repositori di luar GitHub (misalnya Codeberg), gunakan tautan langsung tanpa badge bintang GitHub:
   ```markdown
   | [owner/repo](https://codeberg.org/owner/repo) *(Codeberg)* | Deskripsi singkat berbahasa Indonesia. |
   ```
3. Sinkronkan entri tersebut ke [CATALOG_AUDIT.md](CATALOG_AUDIT.md) (atau catat pada deskripsi PR agar diperbarui maintainer saat review; workflow CI akan memverifikasi kesesuaian katalog).
4. Pastikan proyek memenuhi **Kriteria Kurasi & Keamanan**:
   - **Open-source:** memiliki kode sumber terbuka dan lisensi yang jelas (bukan promosi bot *closed-source* atau layanan komersial berbayar).
   - **Aktif dirawat:** tidak berstatus `Archived` dan tidak bergantung pada endpoint resmi yang sudah ditutup (seperti upload anonim Telegraph).
   - **Aman & patuh aturan:** tidak memaparkan `BOT_TOKEN` di URL publik/klien serta mematuhi Telegram Bot API Terms (tanpa spam atau *userbot abuse*).
   - **Relevan:** membantu developer/solopreneur Indonesia membangun backend, automasi, Mini Apps, atau notifikasi bermodal Rp 0.
5. Buat **Pull Request** dengan judul jelas, contoh: `add: [owner/repo] ke kategori Bot Framework`.

## Aturan Deskripsi
- Gunakan Bahasa Indonesia yang jelas, ringkas, dan faktual berdasarkan README upstream.
- Jelaskan **manfaat**-nya, bukan sekadar menyalin judul repo.
- Cantumkan catatan penting bila ada (misalnya: butuh database eksternal, sifatnya eksperimental, atau hanya untuk aset non-kritis).

Terima kasih! 🚀
