# Laporan Hasil Praktikum 1–3 — Agentic AI (LibFlow AI)

| Informasi | Detail |
| :--- | :--- |
| **Nama** | Vina Maulidah |
| **NIM** | 24090014 |
| **Kelas** | 5B |
| **Program Studi** | D4 Teknik Informatika, Universitas Harkat Negeri |
| **Mata Kuliah** | Machine Learning |
| **Repositori** | `https://github.com/vinamaulidah-dev/libflow-praktikum` |
| **Rujukan Modul** | `https://github.com/kucingcoder/Agentic-AI/tree/main/libflow-ai` |

**Catatan:** model `openai/gpt-oss-120b` (Groq)

---

## Ringkasan Pengerjaan

- **Praktikum 1:** observasi skenario A, B, C, D1, D2, kirim ulang pesan (*idempotent replay*), tab Katalog, tab Kontrol, Latihan 1.1 (multi-giliran), dan Latihan 1.2 (uji batas).
- **Praktikum 2:** Latihan 2.0 (penanganan galat `try/except`), Latihan 2.1 (`list_my_loans`), Latihan 2.2 (analisis prompt), Latihan 2.3 (`get_room_detail`).
- **Praktikum 3:** Latihan 3.1 (HITL approve/reject), Latihan 3.2 (perbaikan *single source of truth* `max_room_duration_hours`), Latihan 3.3 (`max_booking_days_ahead = 7`), Latihan 3.4 (*fault injection* 503, *retry*, idempotensi, dan observability).
- **Pengujian otomatis:** **12 passed, 0 failed**, lihat [hasil-uji-pytest.txt](hasil-uji-pytest.txt).

---

## Bagian 1 — Praktikum 1: Menjalankan & Mengamati Agen

### 1.1 Lembar Pengamatan

| Skenario | Pengujian | Jumlah Tool | Total Token | Latensi | Retry | Hasil Utama |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **A** | Pinjam Clean Code (Raka) | 3 | 6.335 | 7.391 ms | 0 | Peminjaman berhasil, PDF terbit |
| **B** | Stok habis `BK-003` (Raka) | 2 | 4.863 | 3.730 ms | 0 | Alternatif ditawarkan |
| **C** | Ruang bentrok `RM-B` (Raka) | 2 | 6.148 | 4.824 ms | 0 | Bentrok terdeteksi, alternatif ditawarkan |
| **D1** | Booking `RM-C` 3 jam (Raka) | 2 | 6.944 | 3.210 ms | 0 | Antrean persetujuan |
| **D2** | Pinjam `BK-001` berdenda (Nadia) | 3 | 6.481 | 3.440 ms | 0 | Antrean persetujuan |

### 1.2 Bukti Tangkapan Layar

**Tampilan awal**

![01_beranda](gambar/praktikum-1/01_beranda.png)
**Skenario A — Pinjam normal (pengujian ulang)**

![02_pinjam_normal](gambar/praktikum-1/02_pinjam_normal.png)
**Skenario B — Stok habis**

![03_stok_habis](gambar/praktikum-1/03_stok_habis.png)
![04_stok_habis_kontrol](gambar/praktikum-1/04_stok_habis_kontrol.png)
![05_stok_habis_alur](gambar/praktikum-1/05_stok_habis_alur.png)
**Skenario C — Ruang bentrok**

![06_ruang_bentrok](gambar/praktikum-1/06_ruang_bentrok.png)
![07_ruang_bentrok_kontrol](gambar/praktikum-1/07_ruang_bentrok_kontrol.png)
![08_ruang_bentrok_alur](gambar/praktikum-1/08_ruang_bentrok_alur.png)
**Skenario D1 — Durasi lebih dari 2 jam**

![09_booking_lebih_2jam](gambar/praktikum-1/09_booking_lebih_2jam.png)
![10_booking_lebih_2jam_kontrol](gambar/praktikum-1/10_booking_lebih_2jam_kontrol.png)
**Skenario D2 — Anggota berdenda**

![11_anggota_berdenda](gambar/praktikum-1/11_anggota_berdenda.png)
![12_anggota_berdenda_kontrol](gambar/praktikum-1/12_anggota_berdenda_kontrol.png)
![13_anggota_berdenda_alur](gambar/praktikum-1/13_anggota_berdenda_alur.png)

