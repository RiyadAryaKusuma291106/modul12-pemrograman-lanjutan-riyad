# Modul 12: Inheritance pada Python

Repositori ini berisi contoh dan latihan sederhana tentang **pewarisan kelas (inheritance)** dalam Python. Materi utamanya adalah pewarisan dari lebih dari satu kelas, pewarisan bertingkat, dan urutan pencarian metode.

## Apa itu inheritance?

Inheritance adalah cara membuat sebuah kelas baru dengan menggunakan fitur dari kelas lain. Kelas yang mewariskan fitur disebut *parent class* atau kelas induk, sedangkan kelas yang menerima fitur disebut *child class* atau kelas turunan.

Dengan inheritance, kita dapat menggunakan kembali kode dan menyusun hubungan antarkelas dengan lebih jelas.

## Daftar file

| File | Isi |
| --- | --- |
| `KonsepMultipleInheritance.py` | Contoh satu kelas mewarisi metode dari dua kelas induk. |
| `Latihan.py` | Latihan pewarisan dengan kelas `Animal`, `Bird`, `Fish`, dan `Penguin`. |
| `MethodResolutionOrder.py` | Contoh *Method Resolution Order* (MRO), yaitu urutan Python mencari metode pada kelas induk. |
| `MultiLevelInheritancePadaPython.py` | Contoh pewarisan bertingkat dari kelas `A` ke `B`, lalu ke `C`. |
| `StudiKasus.py` | Contoh penggunaan beberapa kelas untuk membuat aplikasi sederhana dengan fitur pencatatan dan autentikasi. |
| `Tugas.py` | Contoh kelas `Smartphone` yang mewarisi fitur dari kelas `Phone` dan `Computer`. |

## Persiapan

Pastikan Python 3 sudah terpasang di komputer. Proyek ini hanya menggunakan fitur bawaan Python, jadi tidak perlu memasang paket tambahan.

Untuk memeriksa instalasi Python, buka Terminal atau Command Prompt lalu jalankan:

```bash
python --version
```

Di Windows, perintah berikut juga dapat digunakan:

```bash
py --version
```

## Menjalankan contoh

Unduh atau *clone* repositori ini, lalu buka terminal di folder proyek. Jalankan salah satu file dengan perintah:

```bash
python KonsepMultipleInheritance.py
```

Jika menggunakan peluncur Python di Windows:

```bash
py KonsepMultipleInheritance.py
```

Ganti nama file pada perintah tersebut untuk mencoba contoh lainnya, misalnya:

```bash
python MethodResolutionOrder.py
```

Setiap file dapat dijalankan secara terpisah. Perhatikan teks yang muncul di terminal untuk melihat metode mana yang dipanggil.

## Catatan tentang MRO

Ketika beberapa kelas memiliki metode dengan nama yang sama, Python mengikuti urutan tertentu untuk menentukan metode mana yang digunakan. Urutan tersebut disebut **MRO**. Pada contoh di `MethodResolutionOrder.py` dan `Tugas.py`, urutan ini dapat dilihat dengan memanggil `.mro()` pada kelas.

Selamat belajar dan mencoba mengubah contoh-contohnya!
