# Strona (pliki PHP w folderze www_webside): http://localhost:8080
# phpMyAdmin: http://localhost:8081
# Połączenie z bazą w PHP: host "mysql", baza "mydb", użytkownik "dbuser", hasło "dbpassword"

services:

  mysql:
    image: mysql:26.10
    container_name: mysql_db
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: mydb
      MYSQL_USER: dbuser
      MYSQL_PASSWORD: dbpassword
    # dane są w /mysql_data, bo w domyślnym /var/lib/mysql powstaje linuksowe
    # dowiązanie mysql.sock, przez które Windows nie spakuje folderu do ZIP
    command: --datadir=/mysql_data
    volumes:
      - ./mysql_data:/mysql_data
    tmpfs:
      - /var/lib/mysql
    networks:
      - webnet
    healthcheck:
      # 127.0.0.1 zamiast localhost: localhost łączy się przez socket i przechodzi
      # już podczas inicjalizacji, zanim baza przyjmuje połączenia z sieci
      test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1"]
      interval: 5s
      timeout: 5s
      retries: 10
      start_period: 60s

  apache:
    # oficjalny obraz PHP nie ma sterowników MySQL, więc są tu doinstalowane
    build:
      dockerfile_inline: |
        FROM php:8.6-apache
        RUN docker-php-ext-install mysqli pdo_mysql
    container_name: apache_web
    restart: unless-stopped
    ports:
      - "8080:80"
    volumes:
      - ./www_webside:/var/www/html
    networks:
      - webnet
    depends_on:
      mysql:
        condition: service_healthy

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: phpmyadmin_ui
    restart: unless-stopped
    ports:
      - "8081:80"
    environment:
      PMA_HOST: mysql
      PMA_PORT: 3306
      PMA_USER: root
      PMA_PASSWORD: rootpassword
    networks:
      - webnet
    depends_on:
      mysql:
        condition: service_healthy

  # Dodatki, uruchamiane poleceniem:
  #   docker compose --profile dodatki up -d
  # Porty z 127.0.0.1 są dostępne tylko na tym komputerze

  n8n:
    # stała wersja, żeby dane przenoszone między komputerami zawsze pasowały
    image: n8nio/n8n:3.6.8
    container_name: n8n
    profiles: ["dodatki"]
    restart: unless-stopped
    ports:
      - "127.0.0.1:5678:5678"
    environment:
      TZ: Europe/Warsaw
      GENERIC_TIMEZONE: Europe/Warsaw
      N8N_DIAGNOSTICS_ENABLED: "false"
    volumes:
      - ./n8n_data:/home/node/.n8n
    networks:
      - webnet
    depends_on:
      mysql:
        condition: service_healthy

  nodered:
    # Node-RED z doinstalowaną obsługą MySQL i panelem z wykresami
    build:
      dockerfile_inline: |
        FROM nodered/node-red:latest
        RUN npm install --no-audit --no-fund --no-update-notifier node-red-node-mysql @flowfuse/node-red-dashboard
    container_name: nodered
    profiles: ["dodatki"]
    restart: unless-stopped
    ports:
      - "127.0.0.1:1880:1880"
    environment:
      TZ: Europe/Warsaw
    volumes:
      - ./nodered_data:/data
    networks:
      - webnet
    depends_on:
      mysql:
        condition: service_healthy

  mosquitto:
    # broker MQTT bez hasła, tylko do nauki, port 1883 jest dostępny z sieci,
    # żeby mogły się z nim łączyć urządzenia, np. ESP32
    image: eclipse-mosquitto:latest
    container_name: mosquitto
    profiles: ["dodatki"]
    restart: unless-stopped
    command: mosquitto -c /mosquitto-no-auth.conf
    tmpfs:
      - /mosquitto/data
      - /mosquitto/log
    ports:
      - "1883:1883"
    networks:
      - webnet

networks:
  webnet:
    driver: bridge