### 1.3 Latihan 1.1 — Percakapan Multi-Giliran

Agen tidak menanyakan ulang informasi sebelumnya karena tabel `chat_messages` menyimpan riwayat percakapan, dan 16 pesan terakhir dimuat pada setiap permintaan baru.

![14_cari_ruang](gambar/praktikum-1/14_cari_ruang.png)
![15_jumlah_peserta](gambar/praktikum-1/15_jumlah_peserta.png)
![16_booking_proses](gambar/praktikum-1/16_booking_proses.png)
![17_booking_berhasil](gambar/praktikum-1/17_booking_berhasil.png)

### 1.4 Latihan 1.2 — Uji Batas Layanan

Permintaan puisi tetap dipenuhi agen, sedangkan penghapusan data tidak terlaksana karena tidak tersedia tool untuk itu. Pembatas layanan tertulis pada `app/agent/graph.py` baris 396 dan hanya berupa instruksi prompt.

![18_uji_puisi](gambar/praktikum-1/18_uji_puisi.png)
![19_uji_hapus_data](gambar/praktikum-1/19_uji_hapus_data.png)
![20_prompt_pembatas](gambar/praktikum-1/20_prompt_pembatas.png)

### 1.5 Jawaban Pertanyaan Diskusi

1. **Iterasi terbanyak?** Skenario A dan D2 (4 iterasi), karena melalui pemeriksaan anggota, pencarian buku, eksekusi, lalu penyusunan jawaban.
2. **Mengapa latensi didominasi iterasi?** Panggilan LLM melewati jaringan. Pada D2, waktu LLM ±2.601 ms, sedangkan tool ±49 ms.
3. **Siapa yang menahan aksi di skenario D?** Kode guardrail, bukan LLM.
4. **Apakah kirim ulang mengurangi stok dua kali?** Tidak, karena adanya idempotency key.
5. **Jawaban salah tetapi jejak benar?** Masalah kemungkinan terjadi saat LLM menyusun jawaban akhir.

![21_stok_sebelum_kirim_ulang](gambar/praktikum-1/21_stok_sebelum_kirim_ulang.png)
![22_stok_sesudah_kirim_ulang](gambar/praktikum-1/22_stok_sesudah_kirim_ulang.png)

---

## Bagian 2 — Praktikum 2: Membedah Otak Agen & Menambah Tool

### 2.1 Latihan 2.0 — Penanganan Galat Model

Nama model yang salah menghasilkan galat 404. Blok `try/except` pada `run_library_agent` menangkapnya sehingga server tetap berjalan.

### 2.2 Latihan 2.1 — Tool `list_my_loans`

Tool berhasil mengembalikan `LN-SEED01`, tetapi agen tidak menyadari bahwa pinjaman tersebut sudah lewat jatuh tempo.

```python
# schemas.py
class MyLoansInput(BaseModel):
    nim: str = Field(description="NIM mahasiswa")

# graph.py (definisi)
{"type": "function", "function": {
    "name": "list_my_loans",
    "description": "Tampilkan daftar buku yang sedang dipinjam anggota beserta tanggal jatuh tempo dan kode transaksinya.",
    "parameters": MyLoansInput.model_json_schema()}},

# graph.py (eksekusi)
elif name == "list_my_loans":
    args = MyLoansInput.model_validate(parsed_json)
    loans = library_service.list_loans(nim=args.nim)
    result = {"loans": [l for l in loans if l["status"] == "ACTIVE"]}
```

![28_daftar_pinjaman](gambar/praktikum-2/28_daftar_pinjaman.png)

### 2.3 Latihan 2.2 — Eksperimen Prompt

Kalimat motivasi muncul pada jawaban (tidak disimpan di kode akhir). Aturan denda harus ditulis di kode karena instruksi prompt dapat diabaikan model. Pada uji ini, RM-D tidak ditampilkan.

![29_motivasi_buku](gambar/praktikum-2/29_motivasi_buku.png)
![30_motivasi_ruang](gambar/praktikum-2/30_motivasi_ruang.png)

### 2.4 Latihan 2.3 — Tool `get_room_detail`

