# MySQL + Apache (PHP) + phpMyAdmin

## 1. Zainstaluj Docker Desktop

1. Otwórz menu Start, wpisz `terminal` i naciśnij Enter.
2. Wklej polecenie i naciśnij Enter:

   ```bash
   winget install --id Docker.DockerDesktop -e
   ```

3. Po instalacji uruchom ponownie komputer.
4. Włącz **Docker Desktop** z menu Start i poczekaj, aż się uruchomi. Musi być włączony przez cały czas pracy.

## 2. Pobierz pliki z GitHuba

1. Na górze tej strony kliknij zielony przycisk **<> Code**.
2. Wybierz **Download ZIP**.
3. Przenieś pobrany plik ZIP na pulpit.
4. Kliknij go prawym przyciskiem myszy, wybierz **Wyodrębnij wszystkie...** i kliknij **Wyodrębnij**.

Nie uruchamiaj niczego z wnętrza pliku ZIP. Najpierw trzeba go rozpakować.

## 3. Uruchom kontenery

1. Otwórz rozpakowany folder na pulpicie. Wchodź głębiej, aż zobaczysz plik `docker-compose.yml`.
2. Kliknij prawym przyciskiem myszy puste miejsce w tym folderze i wybierz **Otwórz w terminalu**.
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

Przy pierwszym uruchomieniu obok pliku `docker-compose.yml` utworzą się dwa foldery:

- `www_webside/` — tu zapisuj swoje pliki PHP i HTML. Plik `index.php` z tego folderu otworzy się pod adresem http://localhost:8080. Dopóki folder jest pusty, strona pokazuje błąd 403.
- `mysql_data/` — tu MySQL przechowuje bazy danych. Nie zmieniaj ani nie usuwaj plików z tego folderu, bo stracisz swoje bazy.
