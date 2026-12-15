---
layout: page
title: Download
permalink: /download.html
---

Trellis is an enterprise-ready Linked Data server that makes it possible to build and publish linked data applications on the Web.
Installing Trellis is simple and straight-forward. The latest version is 0.20.0, released on December 14, 2026.

  * [Release notes](https://github.com/trellis-ldp/trellis/releases/tag/trellis-0.20.0) and source code for the [current version](https://github.com/trellis-ldp/trellis/releases/latest)
  * Library modules on [Maven Central](https://central.sonatype.com/namespace/org.trellisldp), under the `org.trellisldp` group
  * [API documentation](https://www.trellisldp.org/docs/trellis/current/apidocs/) (JavaDocs)

Building Trellis from source requires Java 21 or later.

---

## Docker containers

Trellis is available as a container from the
[GitHub Container Registry](https://github.com/orgs/trellis-ldp/packages?repo_name=trellis).
The triplestore version can be retrieved with:

    $ docker pull ghcr.io/trellis-ldp/trellis-triplestore:0.20.0

or, for the PostgreSQL database version:

    $ docker pull ghcr.io/trellis-ldp/trellis-database:0.20.0

The database version applies its schema at startup. Point it at a PostgreSQL database with the standard
Quarkus datasource settings:

    $ docker run -p 8080:8080 \
        -e QUARKUS_DATASOURCE_JDBC_URL=jdbc:postgresql://db.example.com:5432/trellis \
        -e QUARKUS_DATASOURCE_USERNAME=trellis \
        -e QUARKUS_DATASOURCE_PASSWORD=... \
        ghcr.io/trellis-ldp/trellis-database:0.20.0

Both containers serve linked data on port 8080. Health checks, metrics and the OpenAPI document are served
on the management port, 9000.

Releases up to 0.19.0 were published as `trellisldp/trellis-triplestore` and `trellisldp/trellis-postgresql`
on [Docker Hub](https://hub.docker.com/u/trellisldp). The 0.20.0 database version is not compatible with
databases created by earlier releases: it needs a fresh database.

Information about configuring a [dockerized Trellis
server](https://github.com/trellis-ldp/trellis/wiki/Dockerized-Trellis) can be found on the project wiki.

---

## Next Steps

For more information about running Trellis, please refer to the [project Wiki](https://github.com/trellis-ldp/trellis/wiki).
