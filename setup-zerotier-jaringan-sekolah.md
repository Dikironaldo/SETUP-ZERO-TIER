# Setup ZeroTier — Akses Remote Jaringan Sekolah

Dokumentasi setup ZeroTier untuk akses remote ke jaringan sekolah (`172.16.1.0/24`) tanpa IP publik dan tanpa VPS, menggunakan LXC sebagai gateway di Proxmox.

---

## Arsitektur

```
[Device Remote: Laptop/HP]
        |
   ZeroTier Tunnel (relay gratis ZeroTier)
        |
[LXC zerotier-gw — 172.16.1.200]
   IP Forwarding + iptables MASQUERADE
        |
[Jaringan Sekolah 172.16.1.0/24]
   termasuk Proxmox Host (172.16.1.254)
```

| Komponen | Nilai |
|---|---|
| Network ID | `f3797ba7a8f44660` |
| Network Name | `server-lab-4` |
| Gateway LXC | `zerotier-gw` (CTID 100) |
| IP Lokal Gateway | `172.16.1.200/24` |
| IP ZeroTier Gateway | `10.52.100.171/24` |
| Subnet Sekolah | `172.16.1.0/24` |
| Akun Admin | `vpnhentai32@gmail.com` |

---

## A. Setup Gateway (LXC di Proxmox)

Lakukan sekali saja di Proxmox host (PVE 01 — `172.16.1.254`).

### 1. Buat LXC Debian 12

```bash
pveam update
pveam download local debian-12-standard_12.12-1_amd64.tar.zst

pct create 100 local:vztmpl/debian-12-standard_12.12-1_amd64.tar.zst \
  --hostname zerotier-gw \
  --memory 512 \
  --cores 1 \
  --rootfs data-sda:4 \
  --net0 name=eth0,bridge=vmbr0,ip=172.16.1.200/24,gw=172.16.1.1 \
  --ostype debian \
  --unprivileged 1 \
  --password Admin1234
```

### 2. Tambahkan TUN Device

```bash
echo 'lxc.cgroup2.devices.allow: c 10:200 rwm' >> /etc/pve/lxc/100.conf
echo 'lxc.mount.entry: /dev/net/tun dev/net/tun none bind,create=file' >> /etc/pve/lxc/100.conf
pct start 100
```

### 3. Install ZeroTier di Dalam LXC

```bash
pct enter 100
curl -s https://install.zerotier.com | bash
```

### 4. Join Network & Aktifkan IP Forwarding

```bash
zerotier-cli join f3797ba7a8f44660

echo 'net.ipv4.ip_forward = 1' >> /etc/sysctl.conf
sysctl -p
```

### 5. Setup iptables (Masquerade & Forwarding)

Cek dulu nama interface ZeroTier yang muncul (biasanya `ztxxxxxxxx`):

```bash
ip a | grep zt
```

Lalu jalankan (ganti `ztktiy7yoi` jika nama interface berbeda):

```bash
apt install -y iptables iptables-persistent

iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
iptables -A FORWARD -i ztktiy7yoi -o eth0 -j ACCEPT
iptables -A FORWARD -i eth0 -o ztktiy7yoi -j ACCEPT

netfilter-persistent save
```

### 6. Approve Device di Dashboard

