server {
    listen 80;
    server_name dspace.local;

    # Frontend (Angular running on port 4000)
    location / {
        proxy_pass http://localhost:4000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    # Backend (DSpace REST API running on port 8080)
    location /server {
        proxy_pass http://localhost:8080/server;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        
        # Recommended for file uploads/downloads
        client_max_body_size 0;
        proxy_http_version 1.1;
        proxy_request_buffering off;
    }
}