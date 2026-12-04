### Sprawozdanie z laboratorium nr 6

**Przedmiot:** Aplikacje w środowisku kontenerowym  

**Temat:** Docker Compose — zaawansowane scenariusze  

**Data wykonania:** 

**Autor:** Miłosz Samotyjak

**Numer indeksu:** 25988

**Grupa:** 235IC A1

---

#### 1. Cel laboratorium

Zaawansowane użycie Docker Compose: profiles, secrets, override files, multi-environment, reverse proxy, monitoring.

---

#### 2. Wstęp teoretyczny

**Reverse proxy** 

Serwer, który pośredniczy w komunikacji między klientem i jednym lub wieloma serwerami przechwytując przychodzące zapytania. Jego głównym zadaniem jest ukrycie wewnętrznej struktury sieciowej przed dostępem z zewnątrz i obsługa SSL/TLS, żeby żaden z wewnętrznych serwerów nie musiał ręcznie zarządzać certyfikatami. Zazwyczaj zawiera również Load Balancer, który równolegle dystrybuuje zapytania między wewnętrznymi serwerami aby nie przeciążać pojedynczego serwera.

**Monitoring**

Proces ciągłego zbierania, analizowania i wyświetlania danych na temat statusu, wydajności i dostępności systemów i/lub aplikacji. Jego głównym zadaniem jest umożliwienie operatorom wglądu do tego, jak zachowuje się infrastruktura w czasie rzeczywistym i wykrywanie problemów. Zbiera metryki takie jak: użycie procesora i pamięci RAM, zajętość dysku lub czas wykonania zapytań. Kolekcjonuje i wyświetla logi systemów lub aplikacji. Aplikacje monitoringu często zawierają również system automatycznego powiadamiania przydatny do szybkiego reagowania na krytyczne błędy.

**Docker Compose Secrets**

Mechanizm służący do bezpiecznego przekazywania wrażliwych danych takich jak hasła, klucze API lub certyfikaty do kontenerów. Sekrety definiuje się w pliku `docker-compose.yaml`. W przeciwieństwie do danych wrażliwych przekazywanych przez pliki konfiguracyjne lub zmienne środowiskowe, sekrety montowane są jako tymczasowy plik w pamięci kontenera. Dzięki temu dane wrażliwe nie są w stanie wyciec przez polecenie `docker inspect`, logi lub system kontroli wersji. 

---

#### 3. Przebieg ćwiczeń

##### Ćwiczenie 1.1 — Development vs Production

**Opis:** Utworzono bazowy plik `docker-compose.yaml` wraz z plikami nadpisującymi go dla środowiska dev (`docker-compose.override.yaml`) i środowiska prod (`docker-compose.prod.yaml`). Następnie uruchomiono cały stos i przetestowano nadpisywanie pliku bazowego.

**Użyte polecenia:**

```zsh
mkdir -p ~/VSCodes/ASKK-25988/Lab6/multi-env && cd ~/VSCodes/ASKK-25988/Lab6/multi-env

# Development (automatycznie ładuje override)
docker compose up -d --build
curl http://localhost:5001
docker compose down

# Production (jawne wskazanie plików)
docker compose -f docker-compose.yaml -f docker-compose.prod.yaml up -d --build
curl http://localhost:5001
docker compose -f docker-compose.yaml -f docker-compose.prod.yaml down
```

**Wynik działania:**

```zsh
mewosh@Mioszs-Air ~ % mkdir -p ~/VSCodes/ASKK-25988/Lab6/multi-env && cd ~/VSCodes/ASKK-25988/Lab6/multi-env
~/VSCodes/ASKK-25988/Lab6/multi-env %

~/VSCodes/ASKK-25988/Lab6/multi-env % docker compose up -d --build
[+] Building 0.6s (12/12) FINISHED                                                                  
 => [internal] load local bake definitions                                                     0.0s
 => => reading from stdin 539B                                                                 0.0s
 => [internal] load build definition from Dockerfile                                           0.0s
 => => transferring dockerfile: 183B                                                           0.0s
 => [internal] load metadata for docker.io/library/python:3.11-slim                            0.4s
 => [internal] load .dockerignore                                                              0.0s
 => => transferring context: 2B                                                                0.0s
 => [1/5] FROM docker.io/library/python:3.11-slim@sha256:7032841967d07aa3353905945dc186901c89  0.0s
 => => resolve docker.io/library/python:3.11-slim@sha256:7032841967d07aa3353905945dc186901c89  0.0s
 => [internal] load build context                                                              0.0s
 => => transferring context: 224B                                                              0.0s
 => CACHED [2/5] WORKDIR /app                                                                  0.0s
 => CACHED [3/5] COPY requirements.txt .                                                       0.0s
 => CACHED [4/5] RUN pip install --no-cache-dir -r requirements.txt                            0.0s
 => CACHED [5/5] COPY . .                                                                      0.0s
 => exporting to image                                                                         0.0s
 => => exporting layers                                                                        0.0s
 => => exporting manifest sha256:02b291f22f613b983063fde8bf6d21ae5e5ecdf4c3ca26cef5e9df6863c4  0.0s
 => => exporting config sha256:14502f50efbc92463422ae220b3a50b646b5fab5eb9eadc65d97fe2fbc2cfe  0.0s
 => => exporting attestation manifest sha256:2abffa84fe299e85cebf382bf189ccd8c5b7178e0d5f460a  0.0s
 => => exporting manifest list sha256:2e82e4d3a7d548636ba4d6c7c4106ed891f29486f36d38ef027b5b5  0.0s
 => => naming to docker.io/library/multi-env-app:latest                                        0.0s
 => => unpacking to docker.io/library/multi-env-app:latest                                     0.0s
 => resolving provenance for metadata file                                                     0.0s
[+] Running 3/3
 ✔ multi-env-app              Built                                                            0.0s 
 ✔ Network multi-env_default  Created                                                          0.0s 
 ✔ Container multi-env-app-1  Started                                                          0.1s 

~/VSCodes/ASKK-25988/Lab6/multi-env % curl http://localhost:5001
<h1>Environment: development</h1><p>Debug: true</p>%                                                

~/VSCodes/ASKK-25988/Lab6/multi-env % docker compose down
[+] Running 2/2
 ✔ Container multi-env-app-1  Removed                                                          0.2s 
 ✔ Network multi-env_default  Removed                                                          0.2s 

~/VSCodes/ASKK-25988/Lab6/multi-env % docker compose -f docker-compose.yaml -f docker-compose.prod.yaml up -d --build
[+] Building 0.6s (12/12) FINISHED                                                                  
 => [internal] load local bake definitions                                                     0.0s
 => => reading from stdin 539B                                                                 0.0s
 => [internal] load build definition from Dockerfile                                           0.0s
 => => transferring dockerfile: 183B                                                           0.0s
 => [internal] load metadata for docker.io/library/python:3.11-slim                            0.3s
 => [internal] load .dockerignore                                                              0.0s
 => => transferring context: 2B                                                                0.0s
 => [1/5] FROM docker.io/library/python:3.11-slim@sha256:7032841967d07aa3353905945dc186901c89  0.0s
 => => resolve docker.io/library/python:3.11-slim@sha256:7032841967d07aa3353905945dc186901c89  0.0s
 => [internal] load build context                                                              0.0s
 => => transferring context: 224B                                                              0.0s
 => CACHED [2/5] WORKDIR /app                                                                  0.0s
 => CACHED [3/5] COPY requirements.txt .                                                       0.0s
 => CACHED [4/5] RUN pip install --no-cache-dir -r requirements.txt                            0.0s
 => CACHED [5/5] COPY . .                                                                      0.0s
 => exporting to image                                                                         0.0s
 => => exporting layers                                                                        0.0s
 => => exporting manifest sha256:02b291f22f613b983063fde8bf6d21ae5e5ecdf4c3ca26cef5e9df6863c4  0.0s
 => => exporting config sha256:14502f50efbc92463422ae220b3a50b646b5fab5eb9eadc65d97fe2fbc2cfe  0.0s
 => => exporting attestation manifest sha256:bfd6b0b3fc3b296ba9c1430ad8df71bc1997bd124d04b6fb  0.0s
 => => exporting manifest list sha256:f2a0ca6797617fa58fd252069de45867affe46fe6337bed2f89881e  0.0s
 => => naming to docker.io/library/multi-env-app:latest                                        0.0s
 => => unpacking to docker.io/library/multi-env-app:latest                                     0.0s
 => resolving provenance for metadata file                                                     0.0s
[+] Running 3/3
 ✔ multi-env-app              Built                                                            0.0s 
 ✔ Network multi-env_default  Created                                                          0.0s 
 ✔ Container multi-env-app-1  Started                                                          0.1s 

~/VSCodes/ASKK-25988/Lab6/multi-env % curl http://localhost:5001
<h1>Environment: production</h1><p>Debug: false</p>%                                                

~/VSCodes/ASKK-25988/Lab6/multi-env % docker compose -f docker-compose.yaml -f docker-compose.prod.yaml down
[+] Running 2/2
 ✔ Container multi-env-app-1  Removed                                                          1.2s 
 ✔ Network multi-env_default  Removed                                                          0.2s 
```

