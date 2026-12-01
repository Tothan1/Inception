# Developer Documentation — Inception

## Environment Setup from Scratch

### 1. System Prerequisites
Install Docker, the Docker Compose plugin, GNU Make, Git, and OpenSSL on a Debian host:
```bash
sudo apt-get update
sudo apt-get install -y docker.io docker-compose-plugin make git openssl
sudo usermod -aG docker $USER
newgrp docker
```

Configure local domain resolution in `/etc/hosts`:
```bash
echo "127.0.0.1 tle-rhun.42.fr" | sudo tee -a /etc/hosts
```

### 2. Cloning the Repository and Adding `.env` and `secrets/`
Because `.env` and `secrets/*.txt` contain sensitive credentials, they are ignored by Git (`.gitignore`) and must be placed into the repository after cloning.

#### Option A: Copy existing `.env` and `secrets/` into the cloned repository
If you already have a backup of your configuration files (for example in `~/backup_inception/`):
```bash
git clone <repository_url> Inception
cd Inception

# Copy .env into srcs/ and the secrets directory to the repository root
cp ~/backup_inception/.env srcs/.env
cp -r ~/backup_inception/secrets ./secrets

# Restrict file permissions to the owner
chmod 600 srcs/.env secrets/*.txt
```

#### Option B: Create `srcs/.env` and `secrets/` manually after `git clone`
If deploying on a fresh environment without pre-existing files:
```bash
git clone <repository_url> Inception
cd Inception

# 1. Create the srcs/.env file
cat << 'EOF' > srcs/.env
# Wordpress SETUP
DOMAIN_NAME=tle-rhun.42.fr
SITE_TITLE=Inception
ADMIN_USER=goat
ADMIN_EMAIL=tle-rhun@student.42.fr
USER_LOGIN=42
USER_EMAIL=42@student.42.fr

# MYSQL SETUP
MYSQL_USER=tle-rhun
MYSQL_DATABASE=Wordpressdb
EOF

# 2. Create the secrets directory and password files
mkdir -p secrets
echo "your_db_root_password" > secrets/db_root_password.txt
echo "your_db_user_password" > secrets/db_password.txt
echo "your_wp_admin_password" > secrets/wp_admin_password.txt
echo "your_wp_user_password" > secrets/wp_user_password.txt

# 3. Secure permissions
chmod 600 srcs/.env secrets/*.txt
```

---

## Project Structure

```text
Inception/
├── Makefile
├── README.md
├── USER_DOC.md
├── DEV_DOC.md
├── .gitignore
├── secrets/                          # Ignored by Git
│   ├── db_password.txt
│   ├── db_root_password.txt
│   ├── wp_admin_password.txt
│   └── wp_user_password.txt
└── srcs/
    ├── .env                          # Ignored by Git
    ├── docker-compose.yml
    └── requirements/
        ├── mariadb/
        │   ├── Dockerfile
        │   ├── conf/
        │   └── tools/
        ├── nginx/
        │   ├── Dockerfile
        │   ├── conf/
        │   └── tools/
        └── wordpress/
            ├── Dockerfile
            ├── conf/
            └── tools/
```

---

## Building and Launching the Infrastructure

The root `Makefile` wraps `docker compose -f srcs/docker-compose.yml` and ensures host volume directories exist before building:

1. **Create host directories and build/start containers:**
   ```bash
   make up
   ```
   This executes `mkdir -p /home/tle-rhun/data/mariadb /home/tle-rhun/data/wordpress` and runs `docker compose -f srcs/docker-compose.yml up -d --build`.

2. **Image Build Details:**
   * All three images (`mariadb:1.0`, `wordpress:1.0`, `nginx:1.0`) are built locally from `debian:bookworm`.
   * Entrypoint scripts read credentials from `/run/secrets/` on first boot and end with `exec` to launch each service daemon in the foreground as **PID 1**:
     * MariaDB: `exec mysqld_safe --bind-address=0.0.0.0`
     * WordPress: `exec php-fpm8.2 -F`
     * NGINX: `nginx -g "daemon off;"`

---

## Managing Containers, Volumes, and Network

* **Verify PID 1 processes inside containers:**
  ```bash
  docker top nginx
  docker exec wordpress ps aux
  docker exec mariadb ps aux
  ```
* **Open an interactive shell inside a container:**
  ```bash
  docker exec -it wordpress bash
  docker exec -it mariadb bash
  docker exec -it nginx sh
  ```
* **Inspect the bridge network and container DNS resolution:**
  ```bash
  docker network inspect srcs_inception_network
  ```
* **Inspect named volumes and mount points:**
  ```bash
  docker volume ls
  docker volume inspect srcs_mariadb_data srcs_wordpress_data
  ```
* **Test automatic container restart on failure (`restart: always`):**
  ```bash
  docker exec wordpress kill -15 1 && sleep 3 && docker ps
  ```

---

## Data Storage and Persistence

Data is persisted across container restarts and removals through two named Docker volumes configured with local bind options in `srcs/docker-compose.yml`:

| Volume Name | Host Path | Container Mount Path | Purpose |
| :--- | :--- | :--- | :--- |
| `mariadb_data` | `/home/tle-rhun/data/mariadb` | `/var/lib/mysql` | MariaDB database files |
| `wordpress_data` | `/home/tle-rhun/data/wordpress` | `/var/www/html/wordpress` | WordPress core, themes, and uploads |

* Running `make stop` or `make down` stops/removes containers without deleting data in `/home/tle-rhun/data/`.
* Running `make fclean` removes containers, custom images, Docker volumes, and clears `/home/tle-rhun/data/*` to allow a clean deployment from scratch.

