# User guide

This guide covers **Assimbly Gateway 6.0.0** and follows the order of the current UI sidebar. For a first run, follow the [Quick start](https://github.com/assimbly/gateway/wiki/quick-start), then open **Tutorials** inside the Gateway.

## Getting started

### Installation and sign-in

The standalone Gateway requires **Java 25 or newer**. Download `gateway-[version].jar` from the [releases](https://github.com/assimbly/gateway/releases) and start it from a terminal:

```sh
java -jar gateway-[version].jar
```

Open [http://localhost:8080](http://localhost:8080). If you configure another server port, use that port in the URL. The [Quick start](https://github.com/assimbly/gateway/wiki/quick-start) also explains running with Docker, where the documented container uses port `8088`.

On a new installation, sign in with `admin` / `admin` and choose your own password when prompted. The Gateway requires this password change before you continue. An existing installation uses its configured accounts.

See the [installation instructions for version 6](https://github.com/assimbly/gateway/blob/next/docs/install.md) and [command line parameters](https://github.com/assimbly/gateway/wiki/Command-Line-Parameters) for other startup options.

### Flows, messages and brokers

An integration moves data between systems, such as applications, databases, folders and APIs. A **message** contains a body and headers. A **Flow** receives messages from a **Source**, processes them in **Steps**, and delivers them to a **Sink**. Its **Error handler** handles failures.

For example, an order integration can read orders from a database, place them on a queue, transform them in another Flow, and send them to a supplier's API. The **Broker** provides the queues and topics between those Flows. A Flow can contain one or more underlying Apache Camel routes.

### Finding your way around

After sign-in, use the sidebar on the left. Expand a group to see its pages. On a large screen you can collapse the sidebar to icons; click a group icon to open its menu. On a small screen, open the navigation menu to choose a page.

| Sidebar item | Pages, in menu order | Purpose |
| --- | --- | --- |
| [Flows](#flows) | Manage, Send, Variables | Build and run Flows, send messages, and maintain reusable values. |
| [APIs](#apis) | API list and designer | Design REST APIs and their Handler Flows. |
| [Broker](#broker) | Manage, Send, Endpoints | Run the message broker and work with queues and topics. |
| [API Explorer](#api-explorer) | Flows, Broker, Configuration, Resources, Observability, Management, All endpoints | Inspect and call the Gateway's management REST API. |
| [Administration](#administration) | System: Gateways, Certificates, Users, Configuration, Database. Diagnostics: Health, Metrics, Logs, Log viewer. | Configure the Gateway and diagnose problems. |
| [Tutorials](#tutorials) | Tutorial panel | Follow guided exercises alongside the application. |
| [Upgrade to Fluxygen](#upgrade-to-fluxygen) | Upgrade information | Learn about the managed platform and exporting your Flows. |
| [Account](#account) | Settings, Password, Sign out | Manage your profile and session. |

The available menu depends on the application type and your account. **Flows**, **APIs** and **Tutorials** appear in Integration and Full builds; **Broker** appears in Broker and Full builds. **Administration** requires an administrator account. **API Explorer** also requires an administrator account and enabled OpenAPI documentation. **Database** appears only outside production mode. Individual actions can have additional permission requirements.

On list pages, use the filter to find an item and **Refresh** to reload the list. Open an item's name or **Edit** to configure it. Additional row actions are in the overflow menu.

## Flows

### Manage

Open **Flows → Manage** to see your Flows, their runtime status, completed and failed message counts, alerts, and statistics.

#### Add a Flow

Click **Add** and choose how to build it:

| Choice | Use it for |
| --- | --- |
| **Visual** | Connect Steps on a canvas without writing code. This is the recommended starting point. |
| **Camel route** | Write an Apache Camel route directly. |
| **Script** | Combine a Source, scripts and an Error handler. |
| **API** | Open the REST API designer to create a contract and its Handler Flows. |

You can also start a Visual Flow from one of the examples shown in the dialog.

For a Visual Flow:

1. Give the Flow a name.
2. Select the Source and configure its component, Path, connection and Options as needed.
3. Add and connect processing Steps and a Sink. Select a Step on the canvas to edit it.
4. Check the **Error handler** and **Flow settings**. Flow settings include **Auto start**, which controls starting the Flow when the Gateway starts.
5. Click **Save**, or use **Save & start** from the save menu when the Flow is complete. **Save & manage** returns to the list after saving.

An unfinished Flow can be saved as a **Draft**. Complete the missing configuration before starting it; Drafts are saved with auto start off. Component-specific fields and Options depend on the selected component. Use the component documentation button in the editor for its Apache Camel documentation.

A Camel route Flow provides an editor for the route definition. A Script Flow provides **Script** and **Flow** views so you can work on the scripts or inspect all its Steps.

#### Run and inspect a Flow

Use the status controls in the Flows list to **Start**, **Pause**, **Resume**, **Stop** or **Restart** a Flow, depending on its current state. The editor also provides Start and Stop controls. The available controls reflect whether the Flow is complete and running.

Open alerts to investigate a failure. Use **View log** from the row menu, or **Log** in the editor, to see what the Flow logged. Statistics provide more detail about message processing for a running Flow.

The row menu also includes **Send test message**, **Clone**, **Export** and **Delete**. Sending a test message is available when the Flow's Source supports it. Some actions are disabled when the Flow's state or API ownership prevents them; check the explanation shown by the UI.

#### Import and export

Use **Import** on **Flows → Manage** to import a Flow, Camel XML, a script or an OpenAPI document. Choose the matching import option and follow its form. OpenAPI import creates an API and its Handler Flows.

Use **Export** in a Flow's row menu to export that Flow. **Export for Fluxygen** creates an archive for import into Fluxygen; it is a separate action from a single-Flow export. Gateway backup import is under **Administration → Gateways**.

### Send

Open **Flows → Send** to send a message to a Camel endpoint. You can also open it from a Flow's **Send test message** action, which fills in the destination where supported.

1. Select the **Component** and select or type its **Path**.
2. Choose a **Connection** if the component requires one, and add any endpoint **Options**.
3. Choose the **Exchange pattern**: request and reply waits for a response; fire and forget sends without waiting.
4. Enter the message body and headers, or load a message from a file.
5. Click **Send** and inspect the result. For request and reply, the page displays the response.

Sending calls the configured endpoint, so it can deliver messages to the connected system.

### Variables

Open **Flows → Variables** to maintain values that differ between environments, such as host names and folders. Administrators can add, edit, clone and delete Variables.

Reference a Variable in a Flow's Path or Option as `@{key}`. For example, a Variable named `inbox` can be referenced as `@{inbox}`. Use the copy-reference action on the Variables page or the `@{}` button beside supported editor fields to insert a reference.

These are Gateway configuration values; the page is not an editor for the operating system's environment variables.

## APIs

Open **APIs** to design the REST APIs your integrations expose. An API groups Operations, such as `GET /customers/{id}`, under a base path. Each Operation has its own **Handler Flow**.

### Create an API

1. Click **Add**.
2. Enter a **Name** and **Base path**, for example `/customers`. The base path starts with `/` and contains no parameters.
3. Optionally add a **Version** label and description, then click **Create API**. The version label does not change the URL.
4. Click **New Operation** and define its HTTP method, path, parameters, request and declared responses.
5. Click **Add Operation**, then open its **Handler Flow** to implement the processing.

A newly added Operation starts with a Handler Flow containing **Operation → Response**, returning status `200` and keeping the body. Build on that Flow and configure the Response to produce the required result. The Operation's path is appended to the API's base path.

Start the Handler Flow before calling its Operation. Select the Operation and use **Try it** to send a request to its actual runtime URL and inspect the response. This executes the Handler Flow. Handler Flows also appear in **Flows → Manage**, with a link back to their API.

### Import and export OpenAPI

Use **Import** to upload or paste an **OpenAPI 3.0 or 3.1** document in JSON or YAML. Convert Swagger 2.0 documents to OpenAPI 3 first.

The import creates an API and a Draft Handler Flow for each Operation. Complete each Handler Flow with a Response before starting it. Review the import result: it lists anything from the document that was not brought across.

Use **Export OpenAPI** on the API detail page, or the export actions in its list row, to download the contract as YAML or JSON. A contract export describes the API; use Flow export or a Gateway configuration backup when you also need the implementation.

## Broker

The Broker is the message server behind your queues and topics. Assimbly supports **ActiveMQ Artemis** and **ActiveMQ Classic**.

### Manage

Open **Broker → Manage** to configure the broker and inspect its status, consumer count, message count and statistics. Click the broker name or **Edit** to change its configuration.

When no broker is configured, use **Add**. The configuration form includes the broker type and **Embedded** or **File** configuration. File configuration lets you edit the broker's XML configuration. Use the status controls to start, stop or restart the broker.

Stopping or restarting the broker affects Flows and applications that exchange messages through it.

### Send

Open **Broker → Send** to send a message to a queue or topic:

1. Choose **Queue** or **Topic**.
2. Select an existing endpoint or type its name.
3. Enter a body and any headers, or load a message from a file.
4. Click **Send** and inspect the result.

The broker must be running. You can also open the sender from an endpoint's row action.

### Endpoints

Open **Broker → Endpoints** to inspect queues and topics. The page opens on queues; use the type switch to show topics.

Use **Add** to create an endpoint while the broker is running. Each row shows its runtime information and available actions. **Browse** opens the message browser, where you can select a message to inspect its body and headers. **Send** opens the broker message sender for that endpoint.

Clearing a queue removes its messages. For ActiveMQ Classic topics, the **Reset** action resets statistics rather than deleting queued messages. Topic actions depend on the broker type. Deleting an endpoint removes the endpoint itself. Review the confirmation before clearing, resetting or deleting.

## API Explorer

**API Explorer** documents the Gateway's management REST API. **APIs**, earlier in the sidebar, is where you design the REST APIs exposed by your integrations.

The Explorer is available to administrators when OpenAPI documentation is enabled. Its menu groups are:

1. **Flows**
2. **Broker**
3. **Configuration**
4. **Resources**
5. **Observability**
6. **Management**
7. **All endpoints**

Choose a group, expand an operation, inspect its parameters and response schema, then use Swagger UI's **Try it out** to call it. Calls from the embedded Explorer use your current Gateway sign-in. Operations that start, stop, update or delete resources affect the running Gateway.

External REST clients can call the same management API with the appropriate authentication. Use the Explorer for the current paths, request formats and responses; older examples in the [REST client reference](https://github.com/assimbly/gateway/wiki/REST-Clients) may use earlier API versions or menu names.

## Administration

Administration is available to administrators. The sidebar divides its pages into **System** and **Diagnostics**.

### System

#### Gateways

Open **Administration → Gateways** to manage the Gateway configuration. A Gateway holds and runs your Flows. Open its name or **Edit** to configure its name, type, environment, stage and default components. **Info** shows a summary.

Use **Import** to load a Gateway configuration backup in DIL XML format. It is merged into the selected Gateway; Flows with matching names are replaced. Use **Flows → Manage → Import** for a single Flow instead.

**Restart Gateway** restarts the application and stops its Flows while it restarts. Export operations for Gateway configuration are available through the management API; inspect **API Explorer → Configuration** for the current operations.

#### Certificates

Open **Administration → Certificates** to manage certificates used for trust and identity in TLS connections.

* **Add → Download certificate** retrieves a certificate from a server.
* **Add → Self-signed identity** creates an identity.
* **Import → Trusted certificate** accepts `.pem`, `.crt` and `.cer` files.
* **Import → Server identity** accepts `.p12` and `.pfx` files.

The list shows certificate names, URLs and expiry dates. Row actions include Edit, View, Export and Delete. Configure the Flow's component and connection to use the required TLS settings; the details depend on the protocol and component.

#### Users

Open **Administration → Users** to create, edit, activate or deactivate, and delete user accounts, and assign their authorities. Menu visibility and permitted operations depend on those authorities. Use **Account** for your own profile and password.

#### Configuration

Open **Administration → Configuration** to inspect the application's effective configuration properties. This page helps explain how the instance is configured; it is not an editor for `application.yml`. Change startup configuration through the application's supported configuration files or command line parameters.

#### Database

**Administration → Database** opens the database console in a separate tab. This menu item is available only outside production mode.

### Diagnostics

#### Health

Open **Administration → Health** to see health checks and inspect their details, such as disk space and database availability.

#### Metrics

Open **Administration → Metrics** to inspect application and JVM metrics, including memory, CPU, threads and request statistics.

#### Logs

Open **Administration → Logs** to inspect loggers and change their runtime log levels. This controls how much detail is logged; it does not display the log file.

#### Log viewer

Open **Administration → Log viewer** to read recent application log output. For a particular Flow, use its own **Log** or **View log** action under **Flows → Manage**.

When started from a terminal, the Gateway also writes log output there. With the default logging configuration, daily log files are stored at:

```text
${application.gateway.base-directory}/.assimbly/logs/yyyy-MM-dd.assimbly.log
```

The base directory defaults to the current user's home directory. Startup settings or a custom logging configuration can change this location.

## Tutorials

Click **Tutorials** near the bottom of the sidebar to open guided exercises alongside the application. Choose a tutorial and follow its steps while working on the page.

**Show me** points to the relevant control. Supported checks mark steps complete when the Gateway detects the result. If an exercise needs an example Flow that is missing, the panel offers to add it. Start with the Quick start, then continue with the exercises listed in the panel.

You can also read tutorials in the [wiki](https://github.com/assimbly/gateway/wiki/tutorials).

## Upgrade to Fluxygen

**Upgrade to Fluxygen** explains the managed platform and the migration process. Use **Flows → Manage → Export for Fluxygen** to create an archive for import there. Follow the upgrade page's instructions for the export passphrase and for setting up brokers, certificates and users in the target platform.

## Account

### Settings

Open **Account → Settings** to update your name, email address, language and theme.

### Password

Open **Account → Password** to change your password. Enter the current password and the new password twice, then save.

### Sign out

Choose **Account → Sign out** to end your session.

## Further reference

For event collection and storage, see [Data offloading](https://github.com/assimbly/gateway/wiki/Offloading). It is an advanced runtime feature rather than a separate sidebar page.

Some older wiki reference pages still describe earlier releases. For Gateway 6 navigation, use the menu paths in this guide; for management API details, use the running Gateway's **API Explorer**.
