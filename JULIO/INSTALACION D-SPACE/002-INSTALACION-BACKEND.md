	URL: https://www.youtube.com/watch?v=VowiAXsFwpI

![[Pasted image 20250725095156.png]]

Paso 1 - Update & Upgrade Ubuntu
`sudo apt update`
`sudo apt upgrade`

Paso 2 - Install Git
`sudo add-apt-repository ppa:git-core/ppa`
`sudo apt update; apt install git`
`git --version`

Paso 3 - Install OpenJDK 17, Apache Ant
`sudo apt install openjdk-17-jdk ant`
`java -version` 
`ant -version`

Paso 4 - Install Apache Maven Last Version
`wget https://dlcdn.apache.org/maven/maven-3/3.9.9/binaries/apache-maven-3.9.9-bin.tar.gz`
ó
`wget https://archive.apache.org/dist/maven/maven-3/3.9.9/binaries/apache-maven-3.9.9-bin.tar.gz`

`sudo tar xf apache-maven-3.9.9-bin.tar.gz -C /opt`
`sudo ln -s /opt/apache-maven-3.9.9 /opt/maven`

Luego editar el archivo .bashrc
```
sudo gedit ~/.bashrc #si no corre el comando probar con instalarlo: sudo apt install gedit o solo abrirlo con nano si se esta en el servidor

nano ~/.bashrc
```

Insertar en la parte Final

```
export M2_HOME=/opt/maven
export PATH=${M2_HOME}/bin:${PATH}
```     

Guardar, Salir y luego ejecutar: `source ~/.bashrc`
`mvn -version #para saber la verison de maven`

Paso 5 - Instalar PostgreSQL
```
wget --quiet -0 - https://www.postgresql.org/media/keys/ACC4CF8.asc | sudo apt-key add -
```
 Ó
```
 curl -fsSL https://www.postgresql.org/media/keys/ACCC4CF8.asc | gpg --dearmor | sudo tee /usr/share/keyrings/postgresql.gpg > /dev/null
```

luego:
```
echo "deb http://apt.postgresql.org/pub/repos/apt jammy-pgdg main" | sudo tee /etc/apt/sources.list.d/pgdg.list
```
`sudo apt update`

```
sudo apt-get install postgresql postgresql-client postgresql-contrib libpostgresql-jdbc-java -y
```

```
psql -V psql #ara saber la version de postgres
```

Paso 6 - Configurar DSpace database, pgcrypto extension in PostgreSQL 

```
sudo su postgres
cd /etc/postgresql/16/main #ubicarse en la version de postgres instalado
```

Creando usuario DSpace:
```
createuser --username=postgres --no-superuser --pwprompt dspace # COntraseña ejem: 1234589
```

```
createdb --username=postgres --owner=dspace --encoding=UNICODE --template=template0 dspace
```

```
psql --username=postgres dspace -c "CREATE EXTENSION pgcrypto;"
```
```
exit #para volver a root
```

Paso 7 -  Permitir DSpace en localhost
```
sudo gedit /etc/postgresql/16/main/pg_hba.conf #usar nano en su lugar

copiar y pegar (debe quedar asi):
# TYPE  DATABASE        USER            ADDRESS                 METHOD
local all dspace md5

```

```
sudo /etc/init.d/postgresql restart
```

or 
```
sudo systemctl restart postgresql.service
```

Paso 8 - Configurar DSpace user and Password & Create DSpace Directory an ownership

```
sudo useradd -m dspace
sudo passwd dspace
sudo mkdir /dspace
sudo chown dspace /dspace #cambia de propietario la carpeta al usuaio dspace
sudo mkdir /build
sudo chmod -R 777 /build
```

Paso 9 - Crear 'solr directory' en opt and change directori owner to DSpce user

```
sudo mkdir /opt/solr-8.11
cd /opt/solr-8.11
sudo chown -R dspace:dspace /opt/solr-8.11
wget -c https://downloads.apache.org/lucene/solr/8.11.3/solr-8.11.3.tgz
```

si no funciona usar:
```
wget -c https://archive.apache.org/dist/lucene/solr/8.11.3/solr-8.11.3.tgz
```

```
tar xvf solr-8.11.3.tgz
cp -rf /opt/solr-8.11/solr-8.11.3/* /opt/solr-8.11/
rm -rf solr-8.11.3 solr-8-11-3.tgz
/opt/solr-8.11/bin/solr start -force #inicia el solr
/opt/solr-8.11/bin/solr status

```

probar ingresando al siguiente link: http://localhost:8983/solr
___________________________________________________________
Paso 8 - Download nand extract DSpace Sources in buid directory

```
cd /build
wget https://github.com/DSpace/DSpace/archive/refs/tags/dspace-8.0.tar.gz
tar zxvf dspace-8.0.tar.gz
```

Paso 9 - Build DSpace in build directory