**Screenshot:**

![Różne środowiska (development vs production)](image.png)

Rys. 1 - Różne środowiska (development vs production).

---

##### Ćwiczenie 2.1 — Warunkowe usługi

**Opis:** Pokazano jak można użyć profili w pliku `docker-compose.yaml` cele uzyskania podobnego efektu do posiadania wielu plików `docker-compose*.yaml`. W poprzednim rozwiązaniu, liczba i rodzaj uruchomionych serwisów zależała od wskazanego pliku `docker-compose*.yaml` natomiast teraz zależy od wskazanego profilu.

**Użyte polecenia:**

```zsh
mkdir -p ~/VSCodes/ASKK-25988/Lab6/profiles && cd ~/VSCodes/ASKK-25988/Lab6/profiles

# Bez profili — tylko app i db
docker compose up -d
docker compose ps

# Z profilem debug
docker compose --profile debug up -d
docker compose ps

# Z profilem monitoring
docker compose --profile monitoring up -d
docker compose ps

# Oba profile
docker compose --profile debug --profile monitoring up -d
docker compose ps

docker compose --profile debug --profile monitoring down
```

**Wynik działania:**

```zsh
~/VSCodes/ASKK-25988/Lab6/multi-env % mkdir -p ~/VSCodes/ASKK-25988/Lab6/profiles && cd ~/VSCodes/ASKK-25988/Lab6/profiles
~/VSCodes/ASKK-25988/Lab6/profiles % 

~/VSCodes/ASKK-25988/Lab6/profiles % docker compose up -d
[+] Running 3/3
 ✔ Network profiles_default  Created                                                                            0.0s 
 ✔ Container profiles-app-1  Started                                                                            0.2s 
 ✔ Container profiles-db-1   Started                                                                            0.2s 

~/VSCodes/ASKK-25988/Lab6/profiles % docker compose ps   
NAME             IMAGE                COMMAND                  SERVICE   CREATED         STATUS         PORTS
profiles-app-1   nginx:alpine         "/docker-entrypoint.…"   app       7 seconds ago   Up 7 seconds   0.0.0.0:80->80/tcp, [::]:80->80/tcp
profiles-db-1    postgres:16-alpine   "docker-entrypoint.s…"   db        7 seconds ago   Up 7 seconds   5432/tcp

~/VSCodes/ASKK-25988/Lab6/profiles % docker compose --profile debug up -d
[+] Running 3/3
 ✔ Container profiles-adminer-1  Started                                                                        0.1s 
 ✔ Container profiles-db-1       Running                                                                        0.0s 
 ✔ Container profiles-app-1      Running                                                                        0.0s 

~/VSCodes/ASKK-25988/Lab6/profiles % docker compose ps                                        
NAME                 IMAGE                COMMAND                  SERVICE   CREATED          STATUS          PORTS
profiles-adminer-1   adminer              "entrypoint.sh docke…"   adminer   6 seconds ago    Up 5 seconds    0.0.0.0:8080->8080/tcp, [::]:8080->8080/tcp
profiles-app-1       nginx:alpine         "/docker-entrypoint.…"   app       18 seconds ago   Up 18 seconds   0.0.0.0:80->80/tcp, [::]:80->80/tcp
profiles-db-1        postgres:16-alpine   "docker-entrypoint.s…"   db        18 seconds ago   Up 18 seconds   5432/tcp

~/VSCodes/ASKK-25988/Lab6/profiles % docker compose --profile monitoring up -d
[+] Running 4/4
 ✔ Container profiles-grafana-1     Started                                                                     0.2s 
 ✔ Container profiles-prometheus-1  Started                                                                     0.2s 
 ✔ Container profiles-db-1          Running                                                                     0.0s 
 ✔ Container profiles-app-1         Running                                                                     0.0s 

~/VSCodes/ASKK-25988/Lab6/profiles % docker compose ps                                        
NAME                    IMAGE                    COMMAND                  SERVICE      CREATED          STATUS          PORTS
profiles-adminer-1      adminer                  "entrypoint.sh docke…"   adminer      14 seconds ago   Up 13 seconds   0.0.0.0:8080->8080/tcp, [::]:8080->8080/tcp
profiles-app-1          nginx:alpine             "/docker-entrypoint.…"   app          26 seconds ago   Up 26 seconds   0.0.0.0:80->80/tcp, [::]:80->80/tcp
profiles-db-1           postgres:16-alpine       "docker-entrypoint.s…"   db           26 seconds ago   Up 26 seconds   5432/tcp
profiles-grafana-1      grafana/grafana:latest   "/run.sh"                grafana      3 seconds ago    Up 3 seconds    0.0.0.0:3000->3000/tcp, [::]:3000->3000/tcp
profiles-prometheus-1   prom/prometheus:latest   "/bin/prometheus --c…"   prometheus   3 seconds ago    Up 3 seconds    0.0.0.0:9090->9090/tcp, [::]:9090->9090/tcp

~/VSCodes/ASKK-25988/Lab6/profiles % docker compose --profile debug --profile monitoring up -d
[+] Running 5/5
 ✔ Container profiles-adminer-1     Running                                                                     0.0s 
 ✔ Container profiles-prometheus-1  Running                                                                     0.0s 
 ✔ Container profiles-db-1          Running                                                                     0.0s 
 ✔ Container profiles-app-1         Running                                                                     0.0s 
 ✔ Container profiles-grafana-1     Running                                                                     0.0s 

~/VSCodes/ASKK-25988/Lab6/profiles % docker compose ps                                        
NAME                    IMAGE                    COMMAND                  SERVICE      CREATED          STATUS          PORTS
profiles-adminer-1      adminer                  "entrypoint.sh docke…"   adminer      23 seconds ago   Up 22 seconds   0.0.0.0:8080->8080/tcp, [::]:8080->8080/tcp
profiles-app-1          nginx:alpine             "/docker-entrypoint.…"   app          35 seconds ago   Up 35 seconds   0.0.0.0:80->80/tcp, [::]:80->80/tcp
profiles-db-1           postgres:16-alpine       "docker-entrypoint.s…"   db           35 seconds ago   Up 35 seconds   5432/tcp
profiles-grafana-1      grafana/grafana:latest   "/run.sh"                grafana      12 seconds ago   Up 12 seconds   0.0.0.0:3000->3000/tcp, [::]:3000->3000/tcp
profiles-prometheus-1   prom/prometheus:latest   "/bin/prometheus --c…"   prometheus   12 seconds ago   Up 12 seconds   0.0.0.0:9090->9090/tcp, [::]:9090->9090/tcp

~/VSCodes/ASKK-25988/Lab6/profiles % docker compose --profile debug --profile monitoring down 
[+] Running 6/6
 ✔ Container profiles-db-1          Removed                                                                     0.5s 
 ✔ Container profiles-grafana-1     Removed                                                                     1.3s 
 ✔ Container profiles-prometheus-1  Removed                                                                     0.4s 
 ✔ Container profiles-app-1         Removed                                                                     0.4s 
 ✔ Container profiles-adminer-1     Removed                                                                     0.4s 
 ✔ Network profiles_default         Removed                                                                     0.2s 
```

