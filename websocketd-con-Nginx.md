# Websocket detrás de Nginx: SSL offloading / Load balancing + failover / Proxy reverso.

Nginx permite usar websocketd como backend y proveerle de ciertas funcionalidades como balanceo de carga, Alta disponibilidad (tolerancia a fallos) y SSL offloading. Los ejemplos que se muestran a continuación tratan cada una de esas funcionalidades pero no son excluyentes entre si, es perfectamente posible combinar unas configuraciones con otras.

## SSL offloading (`wss://` to `ws://`)

Cuando se usa Nginx como proxy reverso, este puede encargarse del cifrado SSL (HTTPS) y enviar al bakend las conexiones en claro, sin usar cifrado. De esta manera se eliminan sobrecargas a la hora de procesar un gran número de peticiones HTTPS.

* domainssl.com (HTTPS webserver with "wss" links).
* wsbakend.com (HTTP Bakend with the websocketd-endpoint).

**WSS link in https://domainssl.com page**.  (/usr/share/nginx/html/).
```
var ws = new WebSocket('wss://domainssl.com:444/XX.sh');
```

**websocket-endpoint in wsbakend.com**
```
websocketd --port=1080 XX.sh
```

**Nginx Configuration in domainssl.com**.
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

***


## Load balancing (failover) + SSL offloading (`wss://` to `ws://`).

Like the previous example but with load balancing (round-robin) with 4 backend-nodes.

* domainssl.com (HTTPS webserver with wss links).
* LB (backendlb) (HTTP Bakend with websocketd-endpoint): wsbakend.com, wsbakend2.com, wsbakend3.com, wsbakend4.com.

**WSS link in https://domainssl.com page**. (/usr/share/nginx/html/)

```
var ws = new WebSocket('wss://domainssl.com:444/XX.sh');
```

**websocket-endpoints commands in wsbakend.com, wsbakend2.com**
```
websocketd --port=1080 XX.sh
```

**websocket-endpoints commands in wsbakend3.com, wsbakend4.com.**
```
websocketd --port=4445 XX.sh
```


**Nginx Configuration in domainssl.com**.

```
html { 

### Lod balaning with 4 Nodes.

   upstream backendlb {
      server wsbakend.com:1080;
      server wsbakend2.com:1080;
      server wsbakend3.com:4445;
      server wsbakend4.com:4445;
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

**Nginx Load-balancing methods**: [[http://nginx.org/en/docs/http/load_balancing.html#nginx_load_balancing_methods]]
* round-robin — requests to the application servers are distributed in a round-robin fashion.
* least-connected — next request is assigned to the server with the least number of active connections.
* ip-hash — a hash-function is used to determine what server should be selected for the next request (based on the client’s IP address).


***

## Sharing the same port with other services (Nginx + Websocketd).

**HTML Page** (/usr/share/nginx/html/).

* domainssl.com (HTTPS webserver with wss links).
* domainssl.com/socket1 (HTTP Bakend with websocketd-endpoint in localhost with port 4445).
* domainssl.com/socket2 (HTTP Bakend with websocketd-endpoint in internet / LAN with port 3335).


**WSS link in https://domainssl.com page**. (/usr/share/nginx/html/)
```
var ws = new WebSocket('wss://domainssl.com/bakend.sh');
```

**websocket-endpoints command in localhost.**
```
websocketd --port=4445 XX.sh
```

**websocket-endpoints command in domain.com.**
```
websocketd --port=3335 XX.sh
```


**Nginx Configuration in domainssl.com**.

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

   location /socket1 {
      proxy_pass http://localhost:4445;
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "Upgrade";

      # Timeout configuration.
      # proxy_redirect off;
      # proxy_connect_timeout       300;
      # proxy_send_timeout          300;
      # proxy_read_timeout          300;  
   }

   location /socket2 {
      proxy_pass http://domain.com:3335;
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "Upgrade";

      # Timeout configuration.
      # proxy_redirect off;
      # proxy_connect_timeout       300;
      # proxy_send_timeout          300;
      # proxy_read_timeout          300;  
   }

}
```

***

## Sharing the same host with other services (Nginx + Multiple Websocketd).

A host can have multiple ips. The websocket service with the option `--address` enables us to share the same port between different endpoints on the same host.

```
domainssl.com have 10.0.0.30 and 10.0.0.31
```

* domainssl.com (HTTPS webserver with wss links) .
* domainssl.com localhost (HTTP Bakend with websocketd-endpoint in localhost with port 4445).
* domainssl.com 10.0.0.30 (HTTP Bakend with websocketd-endpoint in 10.0.0.30 with port 4445).
* domainssl.com 10.0.0.31 (HTTP Bakend with websocketd-endpoint in 10.0.0.31 with port 4445).


**WSS link in https://domainssl.com page** (/usr/share/nginx/html/).
```
var ws = new WebSocket('wss://domainssl.com/socket1/bakend.sh');
var ws = new WebSocket('wss://domainssl.com/socket2/bakend.sh');
var ws = new WebSocket('wss://domainssl.com/socket3/bakend.sh');
```

**websocket-endpoints commands in domainssl.com** 
```
websocketd --address=localhost --port 445 xx.sh
websocketd --address=10.0.0.30 --port 445 xx.sh
websocketd --address=10.0.0.31 --port 445 xx.sh
```

**Nginx Configuration in domainssl.com**.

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

   location /socket1 {
      proxy_pass http://localhost:4445;
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "Upgrade";

      # Timeout configuration.
      # proxy_redirect off;
      # proxy_connect_timeout       300;
      # proxy_send_timeout          300;
      # proxy_read_timeout          300;  
   }

   location /socket2 {
      proxy_pass http://10.0.0.30:4455;
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "Upgrade";

      # Timeout configuration.
      # proxy_redirect off;
      # proxy_connect_timeout       300;
      # proxy_send_timeout          300;
      # proxy_read_timeout          300;  
   }

   location /socket3 {
      proxy_pass http://10.0.0.33:4445;
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "Upgrade";

      # Timeout configuration.
      # proxy_redirect off;
      # proxy_connect_timeout       300;
      # proxy_send_timeout          300;
      # proxy_read_timeout          300;  
   }
}
```