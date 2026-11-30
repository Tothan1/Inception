FROM debian:bookworm

RUN apt update && \
    apt install -y --no-install-recommends mariadb-server && \
    apt clean && rm -rf /var/lib/apt/lists/*

COPY ./tools/mariadb.sh /usr/local/bin/
RUN chmod +x /usr/local/bin/mariadb.sh

EXPOSE 3306

ENTRYPOINT ["/usr/local/bin/mariadb.sh"]

