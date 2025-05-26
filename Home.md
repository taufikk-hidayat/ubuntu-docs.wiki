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

# 🧼 Uninstall apps: Obsidian, OnlyOffice, ProjectLibre, dan Steam di Ubuntu

Dokumentasi ini mencakup cara mencari lokasi dan menghapus aplikasi tertentu di Ubuntu: **Obsidian**, **OnlyOffice Desktop Editors**, **ProjectLibre**, dan **Steam**.

---

## 📍 Menemukan Lokasi Aplikasi

Gunakan perintah `which` untuk memastikan aplikasi terpasang dan jenis instalasinya.

```bash
which obsidian
which onlyoffice-desktopeditors
which projectlibre
which steam
```
## 🔧 Uninstall Berdasarkan Jenis Instalasi

## 🟩 A. Menghapus Aplikasi dari APT / DPKG

Gunakan dpkg -l untuk memastikan nama paket yang akan dihapus.

```
dpkg -l | grep -i obsidian
dpkg -l | grep -i projectlibre
```
## 🗑️ Hapus Obsidian:
```
sudo apt remove --purge obsidian
```
## 🟦 B. Menghapus Aplikasi dari Snap
```
sudo snap remove onlyoffice-desktopeditors
```
## 🧹 Pembersihan Tambahan (Opsional)
```
sudo apt autoremove
sudo apt clean
```