1. Buka [https://central.zerotier.com](https://central.zerotier.com)
2. Masuk ke Network `f3797ba7a8f44660`
3. Tab **Member Devices** → pastikan `zerotier-gw` statusnya **Authorized**

---

## B. Setup Device Baru (Client)

Lakukan setiap kali mau menambahkan device baru (laptop, HP, dst).

### 1. Install ZeroTier

**Linux:**
```bash
curl -s https://install.zerotier.com | bash
```

**Windows / macOS / Android / iOS:**
Download dari [https://www.zerotier.com/download](https://www.zerotier.com/download)

### 2. Join Network

```bash
sudo zerotier-cli join f3797ba7a8f44660
```

### 3. Approve di Dashboard

Buka [https://central.zerotier.com](https://central.zerotier.com) → Network `f3797ba7a8f44660` → Member Devices → klik **Authorize** pada device baru.

### 4. Tambahkan Route Manual

ZeroTier Central versi gratis **tidak punya fitur Managed Routes otomatis**, jadi setiap device perlu route manual ke jaringan sekolah:

```bash
sudo ip route add 172.16.1.0/24 via 10.52.100.171
```

### 5. (Opsional, Linux) Jadikan Route Permanen

Supaya tidak perlu jalankan manual setiap reconnect, gunakan systemd service.

**Buat script:**
```bash
sudo nano /usr/local/bin/zt-route.sh
```

Isi:
```bash
#!/bin/bash
GW_IP="10.52.100.171"
SCHOOL_NET="172.16.1.0/24"

sleep 5

if ! ip route show | grep -q "$SCHOOL_NET via $GW_IP"; then
    ip route add $SCHOOL_NET via $GW_IP
    echo "$(date): Route added - $SCHOOL_NET via $GW_IP" >> /var/log/zt-route.log
fi
```

```bash
sudo chmod +x /usr/local/bin/zt-route.sh
```

**Buat systemd service:**
```bash
sudo nano /etc/systemd/system/zt-route.service
```

Isi:
```ini
[Unit]
Description=Auto add ZeroTier route to school network
After=network-online.target zerotier-one.service
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/zt-route.sh
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

**Aktifkan:**
```bash
sudo systemctl daemon-reload
sudo systemctl enable zt-route.service
sudo systemctl start zt-route.service
```

### 6. Test Koneksi

```bash
ping -c3 172.16.1.1      # Gateway sekolah
ping -c3 172.16.1.254    # Proxmox PVE 01
```

> **Catatan:** Test harus dilakukan dari jaringan yang **berbeda** dengan jaringan sekolah (misal pakai hotspot HP), karena kalau masih satu jaringan, traffic akan lewat jalur lokal langsung, bukan lewat tunnel ZeroTier.

---

## Troubleshooting

| Masalah | Solusi |
|---|---|
| Status `ACCESS_DENIED` di `zerotier-cli listnetworks` | Device belum di-approve di dashboard, atau ke-reject manual sebelumnya. Approve ulang di dashboard. |
| Tidak bisa ping gateway sekolah meski di jaringan berbeda | Cek `ip route show`, pastikan route `172.16.1.0/24 via 10.52.100.171` ada |
| Ping berhasil tapi tetap tidak bisa konek saat masih di jaringan sekolah | Wajar — traffic lewat WiFi/LAN lokal langsung, bukan via tunnel. Tidak ada masalah. |
| Ada **Tailscale** terinstall, route/koneksi jadi aneh | Tailscale ikut mengatur tabel routing. Jalankan `sudo tailscale down` jika tidak dipakai bersamaan |
| Pesan ARP/ICMP "host X unreachable" yang tidak relevan | Sisa ARP cache lama di gateway LXC. Bersihkan dengan `arp -d <ip>` atau restart LXC (`pct stop 100 && pct start 100`) |
| Latency tinggi (ratusan ms) | Wajar bila pakai hotspot seluler (4G) dan/atau koneksi ZeroTier lewat RELAY bukan DIRECT. Cek dengan `zerotier-cli peers` |

---

## Catatan Penting

- **Free plan ZeroTier**: tidak ada batas waktu, tapi fitur **Managed Routes otomatis** terkunci di plan berbayar — makanya setiap device perlu setting route manual.
- Tidak perlu IP publik atau VPS — traffic lewat relay gratis milik ZeroTier (`PLANET` server).
- Kalau mau full otomatis tanpa setting manual per-device, alternatifnya adalah upgrade plan ZeroTier atau pindah ke **Headscale** (butuh VPS).