```
cd /build/DSpace-dspace-8.0
mvn -U package #leer la 'Nota' y volver al paso siguiente
cd  dspace/target/dspace-installer
sudo ant fresh_install
```
![[Pasted image 20250728171817.png]]

**Nota.**  A veces la version de java no esta por defecto en la version 17.0.15, par alo cual, lo que se deber de hacer es (si ya lo tenemos instaldo) correr:
```
sudo update-alternatives --config java
```
y elegir la version de java (e.g. 0)
![[Pasted image 20250728103837.png]]
luego verificarlo con: 
```
java -version
```
y hacer correr una vez mas:
```
mvn -U package
```
Paso 10 - Install Tomcat-10, set enviroment variables, copy dspace webaspps tomcat  webaspps 
**Nota**: Correrlo saliendo en el usuario /home/{tu_perfil}
```
wget https://dlcdn.apache.org/tomcat/tomcat-10/v10.1.28/bin/apache-tomcat-10.1.28.tar.gz 
```
ó:
```
wget -c https://archive.apache.org/dist/tomcat/tomcat-10/v10.1.28/bin/apache-tomcat-10.1.28.tar.gz
```

```
tar -xvzf apache-tomcat-10.1.28.tar.gz
sudo mv apache-tomcat-10.1.28 /opt/tomcat
sudo rm apache-tomcat-10.1.28.tar.gz
```

```
sudo nano /etc/profile 
```

Copiar esto al final del archivo:

```
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export CATALINA_HOME=/opt/tomcat
```
Luego:

```
sudo cp -R /dspace/webapps/* /opt/tomcat/webapps*
ó
sudo cp -R /dspace/webapps/. /opt/tomcat/webapps/
```

Paso 11 - Configurar Tomcat com oServicio (auto-start & stop)

```
sudo nano /etc/init.d/tomcat
```
(Copiar y pegar, y guardar below script line 77-101 on an empty text file)
```
#bin/bash
### BEGIN INIT INFO
# Provides: tomcat
# Required-Start: $network
# Required-Stop: $network
# Default-Start: 2 3 4 5
# Default-Stop: 0 1 6
# Short-Description: Start/Stop Tomcat server
### END INIT INFO

PATH=/sbin:/bin:/usr/sbin:/usr/bin

start(){
        sh /opt/tomcat/bin/startup.sh
}

stop(){
        sh /opt/tomcat/bin/shutdown.sh
}

case $1 in
        start|stop) $1;;
        restart) stop; start;;
        *) echo "Run as $0 <start|stop|restart>"; exit 1;;
esac

```


Nota: Ejecutar los siguientes comandos paso por paso.
```
sudo chmod +x /etc/init.d/tomcat
sudo update-rc.d tomcat defaults
sudo service tomcat start
systemctl daemon-reload
sudo systemctl restart tomcat.service
```

Paso 12 - Copiar DSpace Solr apps to Solr Configsets and set permission
```
sudo cp -R /dspace/solr/. /opt/solr-8.11/server/solr

sudo chown -R dspace:dspace /opt/solr-8.11/server/solr/configsets/
```

Paso 13 - Set java and tomcat home
```
sudo nano /etc/profile
```
y copia estas lineas despues:
```
export JAVA_HOME=/usr/lib/jvm/java/java-17-openjdk-amd64
export CATALINA_HOME=/opt/tomcat
```
Guardar y cerrar. Luego...

```
systemctl daemon-reload
sudo systemctl restart tomcat.service
```

Paso 14 - Create DSpace administrador (antes de ejecutar este paso ejecutar el Paso 9)
```
sudo /dspace/bin/dspace create-administrator
dspace@localhost
dspace
dspace
y 
any password & confirm #Puede ser 123456789
```

Paso 15 - Restart all services
```
sudo systemctl restart postgresql.service
/opt/solr-8.11/bin/solr stop -force
/opt/solr-8.11/bin/solr start -force
sudo systemctl restart tomcat.service
```

Paso 16 - Start DSpace 7 backend in Web

```
http://localhost:8080/server
```
ó
```
http://localhost:8080/server/#/server/api
```

```
Usuario: dspace@local
Pass: 123456789
```

Paso 17 - Conectando Frontend con Backend
```
sudo nano /opt/dspace-8-angular/config/config.yml
```

Reemplazar por estos datos:
```
rest:
ssl: false
host: localhost
port: 8080
nameSpace: /server
```

Paso 18 - Inicia Yarn
```
cd /opt/dspace-8-angular
yarn build:prod
```

Paso 19 - Instalacion de Pm2 para Dspace Frontend

```
1️⃣ Instalar PM2 globalmente
sudo npm install -g pm2
pm2 -v #verificacion de instalacion
```

```
cd /opt/dspace-8-angular #ingresa a la carpeta donde se iniciara 
pm2 start node --name dspace-frontend -- dist/server/main.js
pm2 save
```

Opcional:
```
pm2 startup systemd #ejecutar este comando para guardar la configuracion y se encienda con el sistema
```

```
http://localhost:4000/home #probar ingresando a este link
```