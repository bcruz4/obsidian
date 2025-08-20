```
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
        include fastcgi_params;
    }

    location ~ /\.ht {
        deny all;
    }
}
```