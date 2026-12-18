# Ansible – Deploy NKP Airgap (Nutanix Kubernetes Platform)

> 📘 **Langkah demi langkah penggunaan: [docs/PANDUAN.md](docs/PANDUAN.md)**

Otomasi dari panduan
[04b-deploying-airgap-nkp-from-scratch-with-cli.md](https://github.com/dimMaryanto93/ntnx-ncs-core/blob/main/docs/04b-deploying-airgap-nkp-from-scratch-with-cli.md).

## Topologi (default lab)

Cukup **2 VM** (Rocky Linux 9, user `nutanix` dengan sudo):

| VM | IP | Fungsi | Spesifikasi minimal |
|----|----|--------|---------------------|
| `nkp-bastion` (`bastion`, `ns1`, `airgap`.nutanix.local) | 10.10.20.3 | DNS (BIND), mirror registry `registry:2` port 5000, NKP CLI, docker, kubectl, helm, bootstrap cluster | 4 vCPU, 16 GB RAM, disk ≥ 300 GB, UEFI |
| `registry` (registry.nutanix.local) | 10.10.20.50 | Nexus OSS + nginx (registry image aplikasi) | 4 vCPU, 8 GB RAM, disk ≥ 200 GB |

- `ns1` dan `airgap` adalah alias DNS ke IP bastion. Nama host di dokumen tetap dipakai, jadi `airgap.nutanix.local:5000` tetap berlaku.
- Disk bastion menampung bundle NKP (tar + hasil extract) **dan** data mirror registry (`/mnt/registry`).
- DNS subnet Nutanix (IPAM) untuk node NKP diarahkan ke IP bastion (`dns_server_ip`).
- Bastion otomatis diarahkan memakai DNS lokal lewat `nmcli` (`bastion_set_dns: true`). Nama koneksi
  NetworkManager harus sama dengan `bastion_iface` (cek dengan `nmcli c`).
- Untuk memisahkan DNS/mirror ke VM sendiri lagi, cukup ubah grup di `inventory/hosts.yml` dan `dns_records`.

## Tahapan (`site.yml`)

| Tag | Play | Isi |
|-----|------|-----|
| `dns` | dns_bind | bind, forward/reverse zone, firewall, tes `dig` |
| `mirror` | docker + mirror_registry | htpasswd, cert wildcard self-signed, container `registry:2`, firewall 5000 |
| `appregistry` | docker + nexus + app_registry_proxy | Nexus OSS (container), password admin, realm Docker Token, blob store, repo docker hosted/group (+proxy opsional), user `nkp-user`; nginx TLS reverse proxy. Sub-tag: `nexus`, `nginx` |
| `bastion` | bastion | SELinux permissive, GRO off, ssh key, docker, trust CA, docker login, kubectl, helm |
| `bundle` | nkp_bundle | extract bundle, install `nkp`, `docker load` bootstrap image, `nkp push bundle` x3 |
| `mgmt` | nkp_cluster (management) | `nkp create cluster nutanix --self-managed` + dashboard |
| `workload` | nkp_cluster (workload) | `nkp create cluster nutanix` + private registry |

## Persiapan

1. Controller: Linux/WSL dengan Ansible >= 2.15.
   ```bash
   ansible-galaxy collection install -r requirements.yml
   ```
2. Sesuaikan `inventory/hosts.yml` dan `group_vars/all/main.yml`. Wajib diisi:
   `nutanix_endpoint`, `nutanix_pe_cluster`, `nutanix_subnet`, `nutanix_storage_container`,
   `nkp_vm_image`, VIP dan MetalLB range untuk tiap cluster (tidak boleh bentrok).
3. Buat vault:
   ```bash
   cp group_vars/all/vault.yml.example group_vars/all/vault.yml
   ansible-vault encrypt group_vars/all/vault.yml
   ```
4. Unduh **NKP Airgapped Bundle** dari Nutanix Portal. Letakkan di `~/nkp` pada bastion, atau isi
   `nkp_bundle_local_src` supaya di-copy dari controller.
5. Upload image `nkp-rocky-9.5-*.qcow2` ke Prism Central. Langkah ini tidak termasuk dalam dokumen maupun playbook.
6. Host `registry` butuh RAM minimal 8 GB untuk Nexus. Untuk full airgap, siapkan image Nexus sebagai tar
   (`docker save sonatype/nexus3:3.75.1 -o nexus.tar`) lalu isi `nexus_image_tar`.

## Menjalankan

```bash
ansible-playbook site.yml --ask-vault-pass                 # semua tahap
ansible-playbook site.yml --ask-vault-pass --tags mirror   # per tahap
ansible-playbook site.yml --ask-vault-pass --tags mgmt
```

Pembuatan cluster bisa memakan waktu 30–60 menit. Pantau dari bastion:
`tail -f ~/nkp/logs/create-<cluster>.log`.

Kubeconfig disimpan di `~/nkp/<cluster-name>.conf` pada bastion. Kredensial dashboard Kommander ada di
`~/nkp/<mgmt-cluster>-dashboard.txt`.

## Memakai private registry (Nexus)

Setelah tahap `appregistry` selesai:

| Akses | URL |
|-------|-----|
| UI Nexus | `https://registry.nutanix.local` (user `admin`, password dari vault) |
| Pull (repo group, port 8086) | `registry.nutanix.local/<image>` |
| Push/pull (repo hosted, port 8087) | `registry.nutanix.local/hosted/<image>` |

```bash
docker login registry.nutanix.local -u nkp-user
docker tag myapp:1.0 registry.nutanix.local/hosted/myapp:1.0
docker push registry.nutanix.local/hosted/myapp:1.0
```

Port Nexus hanya di-bind ke `127.0.0.1`, sehingga akses dari luar selalu lewat nginx (443).

## Perbedaan dengan dokumen asli

- **htpasswd** dibuat dengan `httpd-tools`, bukan image `xmartlabs/htpasswd`, supaya tidak perlu pull image.
- Path named.conf yang benar di Rocky 9 adalah `/etc/named.conf`. `allow-query` di-set `any` agar host lain bisa query.
- Perintah `named-checkzone` memakai nama zone yang benar. Record PTR di-generate otomatis dari `dns_records`.
- Nexus OSS dipasang otomatis oleh role `nexus` (dokumen hanya merujuk artikel terpisah), termasuk repo docker dan user `nkp-user`.
- Upstream nginx memakai `127.0.0.1`, bukan `localhost`, supaya tidak mencoba IPv6 `::1`.
- Permission sertifikat nginx 0644/0640, bukan 777. Ada SELinux boolean `httpd_can_network_connect`.
- Cert dan key mirror registry di-fetch ke `artifacts/certs/` di controller, lalu didistribusikan ke bastion dan host nginx. Ini menggantikan `scp` manual.
- `kubectl` dan `helm` dipasang dengan versi yang di-pin, bukan script `get-helm-3`.
- Secret dikirim lewat environment variable (seperti `export` di dokumen) dan tidak ditulis ke log Ansible.
- Workload cluster dibuat dengan `--kubeconfig=<mgmt>.conf` (`nkp_workload_via_mgmt: true`) supaya langsung di-manage Kommander. Set `false` untuk mengikuti dokumen persis.
- `control_plane_vip` dan `metallb_ip_range` workload default berbeda dari management (dokumen memakai contoh yang sama).

## Idempotensi

- Container registry, htpasswd, dan cert tidak dibuat ulang bila sudah ada.
- Container Nexus, blob store, repository, role, dan user hanya dibuat bila belum ada. Password user yang sudah
  ada tidak diubah ulang; ganti lewat UI Nexus bila vault berubah.
- `docker load` dan `nkp push bundle` memakai marker di `~/nkp/.markers/`. Hapus marker untuk push ulang.
- `nkp create cluster` dilewati bila `~/nkp/<cluster>.conf` sudah ada. Bila create gagal di tengah jalan,
  bersihkan dulu sisa bootstrap/VM (`nkp delete bootstrap`, hapus VM di Prism) sebelum menjalankan ulang.
