*This project has been created as part of the 42 curriculum by tle-rhun.*

# Inception

## Description

**Inception** is a system administration and containerization project whose goal is to design, build, and orchestrate a multi-container web infrastructure using **Docker** and **Docker Compose** inside a Debian virtual machine.

The infrastructure consists of three isolated services communicating over a dedicated bridge network, built from custom `Dockerfile`s based on the penultimate stable release of Debian (**Debian 12 Bookworm**):

* **NGINX (`nginx:1.0`)**: Acts as the sole entry point to the infrastructure, listening exclusively on port `443` with **TLSv1.2** and **TLSv1.3** encryption and forwarding PHP requests to WordPress via FastCGI.
* **WordPress + PHP-FPM (`wordpress:1.0`)**: Runs the WordPress CMS using `php-fpm` (port `9000` internally) without an embedded web server, configured automatically via `wp-cli`.
* **MariaDB (`mariadb:1.0`)**: Stores all WordPress application data, users, posts, and configuration in a dedicated relational database (port `3306` internally).

Each container executes a single main daemon directly as **PID 1** in the foreground (without infinite loops such as `tail -f` or `sleep infinity`) and is configured with `restart: always` to guarantee automatic recovery in case of failure.

---

## Project description

### Virtual Machines vs. Docker
* **Virtual Machines (VMs)** virtualize complete hardware stacks using a hypervisor, running a full guest operating system and kernel per instance. This provides strong hardware-level isolation at the cost of high RAM/CPU overhead and slower boot times.
* **Docker Containers** share the host operating system's Linux kernel while isolating processes, filesystems, and networks through Linux namespaces and cgroups. Containers start in milliseconds, consume minimal resources, and package only the application and its user-space dependencies.

### Secrets vs. Environment Variables
* **Environment Variables (`.env`)** are convenient for non-sensitive configuration (domain names, database names, user logins), but they can be exposed through `docker inspect`, process listings (`/proc`), or child processes.
* **Docker Secrets (`/run/secrets/`)** mount confidential values (database passwords, WordPress admin/user passwords) as temporary in-memory files (`tmpfs`) readable only by authorized containers, preventing credentials from leaking into image layers, `docker inspect` outputs, or Git history.

### Docker Network vs. Host Network
* **Docker Bridge Network (`inception_network`)** creates an isolated virtual network where containers communicate privately using Docker's embedded DNS (resolving service names such as `mariadb` and `wordpress`), while exposing only port `443` to the host.
* **Host Network (`network_mode: host`)** removes network isolation by binding container ports directly to the host's network interfaces, violating container encapsulation and increasing the attack surface.

### Docker Volumes vs. Bind Mounts
* **Docker Named Volumes (`mariadb_data`, `wordpress_data`)** are managed directly by the Docker engine (`docker volume`), providing structured lifecycle management, portability across containers, and safe concurrent access. In this project, named volumes use `driver_opts` to store persistent data cleanly under `/home/tle-rhun/data/`.
* **Raw Bind Mounts** directly map an arbitrary host path into a container without Docker volume management, making permissions and lifecycle cleanup more tightly coupled to the host filesystem layout.

---

## Instructions

### Prerequisites
* Debian Linux VM (Debian 12/13) or the kernel linux
* **Docker Engine** and **Docker Compose** plugin (`docker compose`)
* **GNU Make** and **OpenSSL**
* Local domain resolution configured in `/etc/hosts`:
  ```bash
  echo "127.0.0.1 tle-rhun.42.fr" | sudo tee -a /etc/hosts
  ```

### Setup & Execution
1. Place the environment file (`srcs/.env`) and secret files (`secrets/*.txt`) in the repository (refer to `DEV_DOC.md` for exact commands).
2. Build and start the infrastructure from the root of the repository:
   ```bash
   make
   ```
3. Manage the stack lifecycle using the `Makefile` rules:
   * `make` / `make up`: Create host data directories, build custom images, and start all containers in detached mode.
   * `make stop`: Stop running containers without removing them.
   * `make start`: Restart stopped containers.
   * `make down`: Stop and remove containers and the bridge network (preserving persistent volumes).
   * `make clean`: Remove containers, networks, and unused images.
   * `make fclean`: Perform a full cleanup, including named volumes and host data in `/home/tle-rhun/data/`.
   * `make re`: Rebuild and restart the entire infrastructure from scratch (`fclean` + `up`).

---

## Resources

### Documentation & References
* [Docker Official Documentation](https://docs.docker.com/) — Reference for Dockerfiles, Compose specifications, networking, and volumes.
* [Docker Intro Presentation (Scribd)](https://www.scribd.com/presentation/709469716/Docker-Intro) — Conceptual overview of containerization and Docker architecture.
* [Docker Commands Guide (Kinsta)](https://kinsta.com/fr/blog/commandes-docker/#10-docker-ps) — Practical reference for inspecting containers, processes, logs, and networks.
* [Docker Course & Cheat Sheets (Cours et Fiches)](https://cours-et-fiches.com/programmation/docker/) — Summary of Docker CLI workflows and image management.
* [Docker & Containerization Tutorial (YouTube)](https://www.youtube.com/watch?v=aN4PCILrbBg) — Video walkthrough on building and orchestrating multi-container stacks.

### AI Usage
AI assistance was used during the finalization of this project for the following tasks:
* **Troubleshooting & Verification**: Diagnosing PID 1 signal handling (`SIGTERM` vs. `SIGKILL` inside Linux PID namespaces), verifying container restart policies (`restart: always`), and debugging `wp-cli` installation paths.
