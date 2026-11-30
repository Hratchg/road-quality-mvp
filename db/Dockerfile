FROM postgis/postgis:16-3.4

# postgis/postgis:16-3.4 is Debian 11 (bullseye). apt.postgresql.org no
# longer serves bullseye-pgdg (404); the same signed packages, including
# postgresql-16-pgrouting 3.8.0, live on apt-archive.postgresql.org.
RUN sed -i 's|apt.postgresql.org|apt-archive.postgresql.org|g' /etc/apt/sources.list.d/*.list \
    && apt-get update \
    && apt-get install -y --no-install-recommends postgresql-16-pgrouting \
    && rm -rf /var/lib/apt/lists/*
