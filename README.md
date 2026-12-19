# MySQL + Apache (PHP) + phpMyAdmin

## 1. Zainstaluj Docker Desktop

1. Otwórz menu Start, wpisz `terminal` i naciśnij Enter.
2. Wklej polecenie i naciśnij Enter:

   ```bash
   winget install --id Docker.DockerDesktop -e
   ```

3. Po instalacji uruchom ponownie komputer.
4. Włącz Docker Desktop z menu Start i poczekaj, aż się uruchomi. Musi być włączony przez cały czas pracy.

## 2. Pobierz pliki z GitHuba

1. Na górze tej strony kliknij zielony przycisk "Code".
2. Wybierz "Download ZIP".
3. Przenieś pobrany plik ZIP na pulpit.
4. Kliknij go prawym przyciskiem myszy, wybierz "Wyodrębnij wszystkie..." i kliknij "Wyodrębnij".

Nie uruchamiaj niczego z wnętrza pliku ZIP. Najpierw trzeba go rozpakować.

## 3. Uruchom kontenery

1. Otwórz rozpakowany folder na pulpicie. Wchodź głębiej, aż zobaczysz plik `docker-compose.yml`.
2. Kliknij prawym przyciskiem myszy puste miejsce w tym folderze i wybierz "Otwórz w terminalu".
3. Wpisz polecenie i naciśnij Enter:

   ```bash
   docker compose up -d
   ```

Pierwsze uruchomienie trwa kilka minut, bo Docker pobiera potrzebne pliki z internetu. Polecenie uruchamia wszystkie kontenery w jednej wspólnej sieci (`webnet`).

## 4. Otwórz w przeglądarce

| Usługa | Adres |
|--------|-------|
| Strona WWW (Apache + PHP) | http://localhost:8080 |
| phpMyAdmin | http://localhost:8081 |

## 5. Foldery

Przy pierwszym uruchomieniu obok pliku `docker-compose.yml` utworzą się foldery:

- `www_webside/`: tu zapisuj swoje pliki PHP i HTML. Plik `index.php` z tego folderu otworzy się pod adresem http://localhost:8080. Dopóki folder jest pusty, strona pokazuje błąd 403.
- `mysql_data/`: tu MySQL przechowuje bazy danych. Nie zmieniaj ani nie usuwaj plików z tego folderu, bo stracisz swoje bazy.
- `n8n_data/` i `nodered_data/`: dane dodatków z punktu 6. Pojawią się dopiero po ich uruchomieniu.

## 6. Dodatki (opcjonalnie): n8n, Node-RED i Mosquitto

Aby uruchomić także dodatki, wpisz w tym samym folderze:

```bash
docker compose --profile dodatki up -d
```

| Dodatek | Adres | Do czego służy |
|---------|-------|----------------|
| n8n | http://localhost:5678 | automatyzacja: łączenie aplikacji i usług w przeglądarce |
| Node-RED | http://localhost:1880 | programowanie z klocków, czujniki i urządzenia |
| Mosquitto | port `1883` | odbiera i przekazuje wiadomości MQTT, np. z ESP32 (nie ma strony w przeglądarce) |

Przy pierwszym wejściu n8n poprosi o założenie konta. Konto zapisuje się w folderze `n8n_data/`, więc w domu zalogujesz się tym samym hasłem.

Dane do połączeń w n8n i Node-RED:

| Usługa | Host | Port | Pozostałe dane |
|--------|------|------|----------------|
| MySQL | `mysql` | `3306` | baza `mydb`, użytkownik `dbuser`, hasło `dbpassword` |
| MQTT | `mosquitto` | `1883` | bez hasła |

W programie na ESP32 zamiast `mosquitto` wpisz adres IP swojego komputera. ESP32 i komputer muszą być w tej samej sieci.

Aby wyłączyć wszystko razem z dodatkami, wpisz:

```bash
docker compose --profile dodatki down
```

## 7. Przenoszenie pracy do domu

Cała Twoja praca jest w jednym folderze: strona, bazy danych oraz projekty z n8n i Node-RED.

1. W folderze z plikiem `docker-compose.yml` otwórz terminal i wyłącz kontenery:

   ```bash
   docker compose --profile dodatki down
   ```

   Zawsze rób to przed kopiowaniem. Kopia zrobiona przy włączonych kontenerach może mieć uszkodzoną bazę.

2. Skopiuj cały folder na pendrive albo spakuj go do ZIP.
3. W domu zainstaluj Docker Desktop (punkt 1), przenieś folder na pulpit i uruchom kontenery tak jak w punkcie 3 lub 6.

Gdy wracasz z pracą do szkoły, zrób to samo w drugą stronę. Jeśli na komputerze jest już stara wersja folderu, najpierw wyłącz w niej kontenery (polecenie z kroku 1) i usuń ją. Nie wklejaj nowego folderu na stary, bo pliki bazy się wymieszają.
