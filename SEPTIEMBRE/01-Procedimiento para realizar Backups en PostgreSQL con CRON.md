Paso 0: Verificar que cron esté activo
```
systemctl status cron`
```
Si no esta activo:
```
sudo systemctl enable --now cron
```

Paso 1. Crear una carpeta en el directorio de preferencia
```
mkdir /srv/backups/postgresql/<tu-base>
```
Asegurarse de que el directorio de backups exista y tenga permisos correctos.

Ya lo haces en tu paso 3, pero también conviene crear el directorio padre si no existe y permitir que `postgres` pueda crear archivos dentro:

```
sudo mkdir -p /srv/backups/postgresql/sirh-backups
sudo chown -R postgres:postgres /srv/backups/postgresql
sudo chmod 700 /srv/backups/postgresql
```

Paso 2. Dentro de la carpeta 'tu base' crea el script que se encargara de sacar las copias
```
sudo nano /srv/backups/postgresql/<tu-base>/<tu-script.sh>
```
Probar el script manualmente
```
sudo -u postgres /srv/backups/postgresql/sirh-backups.sh
```

Ejemplo básico:
```
#!/bin/bash

LOG="/srv/backups/postgresql/sirh-backup.log"

echo "=== Backup iniciado en $(date) ===" >> "$LOG"

# Variables
PG_BIN="/usr/bin/pg_dump"
PG_HOST="10.0.8.239"
PG_PORT="5432"
PG_DATABASE="BDSirh"
PG_USER="postgres"
PGPASSWORD="Mu\$ic4Ligera232BD"
export PGPASSWORD

# Fecha y hora formateada para el nombre del archivo
FECHAYHORA=$(date +"%Y-%m-%d_%H-%M-%S")

# Ruta de destino del backup (local en este servidor)
DESTINO="/srv/backups/postgresql/sirh-backups"
PG_FILENAME="backup_${PG_DATABASE}_${FECHAYHORA}.backup"

# Crear el directorio si no existe
mkdir -p "$DESTINO"

# Ejecutar respaldo
"$PG_BIN" -h "$PG_HOST" -p "$PG_PORT" -U "$PG_USER" \
  --format=custom -b -f "$DESTINO/$PG_FILENAME" "$PG_DATABASE"

if [ $? -eq 0 ]; then
    echo "✅ Backup realizado con éxito en: $DESTINO/$PG_FILENAME" >> "$LOG"
else
    echo "❌ Error al realizar el backup en $(date)" >> "$LOG"
fi

echo "=== Backup finalizado en $(date) ===" >> "$LOG"
echo "" >> "$LOG"

```

Paso 3. Darle permisos al usuario postgres de tener acceso a esa carpeta tanto de escritura como de lectura
```
sudo chown -R postgres:postgres /srv/backups/postgresql/sirh-backups
sudo chmod 700 /srv/backups/postgresql/sirh-backups
```
Nota: Con esto solo Postgres puede ingresar a la carpeta

Crear el log si no existe y asignarle permisos
```
sudo touch /srv/backups/postgresql/sirh-backup.log
sudo chown postgres:postgres /srv/backups/postgresql/sirh-backup.log
sudo chmod 664 /srv/backups/postgresql/sirh-backup.log
```

Paso 4: Crea un archivo fijo que se encargara de recopilar los logs 
```
/srv/backups/postgresql/sirh-backup.log
```

Paso 5: Con el Perfil de postgres crea el cron
```
sudo -u postgres crontab -e
```
Agregar al final:
```
0 7 * * * /srv/backups/postgresql/sirh-backups.sh >> /srv/backups/postgresql/sirh-backup.log 2>&1
0 0 * * * /srv/backups/postgresql/sirh-backups.sh >> /srv/backups/postgresql/sirh-backup.log 2>&1
0 20 * * * /srv/backups/postgresql/sirh-backups.sh >> /srv/backups/postgresql/sirh-backup.log 2>&1
```
verificar con:
```
sudo -u postgres crontab -l
```
