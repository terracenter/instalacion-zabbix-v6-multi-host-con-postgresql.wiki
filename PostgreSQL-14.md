1. Instalación del PostgreSQL desde los repositorios
   1. Instalar herramientas (paquete requeridos)
      ```bash
       sudo apt-get -y install gnupg2 wget
       ```
   2. Añadir los repositorios
      ```bash
      wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add - echo "deb http://apt.postgresql.org/pub/repos/apt/ `lsb_release -cs`-pgdg main" |sudo tee  /etc/apt/sources.list.d/pgdg.list
      ```
   3. Actualizar lista de paquetes 
     ```bash
     sudo apt update
     ```
   4. Instalación del PostgreSQL Server y cliente cli
      ```bash
      sudo apt -y install postgresql-14 postgresql-client-14
      ```
   5. Iniciar el motor de base de datos
      ```bash
      sudo pg_ctlcluster 14 main start
      ```
   6. Creación de usuario de trabajo y usuario zabbix
   ```bash
sudo su -c "createuser -s $USER" postgres
sudo su -c "createuser  -d -P -R -S zabbix_user" postgres
clave:  claveDelUsuarioZabbixPostgres
```
   7. Partición del datos (tablespaces) postgres para Zabbix
    - Ubicar el disco o la pratición
	```bash
       sudo lsblk
```
**sdb**              8:16   0  **400G**  0 **disk**
    -  Instalar herramientas (paquete requeridos)
	```bash
sudo apt install parted
```