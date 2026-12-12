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

## 6. Lampiran Cuplikan Kode Utama (Minggu 3)

### `app/models/calon_mahasiswa.py` ([Lihat kode lengkap di GitHub (67 baris)](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-3/blob/main/app/models/calon_mahasiswa.py))

````python
from datetime import date, datetime
from enum import Enum
from typing import TYPE_CHECKING

from sqlalchemy import Date, DateTime, Enum as SAEnum, ForeignKey, String, Text, func
from sqlalchemy.orm import Mapped, mapped_column, relationship

from app.models.base import Base

if TYPE_CHECKING:
    from app.models.jalur_masuk import JalurMasuk
    from app.models.program_studi import ProgramStudi


class StatusPMB(str, Enum):
    PENDING = "pending"
    APPROVED = "approved"
    REJECTED = "rejected"


status_enum = SAEnum(
    StatusPMB,
    name="status_pmb_enum",
    values_callable=lambda enum_cls: [member.value for member in enum_cls],
    native_enum=False,
    create_constraint=True,
)


class CalonMahasiswa(Base):
    __tablename__ = "calon_mahasiswa"

    id: Mapped[int] = mapped_column(primary_key=True, autoincrement=True)
    nama_lengkap: Mapped[str] = mapped_column(String(150), nullable=False)
    email: Mapped[str] = mapped_column(String(150), unique=True, index=True, nullable=False)
    phone: Mapped[str] = mapped_column(String(15), nullable=False)
    tanggal_lahir: Mapped[date] = mapped_column(Date, nullable=False)
    alamat: Mapped[str] = mapped_column(Text, nullable=False)

    program_studi_id: Mapped[int] = mapped_column(
        ForeignKey("program_studi.id", ondelete="RESTRICT"),
        nullable=False,
    )
    jalur_masuk_id: Mapped[int] = mapped_column(
        ForeignKey("jalur_masuk.id", ondelete="RESTRICT"),
        nullable=False,
    )

    status: Mapped[StatusPMB] = mapped_column(
        status_enum,
        default=StatusPMB.PENDING,
        server_default=StatusPMB.PENDING.value,
        nullable=False,
    )
    nim: Mapped[str | None] = mapped_column(String(20), unique=True, nullable=True)
# ... (dipotong untuk ringkasan laporan; total 67 baris — lihat lengkap di GitHub)
````
### `app/services/pmb_service.py` ([Lihat kode lengkap di GitHub (68 baris)](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-3/blob/main/app/services/pmb_service.py))

````python
from sqlalchemy import select
from sqlalchemy.exc import IntegrityError
from sqlalchemy.orm import Session

from app.models.calon_mahasiswa import CalonMahasiswa, StatusPMB
from app.models.jalur_masuk import JalurMasuk
from app.models.program_studi import ProgramStudi
from app.schemas.pmb import RegisterRequest


class EmailAlreadyRegisteredError(Exception):
    """Dilempar ketika email pendaftar sudah terdaftar di sistem."""


class InvalidReferenceError(Exception):
    """Dilempar ketika program studi atau jalur masuk tidak ditemukan."""


class PMBService:
    """Lapisan aturan bisnis modul Penerimaan Mahasiswa Baru (PMB)."""

    @staticmethod
    def register(db: Session, data: RegisterRequest) -> CalonMahasiswa:
        normalized_email = str(data.email).strip().lower()

        # 1. Cek apakah email sudah pernah terdaftar
        existing = db.scalar(
            select(CalonMahasiswa).where(CalonMahasiswa.email == normalized_email)
        )
        if existing is not None:
            raise EmailAlreadyRegisteredError("Email sudah terdaftar")

        # 2. Pastikan program studi dan jalur masuk benar-benar ada
        prodi = db.get(ProgramStudi, data.program_studi_id)
        if prodi is None:
            raise InvalidReferenceError("Program studi tidak ditemukan")

        jalur = db.get(JalurMasuk, data.jalur_masuk_id)
        if jalur is None:
            raise InvalidReferenceError("Jalur masuk tidak ditemukan")

        # 3. Buat objek CalonMahasiswa (objek -> baris tabel) dengan status default pending
        calon = CalonMahasiswa(
            nama_lengkap=data.nama_lengkap.strip(),
            email=normalized_email,
            phone=data.phone.strip(),
            tanggal_lahir=data.tanggal_lahir,
            alamat=data.alamat.strip(),
            program_studi_id=data.program_studi_id,
            jalur_masuk_id=data.jalur_masuk_id,
            status=StatusPMB.PENDING,
        )

        db.add(calon)
        try:
            db.commit()
        except IntegrityError as exc:
            db.rollback()
            # Antisipasi race condition jika dua request dengan email sama masuk bersamaan
            still_exists = db.scalar(
# ... (dipotong untuk ringkasan laporan; total 68 baris — lihat lengkap di GitHub)
````
### `app/routers/pmb.py` ([Lihat kode lengkap di GitHub (42 baris)](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-3/blob/main/app/routers/pmb.py))

````python
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.orm import Session

from app.database import get_db
from app.schemas.pmb import PendaftarOut, RegisterRequest
from app.services.pmb_service import (
    EmailAlreadyRegisteredError,
    InvalidReferenceError,
    PMBService,
)

router = APIRouter(prefix="/api/pmb", tags=["PMB"])


@router.post(
    "/register",
    response_model=PendaftarOut,
    status_code=status.HTTP_201_CREATED,
    summary="Mendaftarkan calon mahasiswa baru",
    responses={
        400: {"description": "Format input atau referensi (prodi/jalur masuk) tidak valid"},
        409: {"description": "Email sudah terdaftar"},
    },
)
def register_calon_mahasiswa(
    payload: RegisterRequest,
    db: Session = Depends(get_db),
) -> PendaftarOut:
    try:
        calon = PMBService.register(db=db, data=payload)
    except EmailAlreadyRegisteredError as exc:
        raise HTTPException(
            status_code=status.HTTP_409_CONFLICT,
            detail=str(exc),
        ) from exc
    except InvalidReferenceError as exc:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail=str(exc),
        ) from exc

    return PendaftarOut.model_validate(calon)
````
