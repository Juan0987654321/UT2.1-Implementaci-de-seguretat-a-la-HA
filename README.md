# Seguretat a la HA amb Docker

## 1. Ús d'IA

| Apartat | Què s'ha fet amb IA | Què s'ha fet manualment |
|---|---|---|
| Fitxers de configuració | Suggeriments i revisió de `docker-compose.yml` i `haproxy.cfg` (Claude) | Proves i ajustos |
| Document | Ajuda amb l'estructura i la revisió ortogràfica | Execució de comandes i captures |

> Ajusta aquesta taula a la realitat.

---

## 2. Anàlisi inicial

L'objectiu és desplegar un entorn web d'alta disponibilitat amb HAProxy com a balancejador i tres servidors web Nginx, aplicant mesures de seguretat: contenidors sense root, HTTPS i auditoria d'imatges amb Trivy.

Estructura del projecte:

```
ha-swarm-security/
├── app1/index.html
├── app2/index.html
├── app3/index.html
├── certs/
│   ├── server.crt
│   ├── server.key
│   └── server.pem
├── haproxy/haproxy.cfg
├── docker-compose.yml
├── haproxy-imatge.tar
└── nginx-imatge.tar
```

---

## 3. Configuració dels Dockers

S'utilitza `nginxinc/nginx-unprivileged:alpine` per als tres servidors web (escolta al port 8080) i `haproxy:2.8-alpine` per al balancejador. Hi ha dues xarxes: `frontal` i `interna` (amb `internal: true`, perquè els servidors web no siguin accessibles des de l'exterior).

```powershell
docker compose up -d --build
docker compose ps
```

`[CAPTURA: docker compose ps]`

### docker-compose.yml

```yaml
services:
  haproxy:
    image: haproxy:2.8-alpine
    ports:
      - "8080:8080"
      - "8443:8443"
    volumes:
      - ./haproxy/haproxy.cfg:/usr/local/etc/haproxy/haproxy.cfg:ro
      - ./certs:/usr/local/etc/haproxy/certs:ro
    networks:
      - frontal
      - interna

  app1:
    image: nginxinc/nginx-unprivileged:alpine
    volumes:
      - ./app1:/usr/share/nginx/html:ro
    networks:
      - interna
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true

  app2:
    image: nginxinc/nginx-unprivileged:alpine
    volumes:
      - ./app2:/usr/share/nginx/html:ro
    networks:
      - interna
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true

  app3:
    image: nginxinc/nginx-unprivileged:alpine
    volumes:
      - ./app3:/usr/share/nginx/html:ro
    networks:
      - interna
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true

networks:
  frontal:
  interna:
    internal: true
```

---

## 4. Configuració d'HAProxy

El fitxer `haproxy.cfg` defineix:

- `entrada_http` (port 8080): redirigeix a HTTPS.
- `entrada_https` (port 8443): utilitza el certificat `server.pem`.
- `servidores_web`: balanceig `roundrobin` amb `option httpchk` cap a `app1`, `app2` i `app3`.

```
global
    log stdout format raw local0
    maxconn 2000

defaults
    log global
    mode http
    option httplog
    timeout connect 5s
    timeout client 30s
    timeout server 30s

frontend entrada_http
    bind *:8080
    http-request redirect scheme https code 301

frontend entrada_https
    bind *:8443 ssl crt /usr/local/etc/haproxy/certs/server.pem

backend servidores_web
    balance roundrobin
    option httpchk GET /
    server app1 app1:8080 check
    server app2 app2:8080 check
    server app3 app3:8080 check
```

`[CAPTURA: haproxy.cfg]`

---

## 5. Balanceig de càrrega i seguretat

### 5.1 Contenidors sense root

Primer es va comparar una imatge insegura amb una de segura:

```powershell
docker run -d --name nginx_inseguro -p 8080:80 nginx:alpine
docker exec nginx_inseguro id
docker rm -f nginx_inseguro

docker run -d --name nginx_seguro -p 8080:8080 nginxinc/nginx-unprivileged:alpine
docker exec nginx_seguro id
docker rm -f nginx_seguro
```

`[CAPTURA: id amb root vs. sense root]`

Al `docker-compose.yml` s'afegeixen també `cap_drop: ALL` i `no-new-privileges:true`.

### 5.2 Certificats SSL amb HTTPS

Es va instal·lar OpenSSL a Windows:

```powershell
winget install -e --id ShiningLight.OpenSSL.Light
$env:Path += ";C:\Program Files\OpenSSL-Win64\bin"
openssl version
```

Es va generar un certificat autosignat a `certs/` (`server.crt` i `server.key`) i es va crear `server.pem` (certificat + clau) per a HAProxy.

> ⚠️ Pendent d'afegir la comanda `openssl req` utilitzada.

`[CAPTURA: https://localhost:8443]`

### 5.3 Auditoria d'imatges amb Trivy

```powershell
docker save -o nginx-imatge.tar nginxinc/nginx-unprivileged:alpine
docker save -o haproxy-imatge.tar haproxy:2.8-alpine

docker run --rm --mount "type=bind,source=$((Get-Location).Path),target=/work" aquasec/trivy:latest image --input /work/nginx-imatge.tar
docker run --rm --mount "type=bind,source=$((Get-Location).Path),target=/work" aquasec/trivy:latest image --input /work/haproxy-imatge.tar
```

`[CAPTURA: resultat de Trivy]`

### 5.4 Desplegament en Docker Swarm

```powershell
docker swarm init
docker node ls
docker stack deploy -c docker-compose.yml webstack
docker stack ps webstack
docker service ls
docker service logs webstack_haproxy
```

`[CAPTURA: docker node ls, docker stack ps, docker service ls]`

El stack `webstack` desplega 4 serveis (`app1`, `app2`, `app3` i `haproxy`) amb 1/1 rèpliques. A `docker stack ps` es veuen tasques anteriors en estat `Failed` que Swarm va reiniciar automàticament, cosa que demostra la recuperació automàtica de serveis.

### 5.5 Redistribució davant la caiguda d'un node

> ⚠️ Pendent: no hi ha rastre d'aquesta prova a l'historial.

---

## 6. Apartat opcional: HAProxy replicat

> ⚠️ Pendent: no hi ha rastre d'aquest apartat a l'historial.

---

## 7. Problemes trobats

- HAProxy va fallar diverses vegades (`exit 1`) fins ajustar la configuració i el certificat.
- Alguns serveis van fallar amb `exit 255` i Swarm els va tornar a crear.
- Docker Desktop només permet un node de Swarm, per això el clúster és d'un sol node.

---

## 8. Annexos

`docker-compose.yml` i `haproxy.cfg` complets (vegeu els apartats 3 i 4).
