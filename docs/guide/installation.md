> For AI agents: the complete documentation index is available at /docs/llms.txt, the full documentation bundle is available at /docs/llms-full.txt.

# Installation

Simple Invoices is a web-based invoice management system: free, open-source, and self-hosted. It lets you create, manage, and send invoices from any device with a browser. Which you can install and run on your own server.

Simple Invoices can be installed in multiple ways. Choose the one that fits your setup.

##Recommended
 Docker
Docker is the fastest way to get running. Pick your database:


**SQLite**

No database setup needed:
```bash
docker run -d --name simpleinvoices \
  -p 8080:80 \
  -e DB_ENGINE=sqlite \
  simpleinvoices/simpleinvoices:latest
```
Visit [http://localhost:8080](http://localhost:8080)


**MySQL (Compose)**

```yaml
services:
  app:
    image: simpleinvoices/simpleinvoices:latest
    ports: ["8080:80"]
    environment:
      DB_ENGINE: mysql
      DB_HOST: db
      DB_NAME: simpleinvoices
      DB_USER: si
      DB_PASSWORD: sipass
  db:
    image: mysql:8.0
    environment:
      MYSQL_DATABASE: simpleinvoices
      MYSQL_USER: si
      MYSQL_PASSWORD: sipass
      MYSQL_ROOT_PASSWORD: rootpass
```
Save as `docker-compose.yml`, run `docker compose up -d`


**PostgreSQL (Compose)**

```yaml
services:
  app:
    image: simpleinvoices/simpleinvoices:latest
    ports: ["8080:80"]
    environment:
      DB_ENGINE: pgsql
      DB_HOST: db
      DB_NAME: simpleinvoices
      DB_USER: si
      DB_PASSWORD: sipass
  db:
    image: postgres:16
    environment:
      POSTGRES_DB: simpleinvoices
      POSTGRES_USER: si
      POSTGRES_PASSWORD: sipass
```
Save as `docker-compose.yml`, run `docker compose up -d`


**MariaDB (Compose)**

```yaml
services:
  app:
    image: simpleinvoices/simpleinvoices:latest
    ports: ["8080:80"]
    environment:
      DB_ENGINE: mysql
      DB_HOST: db
      DB_NAME: simpleinvoices
      DB_USER: si
      DB_PASSWORD: sipass
  db:
    image: mariadb:11
    environment:
      MYSQL_DATABASE: simpleinvoices
      MYSQL_USER: si
      MYSQL_PASSWORD: sipass
      MYSQL_ROOT_PASSWORD: rootpass
```
Save as `docker-compose.yml`, run `docker compose up -d`


👉 **[Full Docker guide →](/docs/guide/installation-docker.md)**

- No PHP or database setup required on your host
- Multi-stage build handles frontend assets automatically
- Supports MySQL, PostgreSQL, MariaDB, and SQLite
- Automatic database migration on startup

## Manual Installation

For advanced users who prefer full control, or when running on shared hosting / existing LAMP stacks.

👉 **[Manual Installation →](/docs/guide/installation-manual.md)**

- Requires PHP 8.1+, a web server, and a database
- Manual dependency installation with Composer and npm
- Full control over the server environment

## Post-Installation (both methods)

Once installed, follow the same first-run steps:

- Set the admin password on first login
- Configure email settings under **Settings → System Preferences**
- Add billers, customers, and products before creating invoices
- Review and adjust tax rates and payment types
