
Piso 1: Install Mysql
```
sudo apt update
sudo apt install mysql-server
```
Paso 2: copiar lo siguiente en : `/etc/mysql/conf.d/mysqld.cnf`

```
[mysqld]
sql_mode=ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION
optimizer_switch='block_nested_loop=off'
```

reiniciar el servicio:
```
sudo systemctl restart mysql
```

Paso 3. Instalacion de ElasticSearch

Asegurarse que java esta instalado:
```
sudo apt install openjdk-11-jre-headless apt-transport-https software-properties-common
```

Proceder a la instalacion de ElasticSearch
```
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo gpg --dearmor -o /usr/share/keyrings/elasticsearch-keyring.gpg
```
agregar el repositorio:
```
echo "deb [signed-by=/usr/share/keyrings/elasticsearch-keyring.gpg] https://artifacts.elastic.co/packages/oss-6.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-6.x.list
```
Ready to be installed. Run:
```
sudo apt update
sudo apt install -y elasticsearch-oss
```

si no funciona ejecutar:
```
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-6.8.23.deb
sudo dpkg -i elasticsearch-6.8.23.deb
sudo systemctl enable elasticsearch
sudo systemctl start elasticsearch
```

Iniciar el servicion ciando el sistema se bootee:
```
sudo systemctl enable elasticsearch
sudo systemctl start elasticsearch
```

Paso 4: PHP

Actualizar la lista de paquetes:
```
sudo apt update && sudo apt upgrade -y
```

Instala PHP 8.3 con los módulos que necesitas

```
sudo apt install -y php8.3 php8.3-common php8.3-cli php8.3-curl php8.3-ldap php8.3-mysql \
php8.3-opcache php8.3-readline php8.3-xml php8.3-mbstring php8.3-xsl php8.3-zip php-apcu
```
 opcional:
 ```
 sudo apt install php-memcache
```

Verifica la versión
```
php -v
```
la documentacion de Atom v2.9 indica que debe de instalarse php 8.3
asi que se peude switchear con este comando:

```
sudo update-alternatives --config php
```

asegurarse tambien que la versionde ajava debe er la: java-1.11.0-openjdk-amd64

Para eso verificarlo con el siguiente comando:

```
sudo update-java-alternatives -l
```
![[Pasted image 20250916152151.png]]

Otros Paquetes:
```
sudo apt install --no-install-recommends fop libsaxon-java
```




**Paso 5: Descargar Atom**

Descargar el codigo de:
Opcion: Download the tarball
```
wget https://storage.accesstomemory.org/releases/atom-latest.tar.gz
sudo mkdir /var/www/html/atom

sudo tar xzf atom-latest.tar.gz -C /var/www/html/atom --strip 1
```

o

Opcion2: Check out the code from our git repository
```
sudo apt install git
cd /var/www/html/
sudo git clone -b stable/2.9.x http://github.com/artefactual/atom.git /var/www/html/
```

instalar composer:

primero instlaar las dependencias
```
sudo apt update
sudo apt install -y php-cli unzip curl php-mbstring php-xml php-curl git
```
descarga composer
```
cd ~
curl -sS https://getcomposer.org/installer -o composer-setup.php
```
instalar composer globalmente:
```
sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer
```
verificar la instalacion:
```
composer --version
```

```
sudo composer install --no-dev
```

Paso 6. Bootstrap

Para las ultimas versiones de atom necesitamos compilar con npm asi intalamos lo siguiente:
```
cd var/www/html/atom
sudo apt install npm
sudo npm install
sudo npm run build
```

y para compilar temas antiguos usar:
```
var/www/html/atom
sudo apt install npm make
sudo npm install -g "less@<4.0.0" n
sudo n stable
sudo npm install
sudo npm run build
sudo make -C /usr/share/nginx/atom/plugins/arDominionPlugin
sudo make -C /usr/share/nginx/atom/plugins/arArchivesCanadaPlugin
sudo rm -rf node_modules
```

Paso 7. Base de datos

```
sudo mysql -h localhost -u root -p -e "CREATE DATABASE atom CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;"
```

para cambiarle la contraseña a necesidad usar:
```
sudo mysql -u root -p
```
luego en la consola hacer lo siguiente:
```
ALTER USER 'atom'@'localhost' IDENTIFIED BY '123456';
FLUSH PRIVILEGES;
```
se puede probar la conexion con la contraseña creada.
```
mysql -u atom -p
# Ingresa: 123456
```

Paso 8. Correr el instalador

```
cd /var/www/html/atom
sudo composer install
sudo php symfony tools:install
```
llenar los espacion asi:
![[Pasted image 20250916160757.png]]

Paso 7. Configuracion del Sevidor 
```
sudo chown -R www-data:www-data /var/www/html/atom
```

Paso 8. PHP-FPM
```
sudo apt install php-fpm
```

Paso 8. NGiNX



server {
    listen 80;
    server_name atom-test.minsalud.gob.bo;  # Cambiado a tu dominio

    root /var/www/html/atom;   # Carpeta pública de AtoM
    index index.php index.html index.htm;

    access_log /var/log/nginx/atom_access.log;
    error_log /var/log/nginx/atom_error.log;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;  # Ajusta la versión PHP si es necesario
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
************        include fastcgi_params;
    }

    location ~ /\.ht {
        deny all;
    }
}
```