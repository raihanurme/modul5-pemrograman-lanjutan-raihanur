# Modul Praktikum 5 — Tipe Data dan Casting

Folder ini berisi contoh dan latihan Python untuk mengenal tipe data serta cara mengubah satu tipe data ke tipe lainnya.

## Materi yang dipelajari

- Tipe data dasar: `int` (bilangan bulat), `float` (bilangan desimal), `str` (teks), dan `bool` (benar atau salah).
- Casting implisit: Python mengubah tipe data secara otomatis saat diperlukan.
- Casting eksplisit: kita mengubah tipe data sendiri menggunakan fungsi seperti `int()`, `float()`, `str()`, dan `bool()`.
- Mengubah data ke koleksi seperti `list`, `tuple`, `set`, dan `dict`.
- Mengubah masukan pengguna dan menangani masukan yang tidak sesuai.

## Isi folder

| Berkas | Kegunaan |
| --- | --- |
| `TipeData.py` | Contoh tipe data dasar. |
| `CastingImplisit.py` | Contoh perubahan tipe yang dilakukan otomatis oleh Python. |
| `CastingEksplisit.py` | Contoh mengubah tipe data secara manual. |
| `CastingInput.py` | Contoh mengubah masukan pengguna dan menggabungkan angka dengan teks. |
| `CastingInt().py`, `CastingPloat().py`, `CastingStr().py`, `CastingBool().py` | Contoh casting ke `int`, `float`, `str`, dan `bool`. |
| `KonversiList().py`, `KonversiTuple().py`, `KonversiSet().py`, `KonversiDict().py` | Contoh konversi ke jenis koleksi. |
| `ErrorHandeling.py` | Contoh menangani kegagalan saat teks diubah menjadi angka. |
| `LatihanCasting.py` | Latihan menghitung luas persegi panjang dari masukan pengguna. |
| `LatihanCasting2.py` | Latihan menyimpan nama, usia, dan berat badan dalam dictionary. |

## Cara menjalankan

Pastikan Python sudah terpasang. Buka terminal di folder ini, lalu jalankan salah satu berkas, misalnya:

```bash
python TipeData.py
```

Pada beberapa komputer Windows, perintahnya bisa berupa:

```bash
py TipeData.py
```

Untuk mencoba latihan interaktif, jalankan `python LatihanCasting.py` atau `python LatihanCasting2.py`, lalu masukkan nilai ketika diminta.

## Hal penting untuk diingat

1. Hasil dari `input()` selalu berupa teks (`str`), termasuk saat pengguna mengetik angka.
2. Ubah input ke tipe yang sesuai sebelum menghitungnya, misalnya `int(teks)` atau `float(teks)`.
3. Casting hanya berhasil jika nilai asal sesuai. Contohnya, `int("abc")` menghasilkan kesalahan karena `"abc"` bukan angka.
4. `set` tidak menyimpan nilai duplikat, sedangkan `dict` menyimpan data sebagai pasangan kunci dan nilai.

## Catatan belajar

Disarankan menjalankan setiap contoh satu per satu, mengubah nilai di dalamnya, lalu mengamati hasilnya. Dengan begitu, kita bisa melihat langsung bagaimana tipe data memengaruhi operasi dan hasil program.
