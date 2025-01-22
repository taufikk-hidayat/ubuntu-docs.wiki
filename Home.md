Welcome to the ubuntu-docs wiki!
# Basic Ubuntu Commands

## Navigasi Sistem
- `cd [path]` : Pindah ke direktori tertentu.
- `ls [options]` : Melihat daftar file dan direktori.

## Manajemen Paket
- `sudo apt update` : Memperbarui indeks paket.
- `sudo apt upgrade` : Memperbarui semua paket yang terinstal.

# baterai
- `upower -i $(upower -e | grep 'BAT')`: Memeriksa kesehatan baterai

# menyegarkan GUI tanpa perlu restart seluruh sistem
- `sudo systemctl restart display-manager`

# melihat ip local
- `ip a`

# cek penyimpanan
- `df -h /`