**Screenshot:**

![Różne profile — różne zestawy usług](image-1.png)

Rys. 2 - Różne profile — różne zestawy usług.

---

##### Ćwiczenie 3.1 — Reverse proxy dla aplikacji

**Opis:** Użyto Nginx jako reverse proxy dla aplikacji, przeskalowano aplikację do 3 instacji i przetestowano mechanizm load balancingu w celu weryfikacji, czy ruch jest w miarę równo przekazywany do różnych instancji.

**Użyte polecenia:**

```zsh
mkdir -p ~/VSCodes/ASKK-25988/Lab6/reverse-proxy && cd ~/VSCodes/ASKK-25988/Lab6/reverse-proxy
mkdir -p app

docker compose up -d --build
curl http://localhost
curl http://localhost/api/data

# Skalowanie aplikacji
docker compose up -d --scale app=3
# Wielokrotne zapytania — różne hosty
for i in $(seq 1 6); do curl -s http://localhost/api/data | python3 -m json.tool; done

docker compose exec nginx nginx -s reload

for i in $(seq 1 6); do curl -s http://localhost/api/data | python3 -m json.tool; done

docker compose down
```

**Wynik działania:**

```zsh
~/VSCodes/ASKK-25988/Lab6/profiles % mkdir -p ~/VSCodes/ASKK-25988/Lab6/reverse-proxy && cd ~/VSCodes/ASKK-25988/Lab6/reverse-proxy
~/VSCodes/ASKK-25988/Lab6/reverse-proxy %

~/VSCodes/ASKK-25988/Lab6/reverse-proxy % mkdir -p app
~/VSCodes/ASKK-25988/Lab6/reverse-proxy %

~/VSCodes/ASKK-25988/Lab6/reverse-proxy % docker compose up -d --build
[+] Running 1/1
 ✔ nginx Pulled                                                                                                    3.0s 
[+] Building 1.3s (13/13) FINISHED                                                                                      
 => [internal] load local bake definitions                                                                         0.0s
 => => reading from stdin 563B                                                                                     0.0s
 => [internal] load build definition from Dockerfile                                                               0.0s
 => => transferring dockerfile: 183B                                                                               0.0s
 => [internal] load metadata for docker.io/library/python:3.11-slim                                                0.9s
 => [auth] library/python:pull token for registry-1.docker.io                                                      0.0s
 => [internal] load .dockerignore                                                                                  0.0s
 => => transferring context: 2B                                                                                    0.0s
 => [1/5] FROM docker.io/library/python:3.11-slim@sha256:7032841967d07aa3353905945dc186901c89b6b319c61425f4439f67  0.0s
 => => resolve docker.io/library/python:3.11-slim@sha256:7032841967d07aa3353905945dc186901c89b6b319c61425f4439f67  0.0s
 => [internal] load build context                                                                                  0.0s
 => => transferring context: 592B                                                                                  0.0s
 => CACHED [2/5] WORKDIR /app                                                                                      0.0s
 => CACHED [3/5] COPY requirements.txt .                                                                           0.0s
 => CACHED [4/5] RUN pip install --no-cache-dir -r requirements.txt                                                0.0s
 => [5/5] COPY . .                                                                                                 0.0s
 => exporting to image                                                                                             0.1s
 => => exporting layers                                                                                            0.0s
 => => exporting manifest sha256:db564f1eb4f5829cb4d1a28a655a6e3fdf068b573fec9302fcdaa9be5a11fb4b                  0.0s
 => => exporting config sha256:8008cff027dbeab8f3aaf240b8e4753f2d1baa31b95e934d7c554d42c467328e                    0.0s
 => => exporting attestation manifest sha256:ba98cd9fc4eb44a84204949e6f99eeadcceedd59ffd833b059a3b01c64fc9b37      0.0s
 => => exporting manifest list sha256:705bb97fa81124b9e4581c2d0de74a4fd4816641fa4b68adae1fa24fe873f1cf             0.0s
 => => naming to docker.io/library/reverse-proxy-app:latest                                                        0.0s
 => => unpacking to docker.io/library/reverse-proxy-app:latest                                                     0.0s
 => resolving provenance for metadata file                                                                         0.0s
[+] Running 4/4
 ✔ reverse-proxy-app                Built                                                                          0.0s 
 ✔ Network reverse-proxy_default    Created                                                                        0.0s 
 ✔ Container reverse-proxy-app-1    Started                                                                        0.2s 
 ✔ Container reverse-proxy-nginx-1  Started                                                                        0.3s 

~/VSCodes/ASKK-25988/Lab6/reverse-proxy % curl http://localhost
<h1>Hello from 6a4c53202858</h1>%                                                                                       

~/VSCodes/ASKK-25988/Lab6/reverse-proxy % curl http://localhost/api/data
{"host":"6a4c53202858","message":"API response"}

~/VSCodes/ASKK-25988/Lab6/reverse-proxy % docker compose up -d --scale app=3
[+] Running 4/4
 ✔ Container reverse-proxy-app-1    Running                                                                        0.0s 
 ✔ Container reverse-proxy-app-3    Started                                                                        0.2s 
 ✔ Container reverse-proxy-app-2    Started                                                                        0.2s 
 ✔ Container reverse-proxy-nginx-1  Running                                                                        0.0s 

~/VSCodes/ASKK-25988/Lab6/reverse-proxy % for i in $(seq 1 6); do curl -s http://localhost/api/data | python3 -m json.tool; done
{
    "host": "6a4c53202858",
    "message": "API response"
}
{
    "host": "6a4c53202858",
    "message": "API response"
}
{
    "host": "6a4c53202858",
    "message": "API response"
}
{
    "host": "6a4c53202858",
    "message": "API response"
}
{
    "host": "6a4c53202858",
    "message": "API response"
}
{
    "host": "6a4c53202858",
    "message": "API response"
}

~/VSCodes/ASKK-25988/Lab6/reverse-proxy % docker compose exec nginx nginx -s reload
2026/12/01 20:30:32 [notice] 29#29: signal process started

~/VSCodes/ASKK-25988/Lab6/reverse-proxy % for i in $(seq 1 6); do curl -s http://localhost/api/data | python3 -m json.tool; done
{
    "host": "0faf35352058",
    "message": "API response"
}
{
    "host": "0faf35352058",
    "message": "API response"
}
{
    "host": "d74b837978e2",
    "message": "API response"
}
{
    "host": "c35c4afdd3b1",
    "message": "API response"
}
{
    "host": "0faf35352058",
    "message": "API response"
}
{
    "host": "d74b837978e2",
    "message": "API response"
}


~/VSCodes/ASKK-25988/Lab6/reverse-proxy % docker compose down
[+] Running 5/5
 ✔ Container reverse-proxy-nginx-1  Removed                                                                        0.2s 
 ✔ Container reverse-proxy-app-1    Removed                                                                        1.2s 
 ✔ Container reverse-proxy-app-2    Removed                                                                        1.2s 
 ✔ Container reverse-proxy-app-3    Removed                                                                        1.2s 
 ✔ Network reverse-proxy_default    Removed                                                                        0.2s
```

