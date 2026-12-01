# User Documentation — Inception

## Overview of Services

This infrastructure deploys a secure, self-hosted WordPress website backed by MariaDB and served over HTTPS through NGINX:

* **NGINX**: Web server and TLS reverse proxy handling all incoming HTTPS traffic on port `443` (HTTP port `80` is closed).
* **WordPress (PHP-FPM)**: Content Management System accessible at `https://tle-rhun.42.fr` for visitors and registered users, and at `https://tle-rhun.42.fr/wp-admin` for site administration.
* **MariaDB**: Database server storing all website content, user accounts, comments, and WordPress settings.

---

## Starting and Stopping the Stack

All operations are executed from the root of the repository (`~/Inception`) using `make`:

* **Build and start the infrastructure:**
  ```bash
  make
  ```
* **Stop all running services (preserving state and containers):**
  ```bash
  make stop
  ```
* **Restart stopped services:**
  ```bash
  make start
  ```
* **Stop and remove containers and networks (keeping website data intact):**
  ```bash
  make down
  ```
* **Reset everything (removes containers, images, volumes, and all stored website data):**
  ```bash
  make fclean
  ```

---

## Accessing the Website and Administration Panel

### 1. Domain Configuration
Ensure that `tle-rhun.42.fr` points to your local machine in `/etc/hosts`:
```bash
127.0.0.1 tle-rhun.42.fr
```

### 2. Public Website
Open a browser and navigate to:
* `https://tle-rhun.42.fr`

Because the server uses a self-signed TLS certificate, your browser will display a security warning on first visit. Accept the certificate exception to load the site.

### 3. WordPress Administration & User Login
To log in as either the **administrator** or the **regular user**:
1. Navigate to `https://tle-rhun.42.fr/wp-admin` (or `https://tle-rhun.42.fr/wp-login.php`).
2. Enter the credentials configured for your account:
   * **Administrator account (`ADMIN_USER`)**: Grants full access to the WordPress Dashboard (posts, themes, plugins, users, and settings).
   * **Regular user account (`USER_LOGIN`)**: Grants standard author/subscriber access to publish or comment on posts without administrative privileges.

---

## Locating and Managing Credentials

Credentials and configuration parameters are split between two locations (both excluded from Git):

1. **Environment variables (`srcs/.env`)**:
   Contains non-sensitive configuration parameters:
   * WordPress setup: `DOMAIN_NAME`, `SITE_TITLE`, `ADMIN_USER`, `ADMIN_EMAIL`, `USER_LOGIN`, `USER_EMAIL`
   * MariaDB setup: `MYSQL_USER`, `MYSQL_DATABASE`
2. **Docker secrets (`secrets/`)**:
   Contains plain-text files holding sensitive passwords (mounted inside containers under `/run/secrets/`):
   * `secrets/db_root_password.txt` — MariaDB `root` password.
   * `secrets/db_password.txt` — MariaDB application user password.
   * `secrets/wp_admin_password.txt` — WordPress administrator password.
   * `secrets/wp_user_password.txt` — WordPress secondary user password.

To change any password, update the corresponding `.txt` file inside `secrets/` and rebuild the infrastructure with `make fclean && make`.

---

## Checking Service Health and Status

Run the following commands to verify that all services are operating properly:

* **Check running containers and exposed ports:**
  ```bash
  docker ps
  ```
  All three containers (`nginx`, `wordpress`, `mariadb`) must show the status `Up`, with only `0.0.0.0:443->443/tcp` exposed.

* **Inspect container logs:**
  ```bash
  docker compose -f srcs/docker-compose.yml logs
  ```

* **Test HTTPS and TLS connectivity from the terminal:**
  ```bash
  curl -kI [https://tle-rhun.42.fr](https://tle-rhun.42.fr)
  ```
  A valid setup returns an `HTTP/1.1 200 OK` (or `301`/`302`) response header over TLSv1.2/TLSv1.3.
