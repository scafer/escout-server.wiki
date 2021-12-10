Create a docker-compose file in the parent directory of escout-server and escout-web.

``` dockerfile
version: '3'

services:
  postgres:
    container_name: escout-postgres
    image: postgres
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: postgres
    volumes:
      - ./data/postgres:/var/lib/postgresql/data
      - ./escout-server/resources/database.sql:/docker-entrypoint-initdb.d/1-schema.sql
      - ./escout-server/resources/inserts.sql:/docker-entrypoint-initdb.d/2-data.sql
    ports:
      - "5432:5432"
    restart: always
    networks:
      - default

  escout-server:
    container_name: escout-server
    depends_on:
      - postgres
    ports:
      - "8081:80"
    environment:
      - DATABASE_URL=postgres://postgres:postgres@postgres:5432/postgres
      - DEFAULT_USER_ACCESS_LEVEL=2
    build:
      context: escout-server/escout/
      dockerfile: ./Dockerfile

  escout-web:
    container_name: escout-web
    depends_on:
      - escout-server
    ports:
      - "8082:80"
    environment:
      - ESCOUT_SERVER_URL=http://escout-server
    build:
      context: escout-web/escout/
      dockerfile: ./Dockerfile

```