**Screenshot:**

![Load balancing — różne hosty w odpowiedziach](image-2.png)

Rys. 3 - Load balancing — różne hosty w odpowiedziach.

---

##### Ćwiczenie 4.1 — Stos monitoringu

**Opis:** Uruchomiono `docker-compose.yaml` z serwisami służącymi do monitoringu aplikacji a następnie dodano źródło danych monitoringu i odczytano wykres % użycia procesora przez kontener Prometheusa z poziomu Graphany.

**Użyte polecenia:**

```zsh
mkdir -p ~/VSCodes/ASKK-25988/Lab6/monitoring && cd ~/VSCodes/ASKK-25988/Lab6/monitoring

docker compose up -d

# Prometheus: http://localhost:9090
# Grafana: http://localhost:3000 (admin/admin)
# cAdvisor: http://localhost:8080

# W Grafana dodaj data source: Prometheus, URL: http://prometheus:9090

docker compose down -v
```

**Wynik działania:**

```zsh
~/VSCodes/ASKK-25988/Lab6/reverse-proxy % mkdir -p ~/VSCodes/ASKK-25988/Lab6/monitoring && cd ~/VSCodes/ASKK-25988/Lab6/monitoring

~/VSCodes/ASKK-25988/Lab6/monitoring % docker compose up -d
[+] Running 6/6
 ✔ cadvisor Pulled                                                                                                 4.3s 
   ✔ 093ce406eac2 Pull complete                                                                                    2.2s 
   ✔ 6b59a28fa201 Pull complete                                                                                    1.6s 
   ✔ 48f4931b873d Pull complete                                                                                    2.3s 
   ✔ ef76023560e3 Pull complete                                                                                    1.6s 
   ✔ 4f4fb700ef54 Pull complete                                                                                    0.0s 
[+] Running 7/7
 ✔ Network monitoring_default         Created                                                                      0.0s 
 ✔ Volume monitoring_prometheus-data  Created                                                                      0.0s 
 ✔ Volume monitoring_grafana-data     Created                                                                      0.0s 
 ✔ Container monitoring-prometheus-1  Started                                                                      0.3s 
 ✔ Container monitoring-web-1         Started                                                                      0.3s 
 ✔ Container monitoring-cadvisor-1    Started                                                                      0.3s 
 ✔ Container monitoring-grafana-1     Started                                                                      0.3s 

~/VSCodes/ASKK-25988/Lab6/monitoring % docker compose down -v
[+] Running 7/7
 ✔ Container monitoring-grafana-1     Removed                                                                      0.2s 
 ✔ Container monitoring-cadvisor-1    Removed                                                                      0.2s 
 ✔ Container monitoring-web-1         Removed                                                                      0.3s 
 ✔ Container monitoring-prometheus-1  Removed                                                                      0.2s 
 ✔ Volume monitoring_prometheus-data  Removed                                                                      0.0s 
 ✔ Volume monitoring_grafana-data     Removed                                                                      0.0s 
 ✔ Network monitoring_default         Removed                                                                      0.2s
```

**Screenshot:**

![Dashboard Grafana z metrykami kontenerów](image-3.png)

Rys. 4 - Dashboard Grafana z metrykami kontenerów.

---

##### Ćwiczenie 5.1 — Zarządzanie sekretami

**Opis:** Za pomocą opcji `secret` przekazano wrażliwe dane do kontenerów tak aby były one dostępne tylko z poziomu uruchomionego kontenera dzięki czemu nie wyciekną one w warstwach obrazu i w poleceniu `docker inspect` ani nie będą ogólnodostępne jako zmienne środowiskowe.

**Użyte polecenia:**

```zsh
mkdir -p ~/VSCodes/ASKK-25988/Lab6/secrets/secrets-dir && cd ~/VSCodes/ASKK-25988/Lab6/secrets

echo "super_secret_password_123" > secrets-dir/db_password.txt
echo "my_secret_api_key_456" > secrets-dir/api_key.txt

docker compose up -d
docker compose logs app
docker compose exec app ls -la /run/secrets/
docker compose down -v
```

**Wynik działania:**

```zsh
~/VSCodes/ASKK-25988/Lab6/secrets-dir % mkdir -p ~/VSCodes/ASKK-25988/Lab6/secrets/secrets-dir && cd ~/VSCodes/ASKK-25988/Lab6/secrets

~/VSCodes/ASKK-25988/Lab6/secrets % echo "super_secret_password_123" > secrets-dir/db_password.txt
~/VSCodes/ASKK-25988/Lab6/secrets % echo "my_secret_api_key_456" > secrets-dir/api_key.txt

~/VSCodes/ASKK-25988/Lab6/secrets % docker compose up -d
no configuration file provided: not found

~/VSCodes/ASKK-25988/Lab6/secrets % docker compose up -d
[+] Running 4/4
 ✔ Network secrets_default  Created                                                                                0.0s 
 ✔ Volume secrets_db-data   Created                                                                                0.0s 
 ✔ Container secrets-app-1  Started                                                                                0.2s 
 ✔ Container secrets-db-1   Started                                                                                0.2s 

~/VSCodes/ASKK-25988/Lab6/secrets % docker compose logs app
app-1  | DB Password:
app-1  | super_secret_password_123
app-1  | API Key:
app-1  | my_secret_api_key_456

~/VSCodes/ASKK-25988/Lab6/secrets % docker compose exec app ls -la /run/secrets/
total 16
drwxr-xr-x    2 root     root          4096 Dec  1 21:09 .
drwxr-xr-x    1 root     root          4096 Dec  1 21:09 ..
-rw-r--r--    1 root     root            22 Dec  1 21:08 api_key
-rw-r--r--    1 root     root            26 Dec  1 21:08 db_password

~/VSCodes/ASKK-25988/Lab6/secrets % docker compose down -v
[+] Running 4/4
 ✔ Container secrets-app-1  Removed                                                                                1.1s 
 ✔ Container secrets-db-1   Removed                                                                                0.1s 
 ✔ Volume secrets_db-data   Removed                                                                                0.0s 
 ✔ Network secrets_default  Removed                                                                                0.2s
```

**Screenshot:**

![Sekrety dostępne w kontenerze](image-4.png)

Rys. 5 - Sekrety dostępne w kontenerze.

---

##### Ćwiczenie 6.1 — Konfiguracja logowania

**Opis:** Przetestowanie konfiguracje logów, w tym: maksymalną liczbę i rozmiar plików, tag dołączany do każdego logu w celu identyfikacji skąd pochodzi oraz driver czyli backend, którego Docker używa do generowania logów.

**Użyte polecenia:**

```zsh
mkdir -p ~/VSCodes/ASKK-25988/Lab6/logs && cd ~/VSCodes/ASKK-25988/Lab6/logs

docker compose up -d
# Generuj ruch
for i in $(seq 1 20); do curl -s http://localhost > /dev/null; done
docker compose logs --tail 10 app
docker compose down
```

**Wynik działania:**

