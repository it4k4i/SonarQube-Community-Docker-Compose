# SonarQube Community Docker Compose

This project provides an easy way to run the **SonarQube Community Edition** locally on your PC or laptop using Docker Compose.
It contains **two versions**:

* **LTS (Long-Term Support)** → stable for production projects
* **Latest** → latest features for testing

---

## Project Structure

```
project/
├─ sonarqube-ce-lts/
│  ├─ docker-compose.yml
│  └─ plugins/
├─ sonarqube-ce-latest/
│  ├─ docker-compose.yml
│  └─ plugins/
```

* Each folder contains its own Compose file and a separate `plugins/` folder.
* This allows LTS and Latest to run in parallel without interfering with each other's data or plugins.
* JVM options for bether performance
---

## Plugins

To install custom plugins:

1. Download plugins compatible with the **SonarQube Community Edition**.
2. Place the `.jar` files in the respective `plugins/` folder:

* `sonarqube-ce-lts/plugins/` → Plugins for LTS only
* `sonarqube-ce-latest/plugins/` → Plugins for Latest only

3. Restart the respective SonarQube container to load the plugins.

**Example:**

```
sonarqube-ce-lts/
├─ plugins/
│  ├─ my-plugin.jar
sonarqube-ce-latest/
├─ plugins/
│  ├─ my-plugin.jar
```

---

## Requirements

* Docker
* Docker Compose (V2 recommended)

---

## JVM Options

This setup is based on the official SonarSource memory tuning guidelines:  
* https://community.sonarsource.com/t/sonarqube-memory-tuning-guidelines/31361

The configuration follows the recommended **basic setup** from the guide.

If you need to adjust JVM options (for example memory limits or garbage collection settings), please refer to the guide above for detailed explanations and best practices.

---

## Usage

### 1. Start SonarQube

Navigate to the desired folder:

```bash
cd sonarqube-ce-lts
docker compose up -d
```

or for Latest:

```bash
cd sonarqube-ce-latest
docker compose up -d
```

* LTS is by default available at **[http://localhost:9001](http://localhost:9001)**
* Latest is by default available at **[http://localhost:9000](http://localhost:9000)**

*(Ports can be adjusted in the Compose files)*

### 2. Stop SonarQube

```bash
docker compose down
```

### 3. View Logs

```bash
docker compose logs -f sonarqube
```

---

## Default Login

* **Username:** admin
* **Password:** admin

You will be prompted to change the password on first login.

---

## Example `docker-compose.yml` (SonarQube Latest)

```yaml
services:
  sonarqube:
    image: sonarqube:community
    container_name: sonarqube_latest
    ports:
      - "9000:9000"
    environment:
      SONAR_ES_BOOTSTRAP_CHECKS_DISABLE: true # Change to “false” if virtual memory limiting is active
      SONAR_JDBC_URL: jdbc:postgresql://sonar_db_latest:5432/${PG_DATABASE}
      SONAR_JDBC_USERNAME: ${PG_USERNAME}
      SONAR_JDBC_PASSWORD: ${PG_PASSWORD}

      # JVM Tuning (optinal)
      # https://community.sonarsource.com/t/sonarqube-memory-tuning-guidelines/31361
      SONAR_WEB_JAVAOPTS: "-Xmx1g" # Change if needed
      SONAR_CE_JAVAOPTS: "-Xmx1g"  # Change if needed
      SONAR_SEARCH_JAVAOPTS: "-Xmx2g -Xms2g" #Change if needed

    volumes:
      - sonarqube_conf_latest:/opt/sonarqube/conf
      - sonarqube_data_latest:/opt/sonarqube/data
      - sonarqube_extensions_latest:/opt/sonarqube/extensions
      - sonarqube_logs_latest:/opt/sonarqube/logs
      - sonarqube_temp_latest:/opt/sonarqube/temp
      - ./plugins:/opt/sonarqube/extensions/plugins
    depends_on:
      sonar_db_latest:  # Starting order, health check ensures readiness
        condition: service_healthy

  sonar_db_latest:
    image: postgres:17
    container_name: sonarqube_db_latest
    environment:
      POSTGRES_USER: ${PG_USERNAME}
      POSTGRES_PASSWORD: ${PG_PASSWORD}
      POSTGRES_DB: ${PG_DATABASE}
    volumes:
      - sonarqube_db_data_latest:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U sonar"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  sonarqube_conf_latest:
  sonarqube_data_latest:
  sonarqube_extensions_latest:
  sonarqube_logs_latest:
  sonarqube_temp_latest:
  sonarqube_db_data_latest:
```

*(For LTS, use `image: sonarqube:lts-community` and `postgres:15`, adjust port to 9001, container names and volume names.)*

---

## Reset SonarQube Data

To reset all data (SonarQube + PostgreSQL), delete the local folders in the respective environment:

```bash
rm -rf data logs extensions postgresql
```

---

## Notes

* Ensure your system has at least **2GB RAM free**, as SonarQube requires significant memory.
* If SonarQube fails to start, increase Docker memory limits (Docker Desktop → Settings → Resources).
* LTS and Latest use separate ports and volumes, so both can run in parallel.
