# Logbook ISO

Webapp sederhana untuk pencatatan operasional & kepatuhan ISO:

- **Dashboard** – ringkasan logbook hari ini, action open & lewat target, kepatuhan planned job, downtime unplanned job, temuan audit open.
- **Logbook** – catatan harian per shift (area, petugas, kegiatan, kondisi, serah terima).
- **Action Log** – tindakan perbaikan/tindak lanjut dengan PIC, target, prioritas, status, verifikasi efektivitas.
- **Planned Job / Unplanned Job** – pekerjaan terjadwal & breakdown, termasuk durasi/downtime dan penyebab.
- **Audit ISO** – jadwal & hasil audit (ISO 9001, 14001, 45001, 27001, 50001, 22000, IMS).
- **Temuan Audit** – Major NC / Minor NC / Observasi / OFI per klausul, dengan bukti & akar masalah.

Temuan audit, job, dan logbook abnormal bisa langsung dijadikan action item (tombol **→ Action**).
Setiap modul punya pencarian, filter, sort, export CSV, dan cetak.

## Menjalankan

Tidak perlu build. Buka `index.html` di browser, atau jalankan server lokal:

```bash
python3 -m http.server 8765
```

lalu buka http://localhost:8765.

## Penyimpanan data

Saat ini data disimpan di `localStorage` browser (per perangkat/browser).
Gunakan **Backup data (JSON)** dan **Restore data** untuk memindahkan atau mengamankan data.
File backup sengaja di-ignore oleh git agar data operasional tidak ikut ter-commit.

## Struktur

```
index.html   # seluruh aplikasi (HTML + CSS + JS, tanpa dependensi)
```

## Roadmap ide

- [ ] Database bersama (Supabase/Firebase/Google Sheets) agar bisa dipakai satu tim
- [ ] Login & role (operator, supervisor, auditor)
- [ ] Riwayat perubahan (audit trail) per record
- [ ] Lampiran foto/dokumen bukti
- [ ] Notifikasi action yang mendekati/lewat target
