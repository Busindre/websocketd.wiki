# SSL offloading (`wss://` to `ws://`)

When NGINX is used as a proxy, it can offload the SSL decryption processing from backend servers.

* domainssl.com (HTTPS webserver with wss links).
* wsbakend.com (HTTP Bakend with websocketd-endpoint).

HTML Page (/usr/share/nginx/html/).

wss link in https://domainssl.com page.
```
var ws = new WebSocket('wss://domainssl.com:444/XX.sh');

```

Nginx Configuration.
```
### HTML Files

server { 

   listen 443 ssl;
   server_name domainssl.com;

   ssl_certificate /etc/nginx/XX.cer;
   ssl_certificate_key /etc/nginx/XX.key;

   location / {
      root /usr/share/nginx/html/;
      allow all;
   }
}

### WSS (front-end) to WS (bakend)

server {

   listen 444 ssl;
   server_name domainssl.com;

   ssl_certificate /etc/nginx/XX.cer;
   ssl_certificate_key /etc/nginx/XX.key;

   location / {
      proxy_pass  http://wsbakend.com:1080;
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";

      # Timeout configuration.
      # proxy_redirect off;
      # proxy_connect_timeout       300;
      # proxy_send_timeout          300;
      # proxy_read_timeout          300;    
   }
}
```


# Load balancing (failover) + SSL offloading (`wss://` to `ws://`).

Like the previous example but load balancing with 4 backend-nodes.

* domainssl.com (HTTPS webserver with wss links).
* LB (backendlb) (HTTP Bakend with websocketd-endpoint): wsbakend.com, wsbakend2.com, wsbakend3.com, wsbakend4.com.

HTML Page (/usr/share/nginx/html/).

```
var ws = new WebSocket('wss://domainssl.com:444/XX.sh');
```
Nginx Configuration.

```
html { 

### Lod balaning with 4 Nodes.

   upstream backendlb {
      server wsbakend.com:1080;
      server wsbakend2.com:1080;
      server wsbakend3.com:4445;
      server wsbakend4.com:5445;
    }


### HTML Files

server { 

   listen 443 ssl;
   server_name domainssl.com;

   ssl_certificate /etc/nginx/XX.cer;
   ssl_certificate_key /etc/nginx/XX.key;

   location / {
      root /usr/share/nginx/html/;
      allow all;
   }
}

### Load balancing (WSS > WS) (4 bakend-nodes).

server {

   listen 444 ssl;
   server_name domainssl.com;

   ssl_certificate /etc/nginx/XX.cer;
   ssl_certificate_key /etc/nginx/XX.key;

   location / {
      proxy_pass  http://backendlb;
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";

      # Timeout configuration.
      # proxy_redirect off;
      # proxy_connect_timeout       300;
      # proxy_send_timeout          300;
      # proxy_read_timeout          300;    
   }
}

}
```

***

# Sharing the same host / port with other services (Nginx + Websocketd).

HTML Page (/usr/share/nginx/html/).

* domainssl.com (HTTPS webserver with wss links).
* domainssl.com/socket1 (HTTP Bakend with websocketd-endpoint in localhost with port 4445).
* domainssl.com/socket2 (HTTP Bakend with websocketd-endpoint in internet / LAN with port 3335).


wss link in https://domainssl.com page.
```
var ws = new WebSocket('wss://domainssl.com/bakend.sh');

```

Nginx Configuration.

```
### HTML Files

server { 

   listen 443 ssl;
   server_name domainssl.com;

   ssl_certificate /etc/nginx/XX.cer;
   ssl_certificate_key /etc/nginx/XX.key;

location /socket1 {
    proxy_pass http://localhost:4445;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "Upgrade";
}

location /socket2 {
    proxy_pass http://domain.com:3335;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "Upgrade";
}

}
```