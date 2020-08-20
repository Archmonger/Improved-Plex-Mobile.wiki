# Main Nginx configuration File
_DISCLAIMER: In order to maintain this project through Plex updates, our sample connfiguration file injects CSS and Javascript directly from this repository. If you do not feel comfortable trusting this repository to not contain malicious changes, you have several options. For example, you can fork this repository, enable Github Pages, and change the subfilter links to your fork. Alternatively, you can selfhost our files on your webserver._
#### Simplified nginx.conf file with SSL and slight performance optimizations. Pay attention to _EDIT THIS LINE_ markers.
```nginx
# Name of the user account Nginx runs as
user abc;

# Automatically create one worker per CPU core
worker_processes auto;

# Create a file that contains the process ID
pid /run/nginx.pid;
include /etc/nginx/modules/*.conf;

events {
    # Maximum number of connections allowed per worker
    worker_connections 768;

    # Allow the web server to communicate with multiple clients at once instead of round-robin
    multi_accept on;
}

http {
    # Change how nginx buffers and reads files (for browser compatibility)
    sendfile on;

    # Time to wait until a zombied connection is killed
    keepalive_timeout 65;

    # Increases the size of the hash table
    types_hash_max_size 2048;
    proxy_headers_hash_bucket_size 512;

    # Linux/FreeBSD speed optimizations
    tcp_nopush on;
    tcp_nodelay on;

    # Setting up content types
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    # Create log files
    access_log /config/log/nginx/access.log;
    error_log /config/log/nginx/error.log;

    # Data Compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1000;
    gzip_proxied any;
    gzip_types text/plain text/css text/xml application/xml text/javascript application/x-javascript image/svg+xml;
    gzip_disable "MSIE [1-6]\.";

    # Redirect to force encrypted traffic
    server {
        listen 80 http2 default_server;
        listen [::]:80 default_server;
        server_name _;
        return 301 https://$host$request_uri;
    }

    # Configure the server to forward Plex to plex.myserver.com
    server {
        # Configure Nginx myserver.com. Use SSL traffic.
        listen 443 ssl http2;
        include ssl.conf;
        #      <<<<<< EDIT THIS LINE >>>>>>
        server_name myserver.com;

        location / {
            include websockets.conf;
            include reverse_proxy.conf;
            include plex_headers.conf;

            # Fixes a bug where you get permission issues when accessing the web dashboard
            if ($http_x_plex_device_name = '') {
                rewrite ^/$ https://$http_host/web/index.html;
            }

            # Add Improved Plex Mobile to all web requests
            proxy_set_header Accept-Encoding "";
            sub_filter '</head>' '<link rel="stylesheet" type="text/css" href="https://archmonger.github.io/Improved-Plex-Mobile/plex_mobile.css"> </head>';
            sub_filter '</body>' '<script language="javascript" src="https://archmonger.github.io/Improved-Plex-Mobile/plex_mobile.js"></script> </body>';
            sub_filter_once on;

            # Reverse proxy your Plex server's internal IP address
            #          <<<<<< EDIT THIS LINE >>>>>>
            proxy_pass https://192.168.1.200:32400/;
        }

    }
}

daemon off;
```

# Additional Configuration Files
This is a list of the contents used within each respective configuration file.

## websockets.conf
#### Allows for websocket communication over the reverse proxy
```nginx
proxy_http_version 1.1;
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
```

## reverse_proxy.conf
#### Set headers that will allow communication to be forwarded properly
```nginx
proxy_set_header Host $host:$server_port;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
proxy_set_header X-Forwarded-Server $host:$server_port;
proxy_set_header X-Forwarded-Host $host:$server_port;
proxy_set_header X-Scheme $scheme;
proxy_set_header X-Real-IP $remote_addr;
proxy_pass_request_headers on;
proxy_redirect http:// $scheme://;
```

## plex_headers.conf
#### Set headers that Plex may use (to reduce any potential errors)
```nginx
proxy_set_header X-Plex-Client-Identifier $http_x_plex_client_identifier;
proxy_set_header X-Plex-Device $http_x_plex_device;
proxy_set_header X-Plex-Device-Name $http_x_plex_device_name;
proxy_set_header X-Plex-Platform $http_x_plex_platform;
proxy_set_header X-Plex-Platform-Version $http_x_plex_platform_version;
proxy_set_header X-Plex-Product $http_x_plex_product;
proxy_set_header X-Plex-Token $http_x_plex_token;
proxy_set_header X-Plex-Version $http_x_plex_version;
proxy_set_header X-Plex-Nocache $http_x_plex_nocache;
proxy_set_header X-Plex-Provides $http_x_plex_provides;
proxy_set_header X-Plex-Device-Vendor $http_x_plex_device_vendor;
proxy_set_header X-Plex-Model $http_x_plex_model;
proxy_set_header Referer $server_addr;
proxy_set_header Origin $server_addr;
```

## ssl.conf
#### Configuration values required to use SSL.
```nginx
# Set the SSL certificate files
ssl_certificate /keys/certificate.crt;
ssl_certificate_key /keys/certificate.key;

# Only allow newer SSL protocols (prevent BEAST and POODLE attacks)
ssl_protocols TLSv1.2 TLSv1.3;
```