```zsh
~/VSCodes/ASKK-25988/Lab6/secrets % mkdir -p ~/VSCodes/ASKK-25988/Lab6/logs && cd ~/VSCodes/ASKK-25988/Lab6/logs

~/VSCodes/ASKK-25988/Lab6/logs % docker compose up -d
[+] Running 2/2
 ✔ db Pulled                                                                                                       3.3s 
 ✔ app Pulled                                                                                                      3.2s 
[+] Running 3/3
 ✔ Network logs_default  Created                                                                                   0.0s 
 ✔ Container logs-db-1   Started                                                                                   0.2s 
 ✔ Container logs-app-1  Started                                                                                   0.2s 

~/VSCodes/ASKK-25988/Lab6/logs % for i in $(seq 1 20); do curl -s http://localhost > /dev/null; done

~/VSCodes/ASKK-25988/Lab6/logs % docker compose logs --tail 10 app
app-1  | 192.168.65.1 - - [01/Dec/2026:21:41:40 +0000] "GET / HTTP/1.1" 200 896 "-" "curl/8.7.1" "-"
app-1  | 192.168.65.1 - - [01/Dec/2026:21:41:40 +0000] "GET / HTTP/1.1" 200 896 "-" "curl/8.7.1" "-"
app-1  | 192.168.65.1 - - [01/Dec/2026:21:41:40 +0000] "GET / HTTP/1.1" 200 896 "-" "curl/8.7.1" "-"
app-1  | 192.168.65.1 - - [01/Dec/2026:21:41:40 +0000] "GET / HTTP/1.1" 200 896 "-" "curl/8.7.1" "-"
app-1  | 192.168.65.1 - - [01/Dec/2026:21:41:40 +0000] "GET / HTTP/1.1" 200 896 "-" "curl/8.7.1" "-"
app-1  | 192.168.65.1 - - [01/Dec/2026:21:41:40 +0000] "GET / HTTP/1.1" 200 896 "-" "curl/8.7.1" "-"
app-1  | 192.168.65.1 - - [01/Dec/2026:21:41:40 +0000] "GET / HTTP/1.1" 200 896 "-" "curl/8.7.1" "-"
app-1  | 192.168.65.1 - - [01/Dec/2026:21:41:40 +0000] "GET / HTTP/1.1" 200 896 "-" "curl/8.7.1" "-"
app-1  | 192.168.65.1 - - [01/Dec/2026:21:41:40 +0000] "GET / HTTP/1.1" 200 896 "-" "curl/8.7.1" "-"
app-1  | 192.168.65.1 - - [01/Dec/2026:21:41:40 +0000] "GET / HTTP/1.1" 200 896 "-" "curl/8.7.1" "-"

~/VSCodes/ASKK-25988/Lab6/logs % docker compose down
[+] Running 3/3
 ✔ Container logs-db-1   Removed                                                                                   0.1s 
 ✔ Container logs-app-1  Removed                                                                                   0.2s 
 ✔ Network logs_default  Removed                                                                                   0.2s
```

---

##### Ćwiczenie 7.1 — Django + React z repozytorium

**Opis:** Uruchomiono stos Django + React z repozytorium i przetestowano jego działanie.

**Użyte polecenia:**

```zsh
cd ~/VSCodes/ASKK-25988/Lab6/11-django-react
cat docker-compose.yaml
docker compose up -d --build
docker compose ps
# Sprawdź działanie aplikacji
docker compose down
```

**Wynik działania:**

```zsh
~/VSCodes/ASKK-25988/Lab6/logs % cd ~/VSCodes/ASKK-25988/Lab6/11-django-react

~/VSCodes/ASKK-25988/Lab6/11-django-react % cat docker-compose.yaml
services:
  backend:
    build:
      context: ./backend
    container_name: django-react-backend
    command: bash -lc "python manage.py makemigrations --noinput && python manage.py migrate --noinput && python manage.py runserver 0.0.0.0:8000"
    ports:
      - "8000:8000"
    environment:
      - DJANGO_DEBUG=1
      - DJANGO_SECRET_KEY=change-me-in-dev
      - DJANGO_ALLOWED_HOSTS=*
      - CORS_ORIGINS=http://localhost:5173
      - TZ=Europe/Warsaw
    volumes:
      - ./backend:/app
    working_dir: /app

  frontend:
    build:
      context: ./frontend
    container_name: django-react-frontend
    command: sh -lc "npm install && npm run dev -- --host 0.0.0.0 --port 5173"
    ports:
      - "5173:5173"
    environment:
      - VITE_API_BASE=http://localhost:8000
      - TZ=Europe/Warsaw
    volumes:
      - ./frontend:/usr/src/app
      - /usr/src/app/node_modules
    working_dir: /usr/src/app
    depends_on:
      - backend

networks:
  default:
    name: django-react-net

~/VSCodes/ASKK-25988/Lab6/11-django-react % docker compose up -d --build
[+] Building 11.0s (26/26) FINISHED                                                                                     
 => [internal] load local bake definitions                                                                         0.0s
 => => reading from stdin 1.11kB                                                                                   0.0s
 => [frontend internal] load build definition from Dockerfile                                                      0.0s
 => => transferring dockerfile: 233B                                                                               0.0s
 => [backend internal] load build definition from Dockerfile                                                       0.0s
 => => transferring dockerfile: 510B                                                                               0.0s
 => [frontend internal] load metadata for docker.io/library/node:20-alpine                                         0.9s
 => [backend internal] load metadata for docker.io/library/python:3.12-slim                                        0.9s
 => [auth] library/node:pull token for registry-1.docker.io                                                        0.0s
 => [auth] library/python:pull token for registry-1.docker.io                                                      0.0s
 => [frontend internal] load .dockerignore                                                                         0.0s
 => => transferring context: 2B                                                                                    0.0s
 => [backend internal] load .dockerignore                                                                          0.0s
 => => transferring context: 2B                                                                                    0.0s
 => [frontend 1/5] FROM docker.io/library/node:20-alpine@sha256:fb4cd12c85ee03686f6af5362a0b0d56d50c58a04632e6c0f  0.0s
 => => resolve docker.io/library/node:20-alpine@sha256:fb4cd12c85ee03686f6af5362a0b0d56d50c58a04632e6c0fb8363f609  0.0s
 => [frontend internal] load build context                                                                         0.0s
 => => transferring context: 244B                                                                                  0.0s
 => [backend 1/6] FROM docker.io/library/python:3.12-slim@sha256:5b5fe805d367f8f5a359ded6ab2652b7f9a206453ee6ee78  0.0s
 => => resolve docker.io/library/python:3.12-slim@sha256:5b5fe805d367f8f5a359ded6ab2652b7f9a206453ee6ee789c0045ba  0.0s
 => [backend internal] load build context                                                                          0.0s
 => => transferring context: 691B                                                                                  0.0s
 => CACHED [frontend 2/5] WORKDIR /usr/src/app                                                                     0.0s
 => [frontend 3/5] COPY package.json package-lock.json* ./                                                         0.0s
 => CACHED [backend 2/6] WORKDIR /app                                                                              0.0s
 => CACHED [backend 3/6] RUN apt-get update && apt-get install -y --no-install-recommends     build-essential  &&  0.0s
 => CACHED [backend 4/6] COPY requirements.txt /app/requirements.txt                                               0.0s
 => CACHED [backend 5/6] RUN pip install -r requirements.txt                                                       0.0s
 => CACHED [backend 6/6] COPY . /app                                                                               0.0s
 => [backend] exporting to image                                                                                   0.0s
 => => exporting layers                                                                                            0.0s
 => => exporting manifest sha256:498b4003fbda04f2f0993161cd2fb4797913caa3486ff980b655b2e91eb00e8d                  0.0s
 => => exporting config sha256:3a1b23f3fa2426d27b1165ea6db6b71583fc7b9b62505385782af496abee6392                    0.0s
 => => exporting attestation manifest sha256:78ba93cb3e874a6dacd216e67f1095a3703fb05735eafa0b2642952bb11b1626      0.0s
 => => exporting manifest list sha256:c6615412305c9e08f3a17e6d11c96374fb6c1df154fbe7d7918ed16cfae3b872             0.0s
 => => naming to docker.io/library/11-django-react-backend:latest                                                  0.0s
 => => unpacking to docker.io/library/11-django-react-backend:latest                                               0.0s
 => [frontend 4/5] RUN npm install                                                                                 6.5s
 => [backend] resolving provenance for metadata file                                                               0.0s
 => [frontend 5/5] COPY . .                                                                                        0.0s 
 => [frontend] exporting to image                                                                                  3.2s 
 => => exporting layers                                                                                            2.6s 
 => => exporting manifest sha256:e25c00a8ab90d9b4b1b84ebcd46d4a681881c78b337598753fc36026b03ebe92                  0.0s
 => => exporting config sha256:f5b0f98e4429d462e8ba779a8cd64eb991dceed9f5c9c58019f1518f83caff79                    0.0s
 => => exporting attestation manifest sha256:6233c6553baf903b6029c2448edcb02030f8a9b35c548de688713ad3c1ef7fb3      0.0s
 => => exporting manifest list sha256:4a011bdfcfa7d3422003d13c2745cded15a5b9144fef9742e84cad1a346548c4             0.0s
 => => naming to docker.io/library/11-django-react-frontend:latest                                                 0.0s
 => => unpacking to docker.io/library/11-django-react-frontend:latest                                              0.6s
 => [frontend] resolving provenance for metadata file                                                              0.0s
[+] Running 5/5
 ✔ 11-django-react-frontend         Built                                                                          0.0s 
 ✔ 11-django-react-backend          Built                                                                          0.0s 
 ✔ Network django-react-net         Created                                                                        0.0s 
 ✔ Container django-react-backend   Started                                                                        0.5s 
 ✔ Container django-react-frontend  Started                                                                        0.4s 

~/VSCodes/ASKK-25988/Lab6/11-django-react % docker compose ps
NAME                    IMAGE                      COMMAND                  SERVICE    CREATED          STATUS          PORTS
django-react-backend    11-django-react-backend    "bash -lc 'python ma…"   backend    22 seconds ago   Up 21 seconds   0.0.0.0:8000->8000/tcp, [::]:8000->8000/tcp
django-react-frontend   11-django-react-frontend   "docker-entrypoint.s…"   frontend   22 seconds ago   Up 21 seconds   0.0.0.0:5173->5173/tcp, [::]:5173->5173/tcp

~/VSCodes/ASKK-25988/Lab6/11-django-react % docker compose down
[+] Running 3/3
 ✔ Container django-react-frontend  Removed                                                                        0.2s 
 ✔ Container django-react-backend   Removed                                                                        0.2s 
 ✔ Network django-react-net         Removed                                                                        0.2s 
```