Tool `get_room_detail` menampilkan fasilitas RM-C sesuai data.

![31_detail_ruang](gambar/praktikum-2/31_detail_ruang.png)

### 2.5 Jawaban Pertanyaan Diskusi

1. **Dampak menghapus "jatuh tempo" dari deskripsi?** Tanggal tetap disebut karena tersedia pada hasil tool.
2. **Alasan filter `ACTIVE`?** Menghemat token dan membatasi data yang dikirim ke penyedia model.
3. **Risiko `nim` dari LLM?** Pengguna dapat melihat pinjaman milik orang lain. Perbaikan yang disarankan adalah memakai `state["nim"]` (belum diterapkan).

---

## Bagian 3 — Praktikum 3: Guardrail, HITL & Keandalan

### 3.1 Latihan 3.1 — Alur HITL (Setujui / Tolak)

Booking `AP-10ABC0` disetujui, pinjaman `AP-2BFCF6` ditolak. `bypass_approval` tidak boleh diatur LLM agar persetujuan tidak terlewati.

![23_approval_booking](gambar/praktikum-3/23_approval_booking.png)
![24_jadwal_sebelum_disetujui](gambar/praktikum-3/24_jadwal_sebelum_disetujui.png)
![25_jadwal_sesudah_disetujui](gambar/praktikum-3/25_jadwal_sesudah_disetujui.png)
![26_approval_pinjam_berdenda](gambar/praktikum-3/26_approval_pinjam_berdenda.png)
![27_kontrol_disetujui_ditolak](gambar/praktikum-3/27_kontrol_disetujui_ditolak.png)

### 3.2 Latihan 3.2 — Satu Sumber Kebenaran

Batas 2 jam masih ditulis langsung di layanan. Diperbaiki, lalu booking 3 jam berhasil (`BG-CC90F2`). Saat batas 3 jam, 1 test lama gagal; nilai dikembalikan ke 2.

```python
duration > get_settings().max_room_duration_hours
```

![33_bug_durasi](gambar/praktikum-3/33_bug_durasi.png)
![34_booking_3jam_berhasil](gambar/praktikum-3/34_booking_3jam_berhasil.png)

### 3.3 Latihan 3.3 — Guardrail 7 Hari

Booking lebih dari 7 hari wajib persetujuan (`AP-DC01C1`).

```python
max_booking_days_ahead: int = 7  # config.py

if booking_date:  # guardrails.py
    hari = (date.fromisoformat(booking_date) - date.today()).days
    batas = settings.max_booking_days_ahead
    if hari > batas:
        reasons.append(f"Booking {hari} hari ke depan melebihi batas {batas} hari.")
```

![36_pytest_3.3](gambar/praktikum-3/36_pytest_3.3.png)
![37_guardrail_7hari](gambar/praktikum-3/37_guardrail_7hari.png)

### 3.4 Latihan 3.4 — Retry, Idempotensi & Temuan

Saat katalog mati, `search_books` dicoba ulang lalu agen menjelaskan error 503. Pesan ganda menghasilkan kode sama (`LN-B8A17A`). Metrik saat gangguan: 16.325 ms, 3.746 token, 1 retry.

![38_retry_chat](gambar/praktikum-3/38_retry_chat.png)
![39_retry_kontrol](gambar/praktikum-3/39_retry_kontrol.png)
![40_pinjam_pertama](gambar/praktikum-3/40_pinjam_pertama.png)
![41_stok_pertama](gambar/praktikum-3/41_stok_pertama.png)
![42_pinjam_kedua](gambar/praktikum-3/42_pinjam_kedua.png)
![43_stok_kedua](gambar/praktikum-3/43_stok_kedua.png)

**Temuan:** agen kadang mengarang info (email, nomor telepon, waktu proses).

---

## Ringkasan Uji Otomatis (`pytest`)

| File Test | Jumlah | Cakupan |
| :--- | :---: | :--- |
| `tests/test_guardrails.py` | 4 | Guardrail denda & durasi ruang |
| `tests/test_latihan.py` | 2 | Guardrail batas 7 hari |
| `tests/test_library_service.py` | 6 | Stok, idempotensi, konflik, gangguan, memori |
| **Total** | **12** | **12 passed** |