# picoCTF Write-up: PW Crack 2

## Kategori
Python / Password Cracking / Source Code Analysis

## Tools
- VSCode
- Linux Terminal
- Python 3

## Deskripsi Singkat

Challenge ini memberikan file Python dan file flag terenkripsi. Program meminta password yang benar agar flag dapat didekripsi dan ditampilkan.

Tujuan challenge ini adalah membaca source code Python untuk menemukan password yang digunakan oleh program.

## File yang Diberikan

```text
level2.py
level2.flag.txt.enc

if user_pw == chr(0x..) + chr(0x..) + chr(0x..) + chr(0x..):
Please enter correct password for flag: de76
Welcome back... your flag, user:
picoCTF{tr45h_51ng1ng_489dea9a}