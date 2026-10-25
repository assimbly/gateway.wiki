# Deployment

Choose how to set up **Assimbly Gateway 6**, from one laptop to separate broker and integration servers. Back to the [user guide](https://github.com/assimbly/gateway/wiki/user-guide#3-install-and-run).

## Editions

The Gateway comes in four editions. They share the same code; each one leaves out what it doesn't need.

| Edition | Web interface | Flows and APIs | Broker | Database | Get it |
|---------|:---:|:---:|:---:|:---:|--------|
| **Full** | ✓ | ✓ | ✓ | ✓ | [Releases](https://github.com/assimbly/gateway/releases) (jar), `assimbly/gateway-full` |
| **Integration** | ✓ | ✓ | | ✓ | `assimbly/gateway-integration` |
| **Broker** | ✓ | | ✓ | ✓ | `assimbly/gateway-broker` |
| **Headless** | | ✓ | | | `assimbly/gateway-headless` |

Releases has the Full jar; all four are [Docker images](https://github.com/assimbly/gateway/wiki/Docker#images).

## Setups

| Setup | Use it for | Editions |
|-------|-----------|----------|
| [One Gateway on your computer](#one-gateway-on-your-computer) | Learning, building and testing Flows | Full |
| [One Gateway on a server](#one-gateway-on-a-server) | A team, a test environment, small production | Full |
| [Separate broker and integration](#separate-broker-and-integration) | Production with more load, or a broker that other systems share | Broker + one or more Integration |
| [Headless runtimes](#headless-runtimes) | Containers whose Flows come from a pipeline | Headless |

### One Gateway on your computer

Start the jar: see [Installation](https://github.com/assimbly/gateway/wiki/Installation). Everything is in one folder, `.assimbly`, with an embedded database. Nothing else to set up.

### One Gateway on a server

The same Gateway, run as a service or a container:

* Run it as a [Linux or Windows service](https://github.com/assimbly/gateway/wiki/Installation#run-as-a-service), or with [Docker](https://github.com/assimbly/gateway/wiki/Docker) and a volume for `/data`.
* Set `-d` to a folder that is backed up, or use MySQL instead of the embedded database (`spring.datasource.*`, see [Command line parameters](https://github.com/assimbly/gateway/wiki/Command-Line-Parameters#database)).
* Set `application.gateway.rest-listener-url` to the server's address, so the APIs you design show their real URL.
* Put a reverse proxy with TLS in front of it when people or systems reach it over a network.

### Separate broker and integration

Run the broker on its own, so it keeps running while you restart or add integration servers:

1. Start one **Broker** edition. Open its port (`61616`) to the integration servers only.
2. Start one or more **Integration** editions. Their Flows reach the broker through a connection to that server, like any external ActiveMQ broker.

Each edition has its own database and its own sign-in.

### Headless runtimes

The **Headless** edition runs Flows without a web interface or database. It has no Flows of its own: whatever deploys it also installs its Flows, through the same REST API the [API Explorer](https://github.com/assimbly/gateway/wiki/user-guide#api-explorer) of a Full Gateway documents. It suits containers that are created and replaced by a pipeline.

## Development, test and production

Use one Gateway per environment, and move Flows between them:

1. Put the values that differ per environment, such as host names and folders, in **Flows → Variables**, and refer to them as `@{name}`.
2. Build and test the Flow on the development Gateway.
3. **Export** it on **Flows → Manage**, and **Import** it on the next Gateway. Exported Flows are files: keep them in Git.

Want this hosted and managed for you? See [Fluxygen](https://github.com/assimbly/gateway/wiki/user-guide#6-fluxygen).
