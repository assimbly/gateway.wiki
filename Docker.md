# Docker

Run **Assimbly Gateway 6** in a container. The images are on [Docker Hub](https://hub.docker.com/u/assimbly) and include Java 25 (GraalVM). Back to the [user guide](https://github.com/assimbly/gateway/wiki/user-guide#3-install-and-run).

## Run

```sh
docker run -d --name assimbly -p 8080:8088 -p 9001:9001 -v assimbly-data:/data assimbly/gateway-full
```

Open [http://localhost:8080](http://localhost:8080) and sign in with `admin` / `admin`. The Gateway first asks you to choose your own password.

| Option | Why |
|--------|-----|
| `-p 8080:8088` | The web interface and management API. Inside the container the Gateway listens on `8088`. |
| `-p 9001:9001` | The REST APIs you design under **APIs**. |
| `-v assimbly-data:/data` | Keeps the database, keys, broker messages and logs when the container is replaced. |
| `-p 61616:61616` | Optional: lets other systems use the built-in broker. Only on a network you trust. |
| `-v <folder>:/messages` | Optional: a folder of your computer that Flows can read and write, as `/messages`. |

## Images

Choose the image by the part of Assimbly you need:

| Image | Contains | Use it for |
|-------|----------|------------|
| `assimbly/gateway-full` | Web interface, Flows and APIs, broker | Most setups; start here. |
| `assimbly/gateway-integration` | Web interface, Flows and APIs | Integration servers that use a broker elsewhere. |
| `assimbly/gateway-broker` | Web interface, broker | A dedicated message broker. |
| `assimbly/gateway-headless` | Flow runtime and REST API, no web interface, no database | Containers that get their Flows through the API, for example from a pipeline. Sign in with Basic authentication. |

Run another image the same way: replace `gateway-full` in the command above.

## Settings

Pass [command line parameters](https://github.com/assimbly/gateway/wiki/Command-Line-Parameters) as environment variables:

```sh
docker run -d --name assimbly -p 8080:8088 -v assimbly-data:/data \
  -e APPLICATION_GATEWAY_NAME=Gateway1 \
  -e SPRING_DATASOURCE_URL=jdbc:mysql://dbserver:3306/gateway \
  -e SPRING_DATASOURCE_USERNAME=gateway \
  -e SPRING_DATASOURCE_PASSWORD=secret \
  assimbly/gateway-full
```

Java options, such as memory, go in `JAVA_OPTS`, for example `-e JAVA_OPTS=-Xmx2g`.

## Manage the container

| Task | Command |
|------|---------|
| Follow the log | `docker logs -f assimbly` |
| Open a shell | `docker exec -it assimbly bash` |
| Stop and remove | `docker stop assimbly && docker rm assimbly` (the volume stays) |
| Update | `docker pull assimbly/gateway-full`, then remove the container and run it again with the same volume |

## Build your own image

See [Development](https://github.com/assimbly/gateway/wiki/development) to build the Gateway and its images from source.