**Screenshot:**

![Pełny stos aplikacji uruchomiony](image-5.png)

Rys. 6 - Pełny stos aplikacji uruchomiony.

---

##### Zadania do samodzielnego wykonania

##### Zadanie 1 — ELK Stack

**Opis:** Utworzono plik `docker-compose.yaml` zawierający stos: Elasticsearch, Logstash i Kibana wraz z healthcheckami, konfiguracją logów i kolejnością uruchamiania: Elasticsearch -> Logstash, Kibana. Skonfigurowano Elasticsearch jako jedyny węzeł, udostępniono jego porty, żeby 2 pozostałe usługi mogły się z nim komunikować, włączono autentykację i dla uproszczenia wyłączono weryfikację TLS. Skonfigurowano połączenie Logstasha z Elasticsearchem, porty na których ma nasłuchiwać i destynację, do której ma wysyłać dane (Elasticsearch). Skonfigurowano również połączenie Kibana z Elasticsearch. Na koniec zalogowano się do Kibana, wysłano sztuczne requesty do Logstasha i odczytano je z dashboarda utworzonego w Kibana.

**Użyte polecenia:**

```zsh
mkdir -p ~/VSCodes/ASKK-25988/Lab6/elk && cd ~/VSCodes/ASKK-25988/Lab6/elk

docker-compose up -d

# Zalogowanie się do Kibana
http://localhost:5601

# Symulowane requesty do Logstasha, część zakończona sukcesem a część niepowodzeniem
for i in {1..20}; do
  STATUS=$([ $((i % 5)) -eq 0 ] && echo 500 || echo 200)
  LATENCY=$((RANDOM % 450 + 20))
  echo "{\"service\":\"auth-api\",\"status\":$STATUS,\"latency_ms\":$LATENCY,\"endpoint\":\"/login\"}" | nc -w 1 localhost 5001
done

docker-compose down -v
```

**Wynik działania:**

```zsh
~/VSCodes/ASKK-25988/Lab6/11-django-react % mkdir -p ~/VSCodes/ASKK-25988/Lab6/elk && cd ~/VSCodes/ASKK-25988/Lab6/elk
~/VSCodes/ASKK-25988/Lab6/elk %

~/VSCodes/ASKK-25988/Lab6/elk % docker-compose up -d  
[+] Running 6/6
 ✔ Network elk_default            Created                                                                          0.0s 
 ✔ Volume elk_es_data             Created                                                                          0.0s 
 ✔ Container elasticsearch        Healthy                                                                         16.3s 
 ✔ Container kibana               Started                                                                         16.6s 
 ✔ Container logstash             Started                                                                         16.5s 
 ✔ Container elasticsearch-setup  Started                                                                         16.6s

~/VSCodes/ASKK-25988/Lab6/elk % for i in {1..20}; do
  STATUS=$([ $((i % 5)) -eq 0 ] && echo 500 || echo 200)
  LATENCY=$((RANDOM % 450 + 20))
  echo "{\"service\":\"auth-api\",\"status\":$STATUS,\"latency_ms\":$LATENCY,\"endpoint\":\"/login\"}" | nc -w 1 localhost 5001
done

~/VSCodes/ASKK-25988/Lab6/elk % docker-compose down -v
[+] Running 6/6
 ✔ Container logstash             Removed                                                                          1.4s 
 ✔ Container elasticsearch-setup  Removed                                                                          0.0s 
 ✔ Container kibana               Removed                                                                          0.9s 
 ✔ Container elasticsearch        Removed                                                                          1.3s 
 ✔ Volume elk_es_data             Removed                                                                          0.0s 
 ✔ Network elk_default            Removed                                                                          0.2s
```

**Screenshot:**

![odfiltrowane rekordy z logstasha](image-6.png)

Rys. 7 - Wysłane wcześniej requesty widocznie na dashboardzie w Kibana, odfiltrowane po statusie `500`.

---

##### Zadanie 2 — CI/CD lokalne

**Opis:** Utworzono plik `docker-compose.yaml` z Gitea i Drone, następnie zarejestrowano aplikację Drone w Gitea, utworzono repozytorium, dodano skrypt automatyzacji `drone.yml` i przetestowano czy jego uruchomienie będzie monitorowalne w Drone.

**Użyte polecenia:**

```zsh
mkdir -p ~/VSCodes/ASKK-25988/Lab6/local-ci-cd && cd ~/VSCodes/ASKK-25988/Lab6/local-ci-cd

docker-compose up -d

# Manualna autoryzacja Gitea dla Drone
http://192.168.1.197:8080

# Dodanie repozytorium i prostego pipeline w Gitea
http://192.168.1.197:3000

# Synchronizacja Drone z Gitea i aktywacja repozytorium
http://192.168.1.197:8080

docker-compose down -v
```

**Wynik działania:**

