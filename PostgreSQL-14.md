# Instalación de PostgreSQL desde los repositorios de la comunidad de PostgreSQL
## Actualización de Debian
```bash
sudo apt update && sudo apt upgrade -y
```
## Instalar la herramienta de protocolo de clave asimétrica
```bash
sudo apt-get -y install gnupg2 
```

## Añadir el repositorio de PostgreSQL para Debian
```bash
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
echo "deb http://apt.postgresql.org/pub/repos/apt/ `lsb_release -cs`-pgdg main" |sudo tee  /etc/apt/sources.list.d/pgdg.list
```

### Actualizar la información del repositorio (paquetes) local 
```bash
sudo apt update
```

### Instalar el servidor de base de datos y el cliente PostgeSQL 14
```bash
sudo apt -y install postgresql-14 postgresql-client-14
```

### Iniciar el servidor (motor) de base de datos
```bash
sudo pg_ctlcluster 14 main start
```
###  Crear los usuarios de trabajo 
#### Usuario de trabajo
```bash
sudo su -c "createuser -s $USER" postgres
```
#### Usuario del Zabbix Server
```bash
sudo su -c "createuser  -d -P -R -S zabbix_user" postgres
clave: 			AlgunaClaveFuerteParaElUsuarioZabboix
```
### Partición (o Disco) para los datos (tablespaces) del Zabbix en PostgreSQL
#### Verificar el disco o partición
```bash
sudo lsblk
```
**sdb              8:16   0  400G  0 disk**

#### Partición LVM
##### Paquete requerido
```bash
sudo apt install parted
```
#### Creación de la partición de datos
```bash
sudo parted -s /dev/sdb mklabel gpt
sudo parted -s /dev/sdb unit mib mkpart primary 1 100%
sudo parted -s /dev/sdb set 1 lvm on
sudo pvcreate /dev/sdb1
sudo vgcreate vg_zb_00 /dev/sdb1
```

#### Crear el disco lvm para tablespace de datos para el Zabbix en postgresql
```bash
sudo lvcreate -L+200G -n zb_data vg_zabbix_0
sudo mkfs.ext4 -E stride=32 -m 0 -O extents,uninit_bg,dir_index,filetype,has_journal,sparse_super /dev/vg_zb_00/zb_data
sudo tune2fs -o journal_data_writeback /dev/vg_zb_00/zb_data
sudo e2fsck -f /dev/vg_zb_00/zb_data 
```

sudo mkdir -p /srv/data_psql_zabbix

sudo mount -t ext4 /dev/vg_zb_00/zb_data /srv/data_psql_zabbix -o  \
noatime,nouser_xattr,noacl,discard,nodelalloc,data=writeback,barrier=0,commit=300,nobh,i_version,inode_readahead_blks=64,errors=remount-ro 

sudo nano /etc/fstab 
# Data PostgreSQL zabbix_user
/dev/vg_zb_00/zb_data /srv/data_psql_zabbix ext4 rw,noatime,errors=remount-ro,nouser_xattr,noacl,commit=300,barrier=0,i_version,nodelalloc,data=writeback,inode_readahead_blks=64,discard 0 0 

sudo mount -a 

sudo chown postgres.postgres /srv/data_psql_zabbix 

# Creación de TABLESPACE para la data de zabbix_user en postsgreSQL 
psql  postgres 

CREATE TABLESPACE zabbix_data OWNER zabbix_user LOCATION '/srv/data_psql_zabbix'; 
CREATE DATABASE "zabbix" OWNER=zabbix_user TABLESPACE=zabbix_data;
\q 

# repositorios Zabbix
wget https://repo.zabbix.com/zabbix/6.0/debian/pool/main/z/zabbix-release/zabbix-release_6.0-4%2Bdebian11_all.deb
sudo dpkg -i zabbix-release_6.0-4+debian11_all.deb
sudo apt update

# Paquetes Zabbix potgreSQL y Agente Zabbix
sudo apt install -y zabbix-sql-scripts zabbix-agent

# Importar el esquema
#######################
zcat /usr/share/zabbix-sql-scripts/postgresql/server.sql.gz |  psql -U zabbix_user -W -h 127.0.0.1 -d zabbix 


# Importing data with Timescale DB
sudo apt install gnupg postgresql-common apt-transport-https lsb-release wget
echo "deb https://packagecloud.io/timescale/timescaledb/debian/ $(lsb_release -c -s) main" | sudo tee /etc/apt/sources.list.d/timescaledb.list
wget --quiet -O - https://packagecloud.io/timescale/timescaledb/gpgkey | sudo apt-key add -
sudo apt update
sudo apt install timescaledb-2-postgresql-14
sudo  timescaledb-tune --quiet --yes


cat /usr/share/zabbix-sql-scripts/postgresql/timescaledb.sql | sudo -u postgres psql zabbix

echo "CREATE EXTENSION IF NOT EXISTS timescaledb CASCADE;" | psql -U zabbix_user -W -h 127.0.0.1 -d zabbix





# Permitir acceso remoto
sudo nvim /etc/postgresql/14/main/postgresql.conf
listen_addresses = '*'

sudo nvim /etc/postgresql/14/main/pg_hba.conf
host    all             all             172.16.9.0/24           md5

sudo systemctl restart postgresql
