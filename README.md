# MySQL + Apache + phpMyAdmin — Docker Stack

Gotowe środowisko deweloperskie oparte na Docker Compose, zawierające:
- **MySQL 8.0** — relacyjna baza danych
- **Apache z PHP 8.2** — serwer WWW do hostowania stron
- **phpMyAdmin** — graficzny interfejs zarządzania bazą danych

---

## Wymagania

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Windows/macOS) lub Docker Engine (Linux)
- Docker Compose v2+

---

## Struktura projektu

```
MySQL_Apache_phpMyAdmin/
├── docker-compose.yml   # Konfiguracja wszystkich usług Docker
├── mysql_data/          # Dane bazy MySQL (mapowane z kontenera)
└── www_webside/         # Pliki strony WWW serwowanej przez Apache
```

### `mysql_data/`
Folder przechowuje **pliki danych MySQL** zmapowane z kontenera. Dzięki temu dane bazy nie są tracone po zatrzymaniu lub usunięciu kontenera. Nie należy ręcznie edytować zawartości tego folderu.

### `www_webside/`
Folder na **pliki strony internetowej** — HTML, PHP, CSS, JS itp. Zawartość tego folderu jest automatycznie serwowana przez Apache pod adresem `http://localhost:8080`. Wystarczy umieścić tutaj swoje pliki, aby były dostępne w przeglądarce.

---

## Instlalacja Docker'a 
```bash
winget download --id Docker.DockerDesktop -e
```
wejdź do menu start(windows) i przeprować końcową instalację docker-desktop. (domyślne ustawienia)
uruchom ponownie komputer


## Uruchomienie
Wchodzimy do rozpakowanego archiwum i odszukujemy docker-compose.yml
wybieramy prawy przycisk myszy -> terminal, wpisz `docker -v` by sprawdzić czy jest zainstalowany.
uruchom z menu start Docker Desktop.
następnie wpisz w terminalu :
```bash
docker compose up -d
```
(pobieranie obrazów - chwilę trwa, należy potwierdzać opcje o które pyta)

Flaga `-d` uruchamia kontenery w tle (tryb _detached_).

---

## Dostęp do usług

| Usługa | Adres | Opis |
|--------|-------|------|
| Strona WWW | http://localhost:8080 | Pliki z folderu `www_webside/` |
| phpMyAdmin | http://localhost:8081 | Panel zarządzania bazą danych |

---

## Dane logowania

### MySQL

| Parametr | Wartość |
|----------|---------|
| Host (wewnętrzny) | `mysql` |
| Port | `3306` |
| Root password | `rootpassword` |
| Użytkownik | `dbuser` |
| Hasło użytkownika | `dbpassword` |
| Domyślna baza | `mydb` |

> **Ważne:** Przed wdrożeniem na serwer zmień hasła w pliku `docker-compose.yml`.

### phpMyAdmin

Zaloguj się jako `root` z hasłem `rootpassword` lub jako `dbuser` z hasłem `dbpassword`.

---

## Przydatne polecenia

```bash
# Uruchomienie kontenerów w tle
docker-compose up -d

# Podgląd statusu kontenerów
docker-compose ps

# Podgląd logów wszystkich usług
docker-compose logs -f

# Podgląd logów konkretnej usługi (np. mysql)
docker-compose logs -f mysql

# Zatrzymanie kontenerów (dane zostają zachowane)
docker-compose down

# Zatrzymanie i usunięcie wolumenów (UWAGA: usuwa dane bazy!)
docker-compose down -v
```

---

## Sieć

Wszystkie usługi działają w jednej sieci Docker o nazwie `webnet` (typ: bridge). Dzięki temu:
- Apache może łączyć się z MySQL używając nazwy hosta `mysql`
- phpMyAdmin komunikuje się z MySQL wewnętrznie bez eksponowania portu 3306 na zewnątrz

Przykład połączenia z MySQL w PHP:

```php
<?php
$pdo = new PDO('mysql:host=mysql;dbname=mydb', 'dbuser', 'dbpassword');
```

---

## Uwagi

- Folder `mysql_data/` jest automatycznie uzupełniany przy pierwszym uruchomieniu — nie należy go usuwać podczas pracy ze środowiskiem.
- Zmiany w plikach w `www_webside/` są widoczne **natychmiast** bez restartu kontenera.
- Środowisko przeznaczone jest do użytku **deweloperskiego** — nie należy używać go produkcyjnie bez odpowiedniego zabezpieczenia haseł i konfiguracji.
