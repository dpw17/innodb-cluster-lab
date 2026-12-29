# Setup MySQL InnoDB Cluster 3 Node

Dokumentasi lab : InnoDB Cluster (Single-Primary) dengan MySQL Router di Oracle Linux 8, MySQL 8.0.30.

## Topologi

| Hostname        | IP Host-Only  | Peran awal      |
| --------------- | ------------- | --------------- |
| OL8-Router      | 192.168.56.10 | MySQL Router    |
| OL8-MySQL-Node1 | 192.168.56.11 | Primary (R/W)   |
| OL8-MySQL-Node2 | 192.168.56.12 | Secondary (R/O) |
| OL8-MySQL-Node3 | 192.168.56.13 | Secondary (R/O) |

> Ganti `<PASSWORD_ROOT>` dan `<PASSWORD_CLUSTER>` dengan password Anda sendiri.

---

## A. Persiapan Node (jalankan di Node 1, 2, dan 3)

### 1. Atur file hosts

```bash
sudo nano /etc/hosts
```

```
192.168.56.11 ol8-mysql-node1
192.168.56.12 ol8-mysql-node2
192.168.56.13 ol8-mysql-node3
```

Pastikan antar node saling terhubung (`ping ol8-mysql-node2`, dan seterusnya).

![Hosts dan ping](images/01-hosts.png)

### 2. Instal MySQL Server

```bash
sudo mkdir -p /software/mysqlserver /software/mysqlshell
```

Salin bundle MySQL Server ke `/software/mysqlserver` dan RPM MySQL Shell ke `/software/mysqlshell`, lalu:

```bash
cd /software/mysqlserver
sudo tar -xvf mysql-8.0.30-1.el8.x86_64.rpm-bundle.tar
sudo dnf install -y \
  mysql-community-common-8.0.30-1.el8.x86_64.rpm \
  mysql-community-client-plugins-8.0.30-1.el8.x86_64.rpm \
  mysql-community-libs-8.0.30-1.el8.x86_64.rpm \
  mysql-community-client-8.0.30-1.el8.x86_64.rpm \
  mysql-community-icu-data-files-8.0.30-1.el8.x86_64.rpm \
  mysql-community-server-8.0.30-1.el8.x86_64.rpm

sudo systemctl enable --now mysqld
sudo systemctl status mysqld
```

![Status mysqld](images/02-mysqld.png)

### 3. Ganti password root

```bash
sudo grep 'temporary password' /var/log/mysqld.log
mysql -u root -p
```

```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY '<PASSWORD_ROOT>';
```

### 4. Instal MySQL Shell

```bash
cd /software/mysqlshell
sudo dnf install -y mysql-shell-8.0.30-1.el8.x86_64.rpm
mysqlsh --version
```

![Versi MySQL Shell](images/03-mysqlsh.png)

### 5. Atur SELinux dan firewall

Ubah `SELINUX=enforcing` menjadi `SELINUX=permissive`:

```bash
sudo nano /etc/selinux/config
sudo systemctl disable --now firewalld
sudo reboot
```

> Pengaturan ini hanya untuk lab. Di produksi, biarkan keduanya aktif dan buka port yang diperlukan saja.

![SELinux dan firewall](images/04-selinux-firewall.png)

### 6. Buat user cluster

Lakukan **sebelum** GTID diaktifkan (langkah 7).

```sql
CREATE USER 'innodb'@'%' IDENTIFIED WITH mysql_native_password BY '<PASSWORD_CLUSTER>';
GRANT ALL PRIVILEGES ON *.* TO 'innodb'@'%' WITH GRANT OPTION;
FLUSH PRIVILEGES;
```

![User cluster](images/05-user-cluster.png)

### 7. Konfigurasi `/etc/my.cnf`

```bash
sudo nano /etc/my.cnf
```

Tambahkan di bagian bawah. `server_id` harus unik: Node1 = `1`, Node2 = `2`, Node3 = `3`.

```ini
# InnoDB Cluster
server_id=1
log_bin=mysql-bin
binlog_format=ROW
gtid_mode=ON
enforce_gtid_consistency=ON
binlog_transaction_dependency_tracking=WRITESET
```

```bash
sudo systemctl restart mysqld
```

Verifikasi:

```sql
SHOW VARIABLES WHERE Variable_name IN
('server_id','gtid_mode','enforce_gtid_consistency','log_bin');
```

![Verifikasi konfigurasi](images/06-variables.png)

---

## B. Membuat Cluster

### 8. Cek konfigurasi tiap instance

Jalankan `mysqlsh` di masing-masing node, sesuaikan nomor node-nya:

```js
\connect innodb@ol8-mysql-node1:3306
dba.checkInstanceConfiguration()
```

![Check instance](images/07-check-instance.png)

### 9. Buat cluster dan tambahkan node (dari Node 1)

```js
\connect innodb@ol8-mysql-node1:3306
var cluster = dba.createCluster("DC_Cluster");
cluster.addInstance("innodb@ol8-mysql-node2:3306");
cluster.addInstance("innodb@ol8-mysql-node3:3306");
```

Jika diminta memilih metode recovery untuk node baru, pilih **Clone** (data di node tersebut akan ditimpa).

![Add instance](images/08-add-instance.png)

### 10. Cek status cluster

```js
cluster.status();
```

Hasil yang diharapkan:

```
"status": "OK",
"statusText": "Cluster is ONLINE and can tolerate up to ONE failure.",
"topologyMode": "Single-Primary"
```

![Status cluster](images/09-cluster-status.png)

---

## C. MySQL Router (di OL8-Router)

### 11. Atur file hosts

Tambahkan tiga baris yang sama seperti langkah 1 ke `/etc/hosts`.

### 12. Instal MySQL Router dan client

```bash
sudo dnf install -y https://repo.mysql.com/mysql80-community-release-el8-1.noarch.rpm
sudo rpm --import https://repo.mysql.com/RPM-GPG-KEY-mysql-2022
sudo dnf module disable -y mysql
sudo dnf install -y mysql-router-community-8.0.30 mysql-community-client
mysqlrouter --version
```

![Versi Router](images/10-router-version.png)

### 13. Bootstrap dan aktifkan Router

```bash
sudo mysqlrouter --bootstrap innodb@ol8-mysql-node1:3306 --user=mysqlrouter
sudo systemctl enable --now mysqlrouter
sudo systemctl status mysqlrouter
```

![Status Router](images/11-router-status.png)

### 14. Tes koneksi lewat Router

```bash
mysql -u innodb -p -h 127.0.0.1 -P 6446
```

```sql
SELECT @@hostname;
```

Port `6446` (R/W) mengarah ke node primary.

![Tes koneksi](images/12-router-test.png)

---

## D. Tambahan

### Samakan batas koneksi (Node 1, 2, 3)

```sql
SET PERSIST max_connections = 200;
SHOW GLOBAL VARIABLES LIKE 'max_connections';
```

![max_connections](images/13-max-connections.png)

### Menyalakan kembali setelah semua node dimatikan

```js
\connect innodb@ol8-mysql-node1:3306
var cluster = dba.rebootClusterFromCompleteOutage();
cluster.status();
```
