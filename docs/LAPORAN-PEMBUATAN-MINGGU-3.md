# Laporan Pembuatan Sistem — Minggu 3

## Implementasi Modul PMB — Dari UML ke Kode (SQLAlchemy, Alembic & FastAPI)

> **Proyek:** SEVIMA-Mini (Sistem Informasi Akademik) — Modul Penerimaan Mahasiswa Baru (PMB) — Minggu 3  
> **Mata Kuliah:** Pemrograman Berorientasi Objek (OOP) — AI-First Development  
> **Repository Minggu 3:** https://github.com/hauraamandanasyiwa-ai/sevima-minggu-3  
> **Arsip Branch Utama:** https://github.com/hauraamandanasyiwa-ai/sevima-mini-uml/tree/minggu-3  
> **Versi PDF (Download Langsung):** [Laporan-Pembuatan-SEVIMA-Minggu-3.pdf](https://raw.githubusercontent.com/hauraamandanasyiwa-ai/sevima-minggu-3/main/docs/Laporan-Pembuatan-SEVIMA-Minggu-3.pdf)

---

## 1. Ringkasan & Tujuan Pembuatan

Transformasi rancangan UML menjadi implementasi backend nyata menggunakan Python, SQLAlchemy 2.0, Alembic, Pydantic v2, dan FastAPI. Fokus pada pembuatan skema database relasional PMB, migrasi upgrade/downgrade yang aman, validasi input, dan endpoint pendaftaran calon mahasiswa baru.

## 2. Komponen & Fitur Utama yang Dibangun

- Model SQLAlchemy 2.0 untuk 3 tabel inti PMB: program_studi, jalur_masuk, dan calon_mahasiswa dengan relasi Foreign Key dan PRAGMA foreign_keys=ON.
- Migrasi database menggunakan Alembic (0001_initial_pmb_tables.py) yang mendukung upgrade head dan rollback downgrade -1 tanpa error FK.
- Script seed.py untuk mengisi data awal Program Studi dan Jalur Masuk secara otomatis.
- Skema validasi Pydantic v2 (RegisterRequest, PendaftarOut) dengan custom validation handler HTTP 400 pada FastAPI.
- Lapisan service PMBService dan endpoint POST /api/pmb/register beserta dokumentasi ADR-001 dan AI Usage Log.

## 3. Struktur File & Artefak Utama

| File / Modul | Deskripsi & Peran |
| :--- | :--- |
| [`app/main.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-3/blob/main/app/main.py) | Entrypoint FastAPI dan custom validation error handler |
| [`app/database.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-3/blob/main/app/database.py) | Konfigurasi engine SQLite + PRAGMA foreign_keys=ON |
| [`app/models/calon_mahasiswa.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-3/blob/main/app/models/calon_mahasiswa.py) | Model ORM tabel calon_mahasiswa |
| [`app/services/pmb_service.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-3/blob/main/app/services/pmb_service.py) | Lapisan logika bisnis pendaftaran PMB |
| [`app/routers/pmb.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-3/blob/main/app/routers/pmb.py) | Router HTTP endpoint /api/pmb/register |
| [`alembic/versions/0001_initial_pmb_tables.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-3/blob/main/alembic/versions/0001_initial_pmb_tables.py) | Migrasi database awal PMB |

## 4. Pengujian, Validasi & Cara Menjalankan

Pengujian migrasi Alembic (upgrade head -> downgrade -1 -> upgrade head), seeding data awal, dan verifikasi endpoint pendaftaran melalui Swagger UI FastAPI.

```bash
pip install -r requirements.txt && alembic upgrade head && python seed.py && uvicorn app.main:app --reload
```

## 5. Riwayat Commit GitHub (Minggu 3)

| Commit | Tanggal | Pesan Commit |
| :--- | :--- | :--- |
| [`e029724`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-3/commit/e029724) | 2026-11-20 | chore(minggu-3): bersihkan branch minggu-3 agar khusus berisi file Minggu 3 |
| [`acf0636`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-3/commit/acf0636) | 2026-11-20 | feat(minggu-3): tambahkan hasil implementasi tugas Minggu 3 |
| [`9270b9b`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-3/commit/9270b9b) | 2026-11-20 | docs(adr): perbarui ADR PDF (ADR-001 s.d. ADR-007), Final UML PDF, panduan Viva, dan README Minggu 2 |
| [`2ae582c`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-3/commit/2ae582c) | 2026-11-20 | docs(prompts): tambahkan 6 iterasi prompt Minggu 2, before-after, dan refleksi OPAR |
| [`ce57aa9`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-3/commit/ce57aa9) | 2026-11-20 | refactor(diagram): sinkronkan Class Diagram dengan SOLID lengkap, Observer, DIP, ISP, dan Service Layer [AI-assisted] |
| [`3c91128`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-3/commit/3c91128) | 2026-11-20 | feat(diagram): tambahkan Sequence Diagram PMB dan Validasi KRS lengkap dengan alternate flow [AI-assisted] |
