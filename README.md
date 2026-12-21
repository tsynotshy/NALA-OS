# NALA OS: From Shell to Sky

Distribusi Linux Live hasil remastering Ubuntu 26.04 untuk kebutuhan Cloud Computing dan DevOps.
Proyek UAS Sistem Operasi.

## Unduh ISO

[Unduh NALA OS 1.0 (Google Drive)](https://drive.google.com/drive/folders/1WqKDiPURY7eCiodQzqclWm5ZGRyzKTBg?usp=drive_link)

- Nama file: `NALA_OS.iso`
- Ukuran: 6,45 GiB
- Checksum MD5: `7e4ffe27112549e19bc550c98a9967ea`
- Catatan: jika Google Drive menampilkan peringatan pemindaian virus (file terlalu besar), klik **Download anyway**.

## Fitur

- Basis: Ubuntu 26.04 (resolute), dibuat dengan Cubic
- Tools DevOps: Docker, Podman, Ansible, kubectl, Terraform
- Monitoring: Prometheus Node Exporter (port 9100)
- Contoh deployment container: `deploy-demo` (nginx di port 8080)
- Skrip first boot otomatis lewat systemd service
- Repository APT memakai mirror Indonesia (kartolo.sby.datautama.net.id)
- Identitas visual: wallpaper dan aksen ungu NALA

## Parameter boot kernel yang dimodifikasi

`net.ifnames=0`, `transparent_hugepage=madvise`, `loglevel=3`

## Paket yang dihapus

Thunderbird, LibreOffice, Rhythmbox, Remmina, Transmission, Shotwell, Simple Scan

## Cara menjalankan

1. Unduh ISO, lalu cocokkan checksum:
   - Windows: `certutil -hashfile NALA_OS.iso MD5`
   - Linux: `md5sum NALA_OS.iso`
2. Buat VM baru di VMware (Linux, Ubuntu 64-bit, RAM 4 GB, 2 CPU).
3. Boot dari ISO, pilih **Try or Install NALA OS**, lalu pilih **Try Ubuntu**.
4. Alternatif: tulis ISO ke flashdisk memakai Rufus atau balenaEtcher.

## Tim

- <<TasyaRachmaAmelia_25081010167>>
- <<IreneElizabethSupardi_25081010303>>
- <<ZahraNurAini_25081010172>>
