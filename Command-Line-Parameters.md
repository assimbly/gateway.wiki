# Command line parameters

Change how the Gateway starts without editing its configuration. This page covers **Assimbly Gateway 6**. Back to the [user guide](https://github.com/assimbly/gateway/wiki/user-guide#3-install-and-run).

## How to pass a parameter

Put parameters after the jar:

```sh
java -jar gateway-[version].jar --server.port=8888 --application.gateway.name=Gateway1
```

The Gateway is a Spring Boot application, so the same setting also works as:

| Form | Example |
|------|---------|
| Start argument | `--server.port=8888` |
| Java system property, before `-jar` | `java -Dserver.port=8888 -jar gateway-[version].jar` |
| Environment variable: upper case, `_` for `.` and `-` | `SERVER_PORT=8888` |

With Docker, pass environment variables with `-e`, for example `-e SPRING_DATASOURCE_URL=...`. See [Docker](https://github.com/assimbly/gateway/wiki/Docker).

## Gateway

| Parameter | Default | What it does |
|-----------|---------|--------------|
| `server.port` | `8080` (`8088` in Docker) | Port of the web interface and the management API. |
| `application.gateway.name` | `default` | Name of the Gateway that is created on the first start. |
| `application.gateway.base-directory` (short: `-d=`) | your home folder | Folder that holds `.assimbly`: database, keys, broker data and logs. `default` means your home folder. Also set with the environment variable `APPLICATION_GATEWAY_BASE_DIRECTORY`. |
| `application.gateway.first-start-setup` | `true` | On the first start, add an example Flow and a default Artemis broker that starts with the Gateway. Set to `false` for an empty Gateway. |
| `application.gateway.rest-listener-url` | `https://localhost:9001` | Where the REST APIs you design are served. **Try it** and the OpenAPI export use this address; set it to the server's public address. |
| `application.security.registration` | `false` | Let anyone create an account on the sign-in page. Otherwise an administrator adds users. |
| `application.security.public-prometheus` | `false` | Let Prometheus read `/management/prometheus` without signing in. |
| `logging.level.org.assimbly` | `INFO` | More detail in the log, for example `DEBUG`. |

## Database

By default the Gateway keeps its configuration in an embedded H2 database in `.assimbly/db`. To use MySQL instead (the driver is included):

| Parameter | Example |
|-----------|---------|
| `spring.datasource.url` | `--spring.datasource.url=jdbc:mysql://dbserver:3306/gateway` |
| `spring.datasource.username` | `--spring.datasource.username=gateway` |
| `spring.datasource.password` | `--spring.datasource.password=secret` |

> Prefer an environment variable for the password (`SPRING_DATASOURCE_PASSWORD`): start arguments show up in process lists.

## Maintenance

These parameters do one job and then exit; the Gateway doesn't start. Combine them with `-d=` to work on another base directory.

| Parameter | Short | What it does |
|-----------|-------|--------------|
| `--backup=<folder>` | `-b=<folder>` | Copies `.assimbly` to the folder. Stop the Gateway first. |
| `--restore=<folder>` | `-r=<folder>` | Replaces `.assimbly` with the copy in the folder. |
| `--clean=true` | `-c=true` | Deletes `.assimbly`: all Flows, settings, logs and keys. Make a backup first. |

Example:

```sh
java -jar gateway-[version].jar -d=/opt/assimbly --backup=/backup/assimbly-2026-10-25
```

## More settings

Any Spring Boot property works the same way. The Gateway's own defaults are in [src/main/resources/config](https://github.com/assimbly/gateway/tree/next/src/main/resources/config). See also [Spring Boot externalized configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html).
