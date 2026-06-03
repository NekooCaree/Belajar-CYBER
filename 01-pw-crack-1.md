# picoCTF Write-up: PW Crack 1

## Kategori
Python / Password Cracking / Source Code Analysis

## Tools
- VSCode
- Linux Terminal
- Python 3

## Deskripsi Singkat

Challenge ini memberikan dua file:

- `level1.py`
- `level1.flag.txt.enc`

Program meminta password untuk membuka flag. Tugas kita adalah membaca source code Python dan menemukan password yang benar.

## Analisis Awal

Pertama, buka folder challenge menggunakan VSCode:

```bash

PS D:\KULIAH TEKNIK INFORMATIKA\Belajar CYBER> cd Python-in-CtFs
PS D:\KULIAH TEKNIK INFORMATIKA\Belajar CYBER\Python-in-CTFs> cd Problem-Set-2 
PS D:\KULIAH TEKNIK INFORMATIKA\Belajar CYBER\Python-in-CTFs\Problem-Set-2> python level1.py      
Please enter correct password for flag: 8713
Welcome back... your flag, user:
picoCTF{545h_r1ng1ng_1b2fd683}