```zsh
~/VSCodes/ASKK-25988/Lab6/elk % mkdir -p ~/VSCodes/ASKK-25988/Lab6/local-ci-cd && cd ~/VSCodes/ASKK-25988/Lab6/local-ci-cd
~/VSCodes/ASKK-25988/Lab6/local-ci-cd %

~/VSCodes/ASKK-25988/Lab6/local-ci-cd % docker-compose up -d               
[+] Running 8/8
 ✔ Network local-ci-cd_default       Created                                                                       0.0s 
 ✔ Volume local-ci-cd_drone-data     Created                                                                       0.0s 
 ✔ Volume local-ci-cd_shared-config  Created                                                                       0.0s 
 ✔ Volume local-ci-cd_gitea-data     Created                                                                       0.0s 
 ✔ Container gitea                   Healthy                                                                       5.9s 
 ✔ Container gitea-init              Exited                                                                        6.4s 
 ✔ Container drone-server            Healthy                                                                      12.0s 
 ✔ Container drone-runner            Started                                                                      12.1s

~/VSCodes/ASKK-25988/Lab6/local-ci-cd % docker-compose down -v
[+] Running 8/8
 ✔ Container drone-runner            Removed                                                                       0.1s 
 ✔ Container drone-server            Removed                                                                       1.2s 
 ✔ Container gitea-init              Removed                                                                       0.0s 
 ✔ Container gitea                   Removed                                                                       0.3s 
 ✔ Volume local-ci-cd_drone-data     Removed                                                                       0.0s 
 ✔ Volume local-ci-cd_gitea-data     Removed                                                                       0.0s 
 ✔ Volume local-ci-cd_shared-config  Removed                                                                       0.0s 
 ✔ Network local-ci-cd_default       Removed                                                                       0.2s
```

**Screenshot:**

![skonfigurowany drone](image-7.png)

Rys. 8 - Drone skonfigurowany do współpracy z Gitea.

---

#### 4. Pliki konfiguracyjne

##### Dockerfile

```dockerfile
# - brak -
```

##### docker-compose.yaml

##### Zadanie 1

```yaml
x-logging: &default-logging
  driver: "json-file"
  options:
    max-size: "10m"
    max-file: "3"

services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:${ELASTIC_VERSION}
    container_name: elasticsearch
    restart: unless-stopped
    environment:
      - ELASTIC_PASSWORD=${ELASTIC_PASSWORD}
    volumes:
      - ./elasticsearch/config/elasticsearch.yml:/usr/share/elasticsearch/config/elasticsearch.yml:ro
      - es_data:/usr/share/elasticsearch/data
    ports:
      - "9200:9200"
    logging: *default-logging
    healthcheck:
      test: ["CMD-SHELL", "curl -s -u elastic:${ELASTIC_PASSWORD} http://localhost:9200/_cluster/health | grep -vq '\"status\":\"red\"'"]
      interval: 15s
      timeout: 10s
      retries: 10
      start_period: 30s
  
  elasticsearch-setup:
    image: docker.elastic.co/elasticsearch/elasticsearch:${ELASTIC_VERSION}
    container_name: elasticsearch-setup
    restart: "no"
    environment:
      - ELASTIC_PASSWORD=${ELASTIC_PASSWORD}
      - KIBANA_SYSTEM_PASSWORD=${KIBANA_SYSTEM_PASSWORD}
    depends_on:
      elasticsearch:
        condition: service_healthy
    command: >
      bash -c '
        echo "Setting kibana_system password...";
        until curl -s -X POST -u "elastic:${ELASTIC_PASSWORD}" \
          -H "Content-Type: application/json" \
          -d "{\"password\":\"${KIBANA_SYSTEM_PASSWORD}\"}" \
          "http://elasticsearch:9200/_security/user/kibana_system/_password" | grep -q "{}"; do
          sleep 2;
        done;
        echo "kibana_system password set successfully.";
      '

  logstash:
    image: docker.elastic.co/logstash/logstash:${ELASTIC_VERSION}
    container_name: logstash
    restart: unless-stopped
    environment:
      - ELASTIC_PASSWORD=${ELASTIC_PASSWORD}
    volumes:
      - ./logstash/config/logstash.yml:/usr/share/logstash/config/logstash.yml:ro
      - ./logstash/pipeline:/usr/share/logstash/pipeline:ro
    ports:
      - "5044:5044"
      - "5001:5000/tcp"
      - "5001:5000/udp"
    logging: *default-logging
    depends_on:
      elasticsearch:
        condition: service_healthy
    healthcheck:
      test: ["CMD-SHELL", "curl -s http://localhost:9600/_node/stats | grep -q '\"status\":\"green\"'"]
      interval: 15s
      timeout: 10s
      retries: 10
      start_period: 40s

  kibana:
    image: docker.elastic.co/kibana/kibana:${ELASTIC_VERSION}
    container_name: kibana
    restart: unless-stopped
    environment:
      - KIBANA_SYSTEM_PASSWORD=${KIBANA_SYSTEM_PASSWORD}
    volumes:
      - ./kibana/config/kibana.yml:/usr/share/kibana/config/kibana.yml:ro
    ports:
      - "5601:5601"
    logging: *default-logging
    depends_on:
      elasticsearch:
        condition: service_healthy
    healthcheck:
      test: ["CMD-SHELL", "curl -s -I http://localhost:5601/api/status | grep -q 'HTTP/1.1 200'"]
      interval: 15s
      timeout: 10s
      retries: 10
      start_period: 40s

volumes:
  es_data:
```

##### Zadanie 2

