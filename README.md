## UAS - Infrastructure as Code (Terraform & Ansible)

### File Tambahan UAS

Pada tahap UAS, proyek ini ditambahkan komponen Infrastructure as Code (IaC) menggunakan Terraform dan Ansible.

File yang ditambahkan:

* `main.tf`
* `inventory.ini`
* `playbook.yml`

### Menjalankan Terraform

Terraform digunakan untuk membuat container Ubuntu bernama `server_uas_analitik`.

Inisialisasi Terraform:

```bash
terraform init
```

Jalankan provisioning container:

```bash
terraform apply
```

Ketik:

```bash
yes
```

saat diminta konfirmasi.

Untuk memastikan container berhasil dibuat:

```bash
docker ps
```

Pastikan terdapat container dengan nama:

```text
server_uas_analitik
```

### Menjalankan Ansible

Setelah container berhasil dibuat, jalankan otomatisasi instalasi environment Data Science menggunakan Ansible:

```bash
ansible-playbook -i inventory.ini playbook.yml
```

Playbook akan melakukan:

1. Update repository Ubuntu.
2. Install `python3`.
3. Install `python3-pip`.
4. Install library yang terdapat pada `requirements.txt` menggunakan modul pip.
5. Menambahkan argumen `--break-system-packages` untuk mengatasi proteksi PEP 668.

### Hasil Eksekusi

Jika berhasil, terminal akan menampilkan hasil seperti berikut:

```text
PLAY RECAP ****************************************************************

server_uas_analitik :
ok=3
changed=3
unreachable=0
failed=0
```

### Bukti Implementasi

Tambahkan screenshot bagian **PLAY RECAP** yang menunjukkan:

```text
failed=0
```

sebagai bukti bahwa seluruh proses provisioning dan konfigurasi berhasil dijalankan.
