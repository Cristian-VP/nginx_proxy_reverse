# Servidor de Aplicaciones Moderno con Docker y Reverse Proxy

## Descripción General

Containerización de una aplicación Angular usando Docker, configuración de reverse proxy con NGINX y orquestación multi-contenedor con Docker Compose. El proyecto implementa una arquitectura de dos servicios independientes comunicados a través de una red Docker interna, con gestión segura de variables de configuración.

---

## Arquitectura del Sistema

```
Cliente HTTP (puerto 80)
        |
        v
    NGINX Container
    (reverse proxy)
        |
        v
    Angular Container
    (aplicacion web)
```

Componentes:
- NGINX: Reverse proxy que actúa como puerta de entrada única
- Angular: Servidor de desarrollo de aplicación web
- Red Docker: Comunicación interna entre contenedores en red bridge app-network

---

## Especificaciones Técnicas

### Imagen Docker (Angular)

Base: node:lts-alpine

Características:
- Usuario no-root nodeapp para ejecución segura
- Directorio de trabajo: /opt/nodeapp/app
- Instalación de dependencias npm
- Puerto expuesto: 4200
- Comando de inicio: npm run start --host 0.0.0.0 --port 4200

Dockerfile:
```dockerfile
FROM node:lts-alpine

RUN addgroup -S nodeapp && adduser -S nodeapp -G nodeapp

WORKDIR /opt/nodeapp/app

COPY package*.json ./
RUN npm install

COPY . .

RUN chown -R nodeapp:nodeapp /opt/nodeapp

USER nodeapp

EXPOSE 4200

CMD ["npm", "run", "start", "--", "--host", "0.0.0.0", "--port", "4200"]
```

### Configuración NGINX

Función: Reverse proxy que redirige solicitudes HTTP al contenedor Angular

Upstream: backend:4200 (resolución DNS interna de Docker)

Headers configurados:
- X-Real-IP: Preserva IP original del cliente
- X-Forwarded-For: Cadena de IPs para debugging
- X-Forwarded-Proto: Esquema original (http/https)
- Upgrade y Connection: Soporte para WebSocket

Configuración:
```nginx
upstream backend {
    server backend:4200;
}

server {
    listen 80;
    
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    
    location / {
        proxy_pass http://backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "upgrade";
        proxy_set_header Upgrade $http_upgrade;
        proxy_cache_bypass $http_upgrade;
    }
}
```

### Docker Compose

Servicios:

backend (Angular)
- Imagen: mi-angular-app
- Puertos: 4200:4200
- Ambiente: NODE_ENV, WEATHER_API_KEY
- Reinicio: unless-stopped

reverse-proxy (NGINX)
- Imagen: nginx:latest
- Puertos: 80:80
- Volumen: nginx.conf montado en /etc/nginx/conf.d/default.conf
- Depende de: backend
- Reinicio: unless-stopped

Red: app-network con driver bridge

---

## Gestión Segura de Variables de Entorno

Estrategia:
Las variables sensibles (API keys) se inyectan en tiempo de ejecución mediante Docker Compose, evitando almacenarlas en el código fuente.

.gitignore:
```
.env
.env.local
```

.env.example (público, en repositorio):
```
WEATHER_API_KEY=TU_API_KEY_AQUI
```

.env (privado, local):
```
WEATHER_API_KEY=<clave_real>
```

Flujo de inyección:
```
.env (local) -> docker-compose.yml -> Contenedor -> apiKey.ts
```

Archivo de configuración (apiKey.ts):
```typescript
declare const process: any;

export const environment = {
  weatherApiKey: typeof process !== 'undefined' && process.env 
    ? process.env['WEATHER_API_KEY'] 
    : 'NO_API_KEY_PROVIDED'
};
```

---

## Evidencias de Funcionamiento

### 1. Estructura del Proyecto

![Estructura del proyecto](evidences/01_structure_ls.png)

Directorio raíz con carpeta app/ (código Angular), docker-compose.yml (orquestación), nginx.conf (configuración reverse proxy), .env.example (template de variables) y .gitignore (archivos ignorados).

### 2. Dockerfile

![Dockerfile](evidences/02_dockerlfile_content.png)

Especificación de imagen con usuario no-root y configuración correcta de puertos y directorios.

### 3. Construcción de Imagen

![Docker Build](evidences/03_docker_build.png)

Build exitoso con todas las capas compiladas correctamente. Proceso de instalación de dependencias y copia de código completado.

### 4. Configuración NGINX

![NGINX Config](evidences/04_nginx_conf.png)

Archivo de configuración con upstream y headers de proxy correctamente configurados para comunicación interna con Angular.

### 5. Docker Compose

![Docker Compose](evidences/05_docker_compose.png)

Definición de servicios, variables de entorno, volúmenes y configuración de red.

### 6. Validación HTTP

![CURL Success](evidences/06_curl_success.png)

Respuesta exitosa desde cliente HTTP:
```
HTTP/1.1 200 OK
Server: nginx/1.29.4
Content-Type: text/html
Cache-Control: no-cache
```

Confirmación de:
- NGINX escuchando en puerto 80
- Comunicación exitosa con backend
- Headers de proxy correctamente reenviados

---

### 7. Visualización en Web

![LocalHost request](evidences/08_nginx_response_web-view.png)
## Verificación Técnica

Estado de contenedores:

![Docker compose up](evidences/07_running_processes.png)

Red Docker: Red app-network activa con driver bridge, permitiendo comunicación interna entre servicios mediante DNS de Docker.

Puertos:
- Puerto 80 (NGINX): Acceso público
- Puerto 4200 (Angular): Acceso interno desde NGINX

Comunicación: NGINX resuelve hostname backend:4200 mediante DNS interno de Docker y redirige solicitudes HTTP al contenedor Angular.



## Conclusión

El proyecto implementa una arquitectura containerizada con separación de responsabilidades, configuración segura y comunicación interna entre servicios mediante Docker Compose. La validación HTTP confirma funcionamiento correcto de reverse proxy y comunicación entre contenedores.
