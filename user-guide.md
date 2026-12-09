# User guide

Everything about **Assimbly Gateway 6**: what it is, how to run it and how to use it. Read it top to bottom, or jump to what you need.

1. [Getting started](#1-getting-started): the fastest ways in
2. [About Assimbly](#2-about-assimbly): what it is and why to use it
3. [Install and run](#3-install-and-run): on your computer, on a server, in Docker
4. [Using the Gateway](#4-using-the-gateway): every page of the sidebar
5. [Developing](#5-developing): open source, build and extend
6. [Fluxygen](#6-fluxygen): Assimbly hosted and supported

## 1. Getting started

| I want to… | Go to |
|------------|-------|
| Run my first Flow in 5 minutes | [Quick start](https://github.com/assimbly/gateway/wiki/quick-start) |
| Learn step by step, inside the Gateway | Click **Tutorials** in the sidebar, or read the [tutorials](https://github.com/assimbly/gateway/wiki/tutorials) |
| Run it in a container | [Docker](https://github.com/assimbly/gateway/wiki/Docker) |
| Look up a page or a setting | [Using the Gateway](#4-using-the-gateway), [Command line parameters](https://github.com/assimbly/gateway/wiki/Command-Line-Parameters) |
| Connect an AI agent (MCP) | [MCP (Model Context Protocol)](https://github.com/assimbly/gateway/wiki/mcp) |

## 2. About Assimbly

Assimbly is open source software to connect applications, databases, files and APIs. It builds on [Apache Camel](https://camel.apache.org/) and [Apache ActiveMQ](https://activemq.apache.org/), and adds a web interface and a REST API on top.

### Between code and no-code

| | Apache Camel | **Assimbly** | No-code platform (iPaaS) |
|---|---|---|---|
| How you build | Write Java or XML | Design in the browser, or write a Camel route or script when you want | Click together in the browser |
| How you run and manage | Build, deploy and monitor it yourself | Start, stop, test and watch it in the same browser | The platform does it |
| What you can see | All of it | All of it: every Flow runs as Camel routes, and exports as readable XML | What the platform shows you |
| Where it runs | Anywhere | Anywhere: your computer, your server, a container | The vendor's cloud |

Assimbly makes Camel easier to design, test and manage, while you keep control and nothing is hidden.

### What's in it

| Module | What it does |
|--------|--------------|
| **Flows** | Move and transform messages: designed visually, written as a Camel route, or built from scripts. |
| **APIs** | Design REST APIs and implement each operation with a Flow. Import and export OpenAPI. |
| **Broker** | Queues and topics between Flows and systems, with Artemis or ActiveMQ. |
| **API Explorer** | Everything you click is also a REST call you can script. |
| **MCP** | Built-in [Model Context Protocol](https://github.com/assimbly/gateway/wiki/mcp) servers so AI agents can inspect, validate and manage Flows and the broker. |

Each Flow can be tested from its editor, and the Gateway shows its status, message counts, alerts and log.

### Words you'll see

| Word | Meaning |
|------|---------|
| **Message** | The data that moves: a body and headers. |
| **Flow** | Gets messages from a **Source**, processes them in **Steps**, and delivers them to a **Sink**. |
| **Error handler** | What a Flow does with a message that fails. |
| **Handler Flow** | The Flow behind one operation of an API. |
| **Broker** | Holds messages on queues and topics, so Flows and systems don't have to wait for each other. |
| **Gateway** | One running Assimbly, with its Flows. |

Example: one Flow reads orders from a database and puts them on a queue; a second Flow transforms them and sends them to a supplier's API.

Why it was made: [Background](https://github.com/assimbly/gateway/wiki/Rationale-&-Advantages). How it is built: [Design](https://github.com/assimbly/gateway/wiki/design).

## 3. Install and run

* **Windows & Mac (no Java needed)**: Download the Windows (`.zip`) or Mac (`.tar.gz`) bundle from [Releases](https://github.com/assimbly/gateway/releases/latest), unpack it, and double-click **`Assimbly`** (`Start Assimbly.bat` on Windows, `Start Assimbly.command` on Mac).
* **Any OS with Java 25**: Download `gateway-[version].jar` from [Releases](https://github.com/assimbly/gateway/releases/latest) and run:

```sh
java -jar gateway-[version].jar
```

Your browser opens [http://localhost:8080](http://localhost:8080) automatically once the Gateway is ready. Sign in with `admin` / `admin` — the Gateway first asks you to choose your own password. Its data goes into `.assimbly` in your home folder.

### On a server

| What | How |
|------|-----|
| Run as a service | [Linux (systemd) or Windows (WinSW)](https://github.com/assimbly/gateway/wiki/Installation#run-as-a-service) |
| Run in a container | [Docker](https://github.com/assimbly/gateway/wiki/Docker) |
| Choose a setup | [Deployment](https://github.com/assimbly/gateway/wiki/deployment): one server, or separate broker and integration servers |
| Back up | `--backup=<folder>`, see [Command line parameters](https://github.com/assimbly/gateway/wiki/Command-Line-Parameters#maintenance) |

### Editions

Run only what you need:

| Edition | Contains | Use it for |
|---------|----------|------------|
| **Full** | Web interface, Flows and APIs, broker | Most setups; start here. |
| **Integration** | Web interface, Flows and APIs | Integration servers that use a broker elsewhere. |
| **Broker** | Web interface, broker | A dedicated message broker. |
| **Headless** | Flow runtime and REST API only | Containers that get their Flows through the API. |

Releases has the Full jar. All four are Docker images: `assimbly/gateway-full`, `-integration`, `-broker` and `-headless`.

### Common settings

| Setting | Example |
|---------|---------|
| Port | `--server.port=8888` |
| Data folder | `-d=/opt/assimbly` |
| Gateway name | `--application.gateway.name=Gateway1` |
| MySQL database | `--spring.datasource.url=jdbc:mysql://dbserver:3306/gateway` |

All settings: [Command line parameters](https://github.com/assimbly/gateway/wiki/Command-Line-Parameters). Step by step: [Installation](https://github.com/assimbly/gateway/wiki/Installation).

## 4. Using the Gateway

This part follows the sidebar of the Gateway, from top to bottom.

### Finding your way around

| Sidebar | Pages | For |
|---------|-------|-----|
| [Flows](#flows) | Manage, Send, Variables | Build and run Flows, send messages, keep values per environment. |
| [APIs](#apis) | API list and designer | Design REST APIs and their Handler Flows. |
| [Broker](#broker) | Manage, Send, Endpoints | Run the broker and work with queues and topics. |
| [API Explorer](#api-explorer) | Flows, Broker, Configuration, Resources, Observability, Management, All endpoints | Read and call the Gateway's own REST API. |
| [Administration](#administration) | Gateways, Certificates, Users, Configuration, Database; Health, Metrics, Logs, Log viewer | Configure the Gateway and find problems. |
| [Tutorials](#tutorials) | Tutorial panel | Guided exercises next to the screen. |
| [Upgrade to Fluxygen](#6-fluxygen) | Upgrade information | The hosted platform, and moving your Flows there. |
| [Account](#account) | Settings, Password, Sign out | Your own profile. |

What you see depends on the [edition](#editions) and your account. **Flows**, **APIs** and **Tutorials** are in Integration and Full; **Broker** in Broker and Full. **Administration** and **API Explorer** need an administrator. **Database** only appears outside production mode.

On every list: filter to find an item, **Refresh** to reload, click a name or **Edit** to change it. More actions are in the row's ⋮ menu.

### Flows

#### Manage

**Flows → Manage** lists your Flows with their status, completed and failed messages, alerts and statistics.

**Add a Flow.** Click **Add** and choose a type, or start from an example:

| Type | Use it for |
|------|------------|
| **Visual** | Connect Steps on a canvas, no code. Start here. |
| **Camel route** | Write an Apache Camel route yourself. |
| **Script** | A Source, scripts and an Error handler. |
| **API** | Opens the API designer: see [APIs](#apis). |

For a Visual Flow:

1. Name it.
2. Choose the Source: component, Path, Connection and Options.
3. Add Steps and a Sink, and connect them. Click a Step to edit it.
4. Check the **Error handler** and **Flow settings**. **Auto start** starts the Flow with the Gateway.
5. **Save**, or **Save & start** from the save menu. **Save & manage** saves and returns to the list.

An unfinished Flow is saved as a **Draft**, with auto start off; finish it before you start it. The component documentation button opens the Apache Camel page of the selected component. A Script Flow has a **Script** and a **Flow** view.

**Run and inspect.** The status controls in the list **Start**, **Pause**, **Resume**, **Stop** or **Restart** a Flow; the editor has the same controls. Open an alert to see why a message failed. **View log** (row menu) or **Log** (editor) shows what the Flow logged.

**Row menu.** **Send test message** (when the Source supports it), **Clone**, **Export** and **Delete**. A disabled action tells you why.

**Import and export.** **Import** takes a Flow, Camel XML, a script or an OpenAPI document; OpenAPI creates an API with its Handler Flows. **Export** in the row menu exports one Flow. **Export for Fluxygen** exports Flows for [Fluxygen](#6-fluxygen). A backup of the whole Gateway is imported under **Administration → Gateways**.

#### Send

**Flows → Send** sends a message to any Camel endpoint. **Send test message** on a Flow opens it with the destination filled in.

1. Choose the **Component** and the **Path**.
2. Choose a **Connection** if the component needs one, and add **Options**.
3. Choose the **Exchange pattern**: *request and reply* waits for an answer and shows it; *fire and forget* doesn't.
4. Type the body and headers, or load a file.
5. Click **Send**.

The message really goes to the connected system.

#### Variables

**Flows → Variables** holds values that differ per environment, such as host names and folders. Use one in a Path or Option as `@{key}`, for example `@{inbox}`. The copy button on this page, or the `@{}` button next to an editor field, inserts the reference. Administrators add, edit, clone and delete Variables.

These are Gateway values, not the environment variables of the operating system.

### APIs

**APIs** is where you design the REST APIs your integrations offer. An API has a base path and Operations, such as `GET /customers/{id}`. Each Operation has its own **Handler Flow**.

**Create an API:**

1. Click **Add**. Enter a **Name** and a **Base path**, for example `/customers`, and optionally a **Version** label (it doesn't change the URL). Click **Create API**.
2. Click **New Operation**: method, path, parameters, request and responses. Click **Add Operation**.
3. Open its **Handler Flow**. It starts as **Operation → Response**, returning `200`; build the processing in between.
4. Start the Handler Flow, select the Operation and click **Try it** to call it for real.

Handler Flows also appear on **Flows → Manage**, with a link back to their API.

**Import and export.** **Import** takes an **OpenAPI 3.0 or 3.1** document, JSON or YAML (convert Swagger 2.0 first). It creates the API and a Draft Handler Flow per Operation, and lists what it couldn't bring across. **Export OpenAPI** downloads the contract as YAML or JSON. The contract doesn't include the Handler Flows: export those as Flows.

### Broker

The broker holds your queues and topics. Assimbly supports **Artemis** and **ActiveMQ**.

| Page | What you do there |
|------|-------------------|
| **Broker → Manage** | **Add** or **Edit** the broker: type, and **Embedded** or **File** configuration (File lets you edit its XML). Start, stop or restart it, and see consumers, messages and statistics. Stopping it affects every Flow and system that uses it. |
| **Broker → Send** | Send a message to a **Queue** or **Topic**: choose or type the name, add a body and headers, click **Send**. The broker must be running. |
| **Broker → Endpoints** | Queues, or topics with the type switch. **Add** creates one. **Browse** shows the messages with their body and headers; **Send** opens the sender. |

Clearing a queue removes its messages; deleting an endpoint removes the endpoint. On ActiveMQ, **Reset** on a topic resets its statistics. Check the confirmation before you click.

### API Explorer

**API Explorer** documents the Gateway's own REST API, grouped as **Flows**, **Broker**, **Configuration**, **Resources**, **Observability**, **Management** and **All endpoints**. (**APIs**, higher in the sidebar, is for the APIs you design.)

Open an endpoint, fill in its parameters and click **Execute**. Calls use your sign-in, and they really change the Gateway: starting, stopping, updating and deleting included. Scripts and other programs call the same API with a token. Tutorial 10 pauses a Flow this way.

The API Explorer needs an administrator, and OpenAPI documentation must be on.

### Administration

For administrators. The sidebar splits it into **System** and **Diagnostics**.

| Page | What you do there |
|------|-------------------|
| **Gateways** | Name, type, environment, stage and default components of the Gateway. **Info** summarizes it. **Import** merges a backup (DIL XML): Flows with the same name are replaced. **Restart Gateway** restarts it, and its Flows. |
| **Certificates** | Certificates for TLS. **Add → Download certificate** gets one from a server; **Add → Self-signed identity** makes one. **Import → Trusted certificate** takes `.pem`, `.crt`, `.cer`; **Import → Server identity** takes `.p12`, `.pfx`. The list shows expiry dates. |
| **Users** | Create, edit, activate, deactivate and delete users, and set their authorities. |
| **Configuration** | The effective configuration, read only. Change it with [command line parameters](https://github.com/assimbly/gateway/wiki/Command-Line-Parameters). |
| **Database** | Opens the database console in a new tab. Only outside production mode. |
| **Health** | Health checks, such as disk space and database. |
| **Metrics** | Application and JVM metrics: memory, CPU, threads, requests. |
| **Logs** | Change log levels while the Gateway runs. |
| **Log viewer** | Recent log output of the Gateway. For one Flow, use its **View log**. |

The Gateway also writes a log file per day, by default to `.assimbly/logs/yyyy-MM-dd.assimbly.log` in your home folder (or in the folder set with `-d`).

### Tutorials

**Tutorials**, near the bottom of the sidebar, opens guided exercises next to the screen. **Show me** points at the control to use, and a step ticks itself off when the Gateway sees it done. If an exercise needs an example Flow you don't have, the panel offers to add it. The same tutorials are in the [wiki](https://github.com/assimbly/gateway/wiki/tutorials).

### Account

| Page | What you do there |
|------|-------------------|
| **Account → Settings** | Your name, email address, language and theme. |
| **Account → Password** | Change your password: the current one, then the new one twice. |
| **Account → Sign out** | End your session. |

### More reference

* [MCP (Model Context Protocol)](https://github.com/assimbly/gateway/wiki/mcp): connect AI agents to live Flows (`/mcp/integration`) and the broker (`/mcp/broker`).
* [Data offloading](https://github.com/assimbly/gateway/wiki/Offloading): collect and store events. An advanced runtime feature, not a page in the sidebar.
* Some older wiki pages still describe earlier versions. For Gateway 6, trust the menu paths in this guide and the **API Explorer** of your own Gateway.

## 5. Developing

Assimbly is open source under the [Apache License 2.0](https://github.com/assimbly/gateway/blob/master/LICENSE). It is built on open source too:

| Part | Built on |
|------|----------|
| Integration | [Apache Camel](https://camel.apache.org/) |
| Broker | [Apache Artemis](https://activemq.apache.org/components/artemis/) and [Apache ActiveMQ](https://activemq.apache.org/) |
| Backend | Spring Boot (Java) |
| Web interface | Angular (TypeScript) |

What that gives you:

* **No lock-in.** Flows run as Camel routes, on open source you can run anywhere.
* **Flows as files.** A Flow exports as readable XML (DIL, the format the Assimbly runtime runs). Keep the files in **Git**, next to your other code.
* **Extend it.** Build the Gateway from source, add Camel components, or change the Gateway itself.

Start here: [Development](https://github.com/assimbly/gateway/wiki/development) (build from source), [Development workflow](https://github.com/assimbly/gateway/wiki/development-workflow), [Design](https://github.com/assimbly/gateway/wiki/design) and [Contributing](https://github.com/assimbly/gateway/blob/master/CONTRIBUTING.md).

## 6. Fluxygen

[Fluxygen](https://fluxygen.com/product/) is an integration platform built on Assimbly: the same engine, hosted and managed for you. Choose it when you want:

* **Hosting**: managed containers, also fully private, with upgrades and long-term support versions.
* **Support** from the people who build Assimbly.
* **Enterprise features**: Flow versioning, separate test and production environments, multi-tenant management, tracing, an Error Registry, multi-factor authentication and mutual TLS.

Move your Flows there: **Flows → Manage → Export for Fluxygen** makes a zip, protected with a passphrase, that Fluxygen imports. **Upgrade to Fluxygen** in the sidebar explains the steps.

Learn more in the [Fluxygen Academy](https://academy.fluxygen.com/).
