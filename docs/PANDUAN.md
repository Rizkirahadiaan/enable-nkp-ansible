# Panduan Penggunaan – Ansible Deploy NKP Airgap

Panduan ini menjelaskan langkah demi langkah dari nol sampai cluster NKP management dan workload berjalan.

Contoh IP pada panduan ini:

| Nama | IP |
|------|----|
| `nkp-bastion` (DNS + mirror registry + NKP CLI) | 10.10.20.3 |
| `registry` (Nexus + nginx) | 10.10.20.50 |
| VIP management / MetalLB | 10.10.20.5 / 10.10.20.6–10.10.20.9 |
| VIP workload / MetalLB | 10.10.20.10 / 10.10.20.11–10.10.20.14 |

---

## Langkah 1 – Siapkan di Nutanix

1. Pastikan **Prism Central ≥ 2024.2** dan **AOS ≥ 6.8.1** sudah berjalan.
2. Siapkan **subnet** dengan **IPAM**:
   - Pool IP untuk node NKP minimal 15 IP. Pool tidak boleh mencakup IP VM, VIP, maupun range MetalLB di atas.
   - DNS server diisi **10.10.20.3** (bastion).
3. Dari [Nutanix Portal](https://portal.nutanix.com/page/downloads?product=nkp), unduh:
   - **NKP Airgapped Bundle** (`nkp-air-gapped-bundle_v2.x.x_linux_amd64.tar.gz`)
   - **Image node NKP** (`nkp-rocky-9.5-release-*.qcow2`)
4. Upload image `.qcow2` ke **Prism Central → Images**. Catat namanya persis, karena nama ini dipakai di `nkp_vm_image`.
5. Catat juga nama **cluster Prism Element**, **subnet**, dan **storage container**.

## Langkah 2 – Buat 2 VM

| VM | vCPU | RAM | Disk | OS |
|----|------|-----|------|----|
| `nkp-bastion` | 4 | 16 GB | ≥ 300 GB | Rocky Linux 9.5 (UEFI) |
| `registry` | 4 | 8 GB | ≥ 200 GB | Rocky Linux 9.5 |

Di **kedua VM**:

```bash
# IP statis (sesuaikan nama koneksi, cek dengan: nmcli c)
sudo nmcli c modify ens3 ipv4.method manual ipv4.addresses 10.10.20.3/24 ipv4.gateway <gateway>
sudo nmcli c up ens3

# User nutanix dengan sudo
sudo useradd -m nutanix && sudo passwd nutanix
sudo usermod -aG wheel nutanix
```

> Agar tidak perlu memasukkan password sudo, tambahkan `nutanix ALL=(ALL) NOPASSWD: ALL` ke
> `/etc/sudoers.d/nutanix`. Kalau tidak, jalankan playbook dengan opsi `-K`.

## Langkah 3 – Siapkan mesin Ansible (controller)

Pilih salah satu.

**A. Laptop dengan WSL/Linux** (harus bisa menjangkau jaringan lab):

```bash
sudo apt install -y python3-pip git sshpass
pip install --user ansible-core
```

**B. Bastion sebagai controller** (cocok untuk airgap):

```bash
sudo dnf install -y ansible-core git
```

Lalu ambil repo dan install collection:

```bash
git clone https://github.com/Rizkirahadiaan/enable-nkp-ansible.git
cd enable-nkp-ansible
ansible-galaxy collection install -r requirements.yml
```

> Kalau controller tidak punya internet, unduh collection dari mesin lain dengan
> `ansible-galaxy collection download -r requirements.yml -p ./collections`, salin foldernya, lalu jalankan
> `ansible-galaxy collection install -r collections/requirements.yml -p ./collections`.

## Langkah 4 – Akses SSH tanpa password

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N ""      # kalau belum punya key
ssh-copy-id nutanix@10.10.20.3
ssh-copy-id nutanix@10.10.20.50
```

Kalau controller adalah bastion itu sendiri, `ssh-copy-id nutanix@10.10.20.3` tetap perlu dijalankan.

## Langkah 5 – Isi konfigurasi

### 5a. `inventory/hosts.yml`

Sesuaikan `ansible_host` kedua VM, dan `ansible_user` bila user-nya bukan `nutanix`.

### 5b. `group_vars/all/main.yml`

Variabel yang **wajib** dicek atau diisi:

| Variabel | Contoh |
|----------|--------|
| `domain` | `nutanix.local` |
| `dns_server_ip` | `10.10.20.3` |
| `dns_records` | IP bastion dan registry. Tambahkan juga `prism-central` bila memakai FQDN. |
| `dns_reverse_prefix` / `dns_reverse_zone` | `10.10.20` / `20.10.10.in-addr.arpa` |
| `bastion_iface` | Nama koneksi NetworkManager di bastion, misalnya `ens3` |
| `nutanix_endpoint` | `https://10.10.20.100:9440` |
| `nutanix_user` | `admin` |
| `nutanix_pe_cluster` | Nama cluster Prism Element |
| `nutanix_subnet` | Nama subnet |
| `nutanix_storage_container` | Nama storage container |
| `nkp_vm_image` | Nama image qcow2 di Prism Central |
| `nkp_clusters.management` | `name`, `control_plane_vip`, `metallb_ip_range` |
| `nkp_clusters.workload` | `name`, `control_plane_vip`, `metallb_ip_range` (harus berbeda dari management) |

### 5c. Vault (password)

```bash
cp group_vars/all/vault.yml.example group_vars/all/vault.yml
vi group_vars/all/vault.yml          # isi semua password
ansible-vault encrypt group_vars/all/vault.yml
```

| Variabel | Fungsi |
|----------|--------|
| `vault_mirror_registry_password` | Password user `admin` mirror registry (port 5000) |
| `vault_nutanix_password` | Password Prism Central |
| `vault_private_registry_password` | Password user `nkp-user` di Nexus |
| `vault_nexus_admin_password` | Password `admin` Nexus |

> Opsional: simpan password vault di file `.vault_pass` (sudah ada di `.gitignore`), lalu aktifkan baris
> `vault_password_file` di `ansible.cfg`. Setelah itu opsi `--ask-vault-pass` tidak diperlukan lagi.

## Langkah 6 – Siapkan file airgap

1. Salin bundle NKP ke bastion:
   ```bash
   ssh nutanix@10.10.20.3 mkdir -p ~/nkp
   scp nkp-air-gapped-bundle_*.tar.gz nutanix@10.10.20.3:~/nkp/
   ```
   Cara lain: isi `nkp_bundle_local_src` dengan path bundle di controller.

2. Playbook mengunduh beberapa komponen dari internet:

   | Komponen | Variabel | Alternatif bila tanpa internet |
   |----------|----------|--------------------------------|
   | Docker CE (repo download.docker.com) | `docker_install` | Install docker manual dari repo lokal, lalu set `docker_install: false` |
   | Image `registry:2` | `mirror_registry_image_tar` | `docker save registry:2 -o registry.tar`, salin ke bastion |
   | Image `sonatype/nexus3` | `nexus_image_tar` | `docker save sonatype/nexus3:3.75.1 -o nexus.tar`, salin ke VM registry |
   | kubectl, helm | `bastion_install_kubectl`, `bastion_install_helm` | Salin binary ke `/usr/local/bin`, lalu set kedua variabel ke `false` |
   | Paket dnf (bind, nginx, httpd-tools, dll.) | – | Siapkan repo dnf lokal / mirror Rocky |

## Langkah 7 – Cek sebelum eksekusi

```bash
ansible all -m ping --ask-vault-pass
ansible-playbook site.yml --ask-vault-pass --syntax-check
ansible-playbook site.yml --ask-vault-pass --list-tasks
```

`ping` harus mengembalikan `SUCCESS` untuk kedua host.

## Langkah 8 – Jalankan per tahap

Jalankan berurutan dan verifikasi tiap tahap sebelum lanjut. Semua perintah dijalankan dari folder repo.

### 8.1 DNS

```bash
ansible-playbook site.yml --ask-vault-pass --tags dns
```
Verifikasi:
```bash
dig @10.10.20.3 airgap.nutanix.local +short      # 10.10.20.3
dig @10.10.20.3 registry.nutanix.local +short    # 10.10.20.50
```

### 8.2 Mirror registry

```bash
ansible-playbook site.yml --ask-vault-pass --tags mirror
```
Hasilnya, sertifikat tersimpan di `artifacts/certs/` pada controller. Folder ini jangan di-commit.

Verifikasi dari bastion:
```bash
curl -u admin https://airgap.nutanix.local:5000/v2/_catalog -k     # {"repositories":[]}
```

### 8.3 Nexus + nginx

```bash
ansible-playbook site.yml --ask-vault-pass --tags appregistry
```
Start pertama Nexus bisa memakan 2–5 menit. Verifikasi:
- Buka `https://registry.nutanix.local` di browser dan login sebagai `admin`.
- Dari bastion (setelah 8.4): `docker login registry.nutanix.local -u nkp-user`

### 8.4 Bastion

```bash
ansible-playbook site.yml --ask-vault-pass --tags bastion
```
Verifikasi di bastion:
```bash
kubectl version --client && helm version && docker info | grep -i 'server version'
cat /etc/resolv.conf            # nameserver 10.10.20.3
```

### 8.5 Push bundle NKP

```bash
ansible-playbook site.yml --ask-vault-pass --tags bundle
```
Proses ini bisa memakan **1–2 jam**. Pantau di bastion:
```bash
tail -f ~/nkp/logs/push-*.log
```
Verifikasi:
```bash
curl -su admin https://airgap.nutanix.local:5000/v2/_catalog | jq '.repositories | length'
```

### 8.6 Management cluster (Kommander)

```bash
ansible-playbook site.yml --ask-vault-pass --tags mgmt
```
Proses ini bisa memakan **30–60 menit**. Pantau di bastion:
```bash
tail -f ~/nkp/logs/create-nkp-kommander-*.log
```
Setelah selesai, di bastion:
```bash
export KUBECONFIG=~/nkp/nkp-kommander-hpoc1020.conf
kubectl get nodes
cat ~/nkp/nkp-kommander-hpoc1020-dashboard.txt     # URL + user/password dashboard
```

### 8.7 Workload cluster

```bash
ansible-playbook site.yml --ask-vault-pass --tags workload
```
Setelah selesai:
```bash
kubectl --kubeconfig ~/nkp/nkp-worker-hpoc1020.conf get nodes
```
Workload cluster juga tampil di dashboard Kommander.

### Sekaligus semua tahap

Setelah konfigurasi yakin benar:
```bash
ansible-playbook site.yml --ask-vault-pass
```

## Langkah 9 – Menjalankan ulang

- Playbook aman dijalankan ulang. Langkah yang sudah selesai akan dilewati:
  - marker `~/nkp/.markers/` untuk load/push bundle
  - file `~/nkp/<cluster>.conf` untuk create cluster
- **Push ulang bundle**: hapus marker terkait di `~/nkp/.markers/`, lalu jalankan `--tags bundle`.
- **Create cluster gagal di tengah jalan**: cek log di `~/nkp/logs/`, hapus VM sisa di Prism Central, dan hapus
  bootstrap cluster bila masih ada (`nkp delete bootstrap`). Setelah itu jalankan ulang tag yang sama.
- **Menjalankan untuk satu host saja**: tambahkan `--limit nkp-bastion` atau `--limit registry`.
- **Detail error**: tambahkan `-v`, `-vv`, atau `-vvv`.

## Troubleshooting

| Gejala | Penyebab umum | Solusi |
|--------|---------------|--------|
| `UNREACHABLE` saat ping | SSH key / IP salah | Ulangi langkah 4, cek `ansible_host` |
| `Missing sudo password` | sudo butuh password | Tambahkan `-K` atau atur NOPASSWD |
| `'vault_...' is undefined` | `vault.yml` belum dibuat | Ulangi langkah 5c |
| Task `nmcli c modify ens3` gagal | Nama koneksi bukan `ens3` | Cek `nmcli c`, ubah `bastion_iface` |
| Tes `dig` gagal | Firewall / named belum jalan | `sudo systemctl status named`, `sudo firewall-cmd --list-all` |
| `docker run` registry gagal pull | Tidak ada internet | Isi `mirror_registry_image_tar` / `nexus_image_tar` |
| Nexus tidak siap (timeout) | RAM kurang | Tambah RAM VM registry ke ≥ 8 GB, cek `docker logs nexus` |
| nginx 502 Bad Gateway | Nexus belum siap / mati | `docker ps`, `docker logs nexus` |
| `x509: certificate signed by unknown authority` | CA belum dipasang | Jalankan ulang `--tags bastion` |
| Create cluster gagal: image not found | `nkp_vm_image` tidak sama dengan nama di Prism Central | Samakan nama image |
| Node gagal pull image | DNS IPAM subnet bukan ke bastion | Set DNS subnet ke 10.10.20.3 |
| VIP / LoadBalancer bentrok | Range overlap dengan pool IPAM | Pisahkan range VIP/MetalLB dari pool IPAM |
