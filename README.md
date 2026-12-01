# Alta disponibilitat segura amb Docker, HAProxy i HTTPS

## 1. Ús d'IA

| Apartat | Què s'ha fet amb IA | Què s'ha fet manualment |
|---|---|---|
| Fitxers de configuració | Suggeriments i revisió de `docker-compose.yml` i `haproxy.cfg` (Claude) | Proves i ajustos |
| Document | Ajuda amb l'estructura i la revisió ortogràfica | Execució de comandes i captures |

> Ajusta aquesta taula a la realitat.

---

## 2. Anàlisi inicial

### 2.1 Objectiu

Desplegar un entorn web d'alta disponibilitat on el trànsit arribi **xifrat (HTTPS)** a un balancejador de càrrega (HAProxy), que reparteix les peticions entre tres servidors web Nginx.

### 2.2 Arquitectura

```
Client --HTTPS (8443)--> HAProxy --> app1
                                 --> app2
                                 --> app3
```

- **HAProxy**: punt d'entrada, gestiona el certificat SSL i fa el balanceig.
- **app1, app2, app3**: tres servidors Nginx idèntics, cadascun amb el seu `index.html` per poder identificar quin respon.

### 2.3 Estructura del projecte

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
└── docker-compose.yml
```

| Element | Funció |
|---|---|
| `app1/`, `app2/`, `app3/` | Contingut web de cada servidor |
| `certs/` | Certificat i clau per a HTTPS |
| `haproxy/haproxy.cfg` | Configuració del balancejador |
| `docker-compose.yml` | Defineix tots els serveis i xarxes |

---

## 3. Preparació dels fitxers

### 3.1 Pàgines web

Cada servidor té un `index.html` diferent perquè en les proves es vegi quin servidor ha respost.

`[CAPTURA: contingut dels tres index.html]`

### 3.2 Certificat SSL (xifratge)

Per xifrar la comunicació es necessita un certificat. Primer s'instal·la OpenSSL a Windows:

```powershell
winget install -e --id ShiningLight.OpenSSL.Light
$env:Path += ";C:\Program Files\OpenSSL-Win64\bin"
openssl version
```

Després es genera un certificat autosignat (`server.crt`) amb la seva clau (`server.key`):

```powershell
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout certs/server.key -out certs/server.crt -subj "/CN=localhost"
```

> ⚠️ Aquesta comanda no apareix a l'historial. Comprova que és la que vas fer amb el professor i, si no, ajusta-la.

HAProxy necessita certificat i clau en un sol fitxer, `server.pem`:

```powershell
Get-Content certs/server.crt, certs/server.key | Set-Content certs/server.pem
```

`[CAPTURA: carpeta certs/ amb els tres fitxers]`

---

## 4. Configuració d'HAProxy

El fitxer `haproxy/haproxy.cfg` es divideix en blocs:

- **`global` i `defaults`**: límit de connexions, registres i temps d'espera.
- **`entrada_http`** (port 8080): redirigeix a HTTPS.
- **`entrada_https`** (port 8443): rep el trànsit xifrat amb el certificat `server.pem`.
- **`servidores_web`**: balanceig `roundrobin` amb comprovació d'estat (`option httpchk`) cap a `app1`, `app2` i `app3`.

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

## 5. Configuració dels Dockers

### 5.1 Imatges utilitzades

- `haproxy:2.8-alpine` per al balancejador.
- `nginxinc/nginx-unprivileged:alpine` per als tres servidors web (escolta al port 8080).

### 5.2 docker-compose.yml

El fitxer defineix els quatre serveis, munta en mode lectura (`:ro`) la configuració, el certificat i les pàgines web, i crea dues xarxes: `frontal` i `interna` (amb `internal: true`, perquè els servidors web no siguin accessibles directament des de l'exterior).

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

### 5.3 Execució

Un cop tots els fitxers estan preparats, s'arrenca l'entorn:

```powershell
docker compose up -d --build
docker compose ps
```

`[CAPTURA: docker compose ps]`

---

## 6. Verificació del balanceig i del HTTPS

Es comprova que el servei respon per HTTPS i que les peticions es reparteixen entre els tres servidors:

```powershell
curl.exe -k https://localhost:8443
```

Repetint la comanda, la pàgina canvia d'`app1` a `app2` i `app3`. També es pot comprovar des del navegador a `https://localhost:8443` (avís de certificat autosignat).

`[CAPTURA: diverses peticions mostrant servidors diferents]`
`[CAPTURA: navegador amb el cadenat / avís del certificat]`

> Aquestes comandes són les d'una verificació estàndard; no consten a l'historial. Fes-les i captura el resultat.

---

## 7. Desplegament en Docker Swarm

Per aconseguir alta disponibilitat real es passa del Compose a Swarm:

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

### 7.1 Redistribució davant la caiguda d'un node

> ⚠️ Pendent: no hi ha rastre d'aquesta prova a l'historial. Cal tenir almenys 3 nodes.

---

## 8. Mesures addicionals de seguretat

Més enllà del xifratge, es van aplicar altres mesures que demana l'enunciat.

### 8.1 Contenidors sense root

Es va comparar una imatge amb root i una sense:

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

### 8.2 Auditoria d'imatges amb Trivy

```powershell
docker save -o nginx-imatge.tar nginxinc/nginx-unprivileged:alpine
docker save -o haproxy-imatge.tar haproxy:2.8-alpine

docker run --rm --mount "type=bind,source=$((Get-Location).Path),target=/work" aquasec/trivy:latest image --input /work/nginx-imatge.tar
docker run --rm --mount "type=bind,source=$((Get-Location).Path),target=/work" aquasec/trivy:latest image --input /work/haproxy-imatge.tar
```

`[CAPTURA: resultat de Trivy]`

---

## 9. Apartat opcional: HAProxy replicat

> ⚠️ Pendent: no hi ha rastre d'aquest apartat a l'historial.

---

## 10. Problemes trobats

- HAProxy va fallar diverses vegades (`exit 1`) fins ajustar la configuració i el certificat.
- Alguns serveis van fallar amb `exit 255` i Swarm els va tornar a crear.
- Docker Desktop només permet un node de Swarm, per això el clúster és d'un sol node.

---

## 11. Annexos

`docker-compose.yml` i `haproxy.cfg` complets (apartats 4 i 5).
