# MMDTube
1. Buat API key **YouTube Data API v3** di Google Cloud Console.
2. Isi `channels.txt`.
3. Upload semua ke repo GitHub baru. Settings > Secrets and variables > Actions: tambah `YT_API_KEY`.
4. Settings > Pages > Source: **GitHub Actions**, lalu jalankan workflow `build`.

**Kategori/tag**: edit `taxonomy.json` (tambah atau hapus). `credit` membaca baris seperti `Motion: nama` di deskripsi.

**Koreksi manual** (`overrides.json`), untuk watermark dan wallpaperable:
`{"VIDEO_ID": {"watermark": ["Non watermark"], "wallpaper": ["Wallpaperable"]}}`

Data diambil ulang penuh tiap minggu. Video berbatas usia atau tidak bisa di-embed dilewati.