```yaml
services:
  gitea:
    image: gitea/gitea:latest
    container_name: gitea
    restart: unless-stopped
    environment:
      - USER_UID=1000
      - USER_GID=1000
      - GITEA__security__INSTALL_LOCK=true
      - GITEA__database__DB_TYPE=sqlite3
      - GITEA__server__DOMAIN=${HOST_ADDRESS}
      - GITEA__server__ROOT_URL=http://${HOST_ADDRESS}:3000/
      - GITEA__server__SSH_PORT=2222
      - GITEA__security__ALLOWED_HOST_LIST=private,${HOST_ADDRESS}
    ports:
      - "3000:3000"
      - "2222:22"
    volumes:
      - gitea-data:/data
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/api/healthz"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 15s

  gitea-init:
    image: gitea/gitea:latest
    container_name: gitea-init
    restart: "no"
    depends_on:
      gitea:
        condition: service_healthy
    environment:
      - USER_UID=1000
      - USER_GID=1000
      - GITEA_WORK_DIR=/data/gitea
      - GITEA_CUSTOM=/data/gitea
      - HOST_ADDRESS=${HOST_ADDRESS}
      - GITEA_ADMIN_USER=${GITEA_ADMIN_USER}
      - GITEA_ADMIN_PASSWORD=${GITEA_ADMIN_PASSWORD}
      - GITEA_ADMIN_EMAIL=${GITEA_ADMIN_EMAIL}
    volumes:
      - gitea-data:/data
      - shared-config:/config
    entrypoint: ["/bin/sh", "-c"]
    command:
      - |
        set -e
        if [ -f /config/drone.env ]; then
          echo "OAuth config already exists, skipping initialization."
          exit 0
        fi

        echo "Creating Gitea admin user..."
        su-exec git gitea admin user create \
          --config /data/gitea/conf/app.ini \
          --username "$${GITEA_ADMIN_USER}" \
          --password "$${GITEA_ADMIN_PASSWORD}" \
          --email "$${GITEA_ADMIN_EMAIL}" \
          --admin || true

        echo "Creating Drone OAuth2 application in Gitea..."
        RESPONSE=$$(curl -s -X POST "http://gitea:3000/api/v1/user/applications/oauth2" \
          -u "$${GITEA_ADMIN_USER}:$${GITEA_ADMIN_PASSWORD}" \
          -H "Content-Type: application/json" \
          -d "{\"name\":\"Drone CI\",\"redirect_uris\":[\"http://$${HOST_ADDRESS}:8080/login\"],\"confidential_client\":true}")

        CLIENT_ID=$$(printf '%s' "$$RESPONSE" | sed -n 's/.*"client_id":"\([^"]*\)".*/\1/p')
        CLIENT_SECRET=$$(printf '%s' "$$RESPONSE" | sed -n 's/.*"client_secret":"\([^"]*\)".*/\1/p')

        if [ -z "$$CLIENT_ID" ] || [ -z "$$CLIENT_SECRET" ]; then
          echo "Failed to create OAuth2 app: $$RESPONSE"
          exit 1
        fi

        cat <<EOF > /config/drone.env
        export DRONE_GITEA_CLIENT_ID="$$CLIENT_ID"
        export DRONE_GITEA_CLIENT_SECRET="$$CLIENT_SECRET"
        EOF

        echo "Gitea initialization complete."

  drone-server:
    image: drone/drone:2
    container_name: drone-server
    restart: unless-stopped
    depends_on:
      gitea-init:
        condition: service_completed_successfully
    environment:
      - DRONE_GITEA_SERVER=http://${HOST_ADDRESS}:3000
      - DRONE_RPC_SECRET=${DRONE_RPC_SECRET}
      - DRONE_SERVER_HOST=${HOST_ADDRESS}:8080
      - DRONE_SERVER_PROTO=http
      - DRONE_USER_CREATE=username:${GITEA_ADMIN_USER},admin:true,token:${DRONE_ADMIN_TOKEN}
    ports:
      - "8080:80"
    volumes:
      - drone-data:/data
      - shared-config:/config:ro
    entrypoint: ["/bin/sh", "-c", ". /config/drone.env && exec /bin/drone-server"]
    healthcheck:
      test: ["CMD-SHELL", "wget -q --spider http://localhost:80/healthz || exit 1"]
      interval: 15s
      timeout: 5s
      retries: 5
      start_period: 15s

  drone-runner:
    image: drone/drone-runner-docker:1
    container_name: drone-runner
    restart: unless-stopped
    depends_on:
      drone-server:
        condition: service_healthy
    environment:
      - DRONE_RPC_PROTO=http
      - DRONE_RPC_HOST=drone-server
      - DRONE_RPC_SECRET=${DRONE_RPC_SECRET}
      - DRONE_RUNNER_CAPACITY=2
      - DRONE_RUNNER_NAME=local-docker-runner
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    healthcheck:
      test: ["CMD-SHELL", "test -S /var/run/docker.sock || exit 1"]
      interval: 15s
      timeout: 5s
      retries: 3
      start_period: 10s

volumes:
  gitea-data:
  drone-data:
  shared-config:
```

##### Inne pliki

##### Zadanie 1

.env
```
ELASTIC_VERSION=8.17.0
ELASTIC_PASSWORD=elasticsecret
KIBANA_SYSTEM_PASSWORD=kibanasecret
```

elasticsearch/config/elasticsearch.yml
```yaml
cluster.name: "docker-cluster"
network.host: 0.0.0.0
discovery.type: single-node

xpack.security.enabled: true
xpack.security.http.ssl.enabled: false
xpack.security.transport.ssl.enabled: false
```

kibana/config/kibana.yml
```yaml
server.name: kibana
server.host: 0.0.0.0
elasticsearch.hosts: [ "http://elasticsearch:9200" ]
elasticsearch.username: "kibana_system"
elasticsearch.password: "${KIBANA_SYSTEM_PASSWORD}
```

logstash/config/logstash.yml
```yaml
http.host: "0.0.0.0"
xpack.monitoring.enabled: true
xpack.monitoring.elasticsearch.hosts: [ "http://elasticsearch:9200" ]
xpack.monitoring.elasticsearch.username: "elastic"
xpack.monitoring.elasticsearch.password: "${ELASTIC_PASSWORD}"
```

logstash/pipeline/logstash.conf
```conf
input {
  beats {
    port => 5044
  }
  tcp {
    port => 5000
    codec => json_lines
  }
}

filter {
  # Add parsing rules here (e.g., grok, mutate, date)
}

output {
  elasticsearch {
    hosts => ["http://elasticsearch:9200"]
    user => "elastic"
    password => "${ELASTIC_PASSWORD}"
    index => "logstash-%{+YYYY.MM.dd}"
  }
}
```

##### Zadanie 2

.env
```
HOST_ADDRESS=192.168.1.197
GITEA_ADMIN_USER=gitea_admin
GITEA_ADMIN_PASSWORD=gitea_admin_secret
GITEA_ADMIN_EMAIL=admin@example.local
DRONE_RPC_SECRET=drone-rpc-secret
DRONE_ADMIN_TOKEN=dron-admin-token
```

---

#### 5. Napotkane problemy i ich rozwiązania

| Problem | Rozwiązanie |
|---------|-------------|
| Podczas wysyłania zapytań w ćwiczeniu 3.1 na serwer Nginx zwracane były te same hosty mimo load balancingu. Mimo tego, że kontener `app` zwracał wyniki z 3 różnych hostów to adresy IP dwóch pozostałych hostów były ignorowane, ponieważ kontener `app` został przeskalowany po tym jak uruchomiony został serwer Nginx. W wyniku tego Nginx już zapisał zcachowany adres IP dla kontenera `app` i go reużywał (Nginx tworzy wpisy DNS tylko raz na starcie). | Po przeskalowaniu kontenera `app` do 3 instancji wczytano na nowo konfigurację serwera Nginx poleceniem `docker compose exec nginx nginx -s reload`. |
| Kontener aplikacji frontend w ćwiczeniu 7.1 nie uruchamiał się i wyświetlał błąd:<br/>`/usr/src/app/node_modules/rollup/dist/native.js:83`<br/>`throw new Error(`<br/>`^`</br>``Error: Cannot find module @rollup/rollup-linux-arm64-musl. npm has a bug related to optional dependencies (https://github.com/npm/cli/issues/4828). Please try `npm i` again after removing both package-lock.json and node_modules directory``.<br/> Problem okazał się zaciągnięty cały kod pochodzący z repozytorium z materiałami pomocnicznymi razem z plikiem `package-lock.json`, który zawierał opcjonalne zależności dla specyficznego systemu operacyjnego, na którym został wygenerowany natomiast brakowało mu pewnych zależności, których wymaga moja konfiguracja MacOS + Docker Desktop. Docker nie reewaluuje zależności jeśli widzi plik `lock` - zamiast tego w pełni ufa temu plikowi co do jego kompletności i niedoinstalowuje dodatkowych zależności. |  Rozwiązaniem problemu na mojej maszynie było usunięcie pliku `package-lock.json` i wygenerowanie go na nowo. |

---

#### 6. Wnioski

W ramach laboratorium nauczyłem się konfigurować różne środowiska (dev/prod) z override files, używać profiles do warunkowego uruchamiania usług, konfigurować Nginx jako reverse proxy z load balancingiem, uruchamiać stos monitoringu (Prometheus + Grafana), zarządzać sekretami w Docker Compose i konfigurować logowanie kontenerów. W trakcie laboratorium pokazano jak ważne są override-files i profile dla aplikacji wielośrodowiskowych oraz pokazano znaczenie mechanizmu `secrets` dla bezpiecznego wstrzykiwania wrażliwych danych do kontenera. W trakcie laboratorium napotkano tylko 2 drobne problemy z cachowaniem DNS serwera Nginx i brakiem wszystkich zależności w pliku `package-lock.json`, które rozwiązano kolejno poprzez wczytanie na nowo konfiguracji Nginxa i wygenerowanie na nowo pliku `package-lock.json`. Najciekawszym okazał się proces skalowania aplikacji i testowania load balancingu.

---

#### 7. Bibliografia / źródła

- [Docker Documentation](https://docs.docker.com/)
