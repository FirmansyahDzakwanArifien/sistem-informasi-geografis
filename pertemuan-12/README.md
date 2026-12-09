# Pertemuan 12 — WebGIS Django dengan Database PostgreSQL/PostGIS

Project Django `webgis` (Django 6.1.3) dengan app `petaindonesia`. Database `dbwebgis` dipindah dari SQLite ke PostgreSQL 17 + PostGIS 3.7 melalui `psycopg2-binary`. Data wilayah dikelola (CRUD) lewat Django Administration.

| Tugas | Model / Tabel | Deskripsi | Status |
|-------|---------------|-----------|--------|
| Praktikum | `Provinsi` / `provinces` | 34 provinsi dari skrip SQL wilayah-indonesia, CRUD di admin (pencarian, urutan kode) | Selesai |
| Mandiri | `Kabkota` / `regencies` | 514 kabupaten/kota, ForeignKey ke Provinsi, filter per provinsi, uji Create–Update–Delete | Selesai |
| Tantangan | `Kecamatan` / `districts` | 7.071 kecamatan, ForeignKey ke Kabkota, autocomplete field regency | Selesai |

## Struktur

```
pertemuan-12/
├── 12webgis_crud_postgresql.pdf   # modul praktikum
├── hasil/                         # tangkapan layar browser, pgAdmin 4, kode, dan terminal
├── env/                           # virtual environment (python -m venv env)
├── manage.py
├── requirements.txt
├── webgis/                        # settings.py (DATABASES PostgreSQL), urls.py (judul admin)
└── petaindonesia/
    ├── models.py                  # Provinsi, Kabkota, Kecamatan
    ├── admin.py                   # ProvinsiAdmin, KabkotaAdmin, KecamatanAdmin
    └── migrations/                # 0001_initial, 0002_kabkota_kecamatan
```

## Menjalankan

1. Buat database `dbwebgis` di PostgreSQL (pgAdmin 4), sesuaikan `DATABASES` di `webgis/settings.py`.
2. Jalankan:

```
python -m venv env
env\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
```

3. Isi data dengan skrip INSERT `provinces`, `regencies`, dan `districts` dari [yusufsyaifudin/wilayah-indonesia](https://github.com/yusufsyaifudin/wilayah-indonesia/tree/master/data/sql).
4. `python manage.py runserver`, buka `http://localhost:8000/admin/`.

## Catatan

- `id` memakai kode wilayah (BigIntegerField primary key) dan `db_column` disamakan dengan skrip SQL (`province_id`, `regency_id`), jadi skrip INSERT dipakai apa adanya.
- Foreign key di database dibuat tanpa `ON DELETE CASCADE`; CASCADE dijalankan Django saat menghapus lewat ORM/admin.
- Temuan data sumber: lintang DKI Jakarta (6,1745) dan DI Yogyakarta (7,7956) salah tanda, dan 104 kecamatan berkoordinat (0, 0). Data tidak diubah; detail di laporan bagian 4.1 h.
