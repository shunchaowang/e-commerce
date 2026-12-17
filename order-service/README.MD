# Order Service

Spring Boot service scaffold for order management. It uses Java 25, Gradle, and MySQL.

## Setup

From this directory, install the versions pinned by mise and start the local database:

```sh
mise install
docker compose up -d
./gradlew bootRun
```

The service connects to the `orders` database on `localhost:3306`. Set `DB_URL`, `DB_USERNAME`, and `DB_PASSWORD` to override the connection settings. Compose uses the same username and password defaults; set `DB_USERNAME`, `DB_PASSWORD`, or `MYSQL_ROOT_PASSWORD` in the environment to override them.

To stop MySQL, run:

```sh
docker compose down
```

## Build

Run `./gradlew build` from this directory, or `./gradlew :order-service:build` from the repository root.
