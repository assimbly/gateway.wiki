# MCP (Model Context Protocol)

Assimbly Gateway (6.1+) includes built-in [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) servers so AI agents and MCP clients can inspect, diagnose, validate, and manage live integration Flows and message brokers directly.

The MCP servers run inside the Gateway and share the exact same live Apache Camel and broker runtimes as the web interface and REST API: changes made through the UI or REST API are immediately visible via MCP, and vice versa.

---

## Endpoints and editions

Gateway exposes two isolated MCP servers so agents can connect to integration tools, broker tools, or both:

| Endpoint | Server name | Included in editions | Purpose |
| :--- | :--- | :--- | :--- |
| `/mcp/integration` | `assimbly-integration-mcp` | **Full**, **Integration**, **Headless** | Inspect, validate, test, start, stop, and diagnose Flows and Camel components |
| `/mcp/broker` | `assimbly-broker-mcp` | **Full**, **Broker** | Inspect and manage ActiveMQ / Artemis brokers, queues, topics, and messages |

See [Deployment](https://github.com/assimbly/gateway/wiki/deployment) for an overview of the four Gateway editions.

---

## Enabling MCP

MCP endpoints are **disabled by default** in production and headless deployments so nothing is exposed until you opt in. Under the `dev` profile, both endpoints are enabled by default for local development.

### Using environment variables (Docker / server)

```bash
docker run -p 8080:8088 -p 9001:9001 \
  -v assimbly-data:/data \
  -e ASSIMBLY_MCP_INTEGRATION_ENABLED=true \
  -e ASSIMBLY_MCP_BROKER_ENABLED=true \
  assimbly/gateway-full
```

For safe production monitoring and diagnostics without allowing agents to modify or stop Flows or purge queues, enable **read-only mode**:

```bash
-e ASSIMBLY_MCP_READ_ONLY=true
```

### Using command-line flags (JAR)

```bash
java -jar gateway-6.1.0.jar \
  --assimbly.mcp.integration.enabled=true \
  --assimbly.mcp.broker.enabled=true
```

---

## Configuration reference

### Environment variables

| Variable | Default | Description |
| :--- | :--- | :--- |
| `ASSIMBLY_MCP_INTEGRATION_ENABLED` | `false` (`true` in `dev`) | Enable `/mcp/integration`. |
| `ASSIMBLY_MCP_BROKER_ENABLED` | `false` (`true` in `dev`) | Enable `/mcp/broker`. |
| `ASSIMBLY_MCP_READ_ONLY` | `false` | When `true`, expose only read, browse, diagnostic, and validation tools on both MCP servers. |
| `ASSIMBLY_MCP_INTEGRATION_PROTOCOL` | `streamable` | Transport mode for `/mcp/integration`: `streamable` or `stateless`. |
| `ASSIMBLY_MCP_BROKER_PROTOCOL` | `streamable` | Transport mode for `/mcp/broker`: `streamable` or `stateless`. |

### YAML properties (`application.yml`)

```yaml
assimbly:
  mcp:
    integration:
      enabled: ${ASSIMBLY_MCP_INTEGRATION_ENABLED:false}
      endpoint: /mcp/integration
      protocol: ${ASSIMBLY_MCP_INTEGRATION_PROTOCOL:streamable} # streamable | stateless
      read-only: ${ASSIMBLY_MCP_READ_ONLY:false}
      server-name: assimbly-integration-mcp
      server-version: 6.1.0
      keep-alive-interval: 30s      # Streamable HTTP SSE keep-alive interval
      default-timeout-ms: 3000      # Default Flow start/stop/install timeout
      default-max-entries: 100      # Default error/event log page size
      max-entries-limit: 500        # Hard cap on returned error/event log entries
    broker:
      enabled: ${ASSIMBLY_MCP_BROKER_ENABLED:false}
      endpoint: /mcp/broker
      protocol: ${ASSIMBLY_MCP_BROKER_PROTOCOL:streamable} # streamable | stateless
      read-only: ${ASSIMBLY_MCP_READ_ONLY:false}
      default-type: activemq        # activemq | artemis
      server-name: assimbly-broker-mcp
      server-version: 6.1.0
      keep-alive-interval: 30s
      default-browse-messages: 20   # Default browse_messages page size
      max-browse-messages: 100      # Hard cap to protect agent context windows
```

---

## Security and authentication

Because MCP endpoints can inspect and control live integrations and message brokers, they are locked down outside `dev`:

1. **Administrator JWT required**: outside `dev` (`prod` and `headless`), `/mcp/**` requires a Gateway Bearer JWT (`Authorization: Bearer <token>`) belonging to a user with `ROLE_ADMIN`. Unauthenticated requests receive `401 Unauthorized`; non-admin users (`ROLE_USER`) receive `403 Forbidden`.
2. **Default password check**: an administrator account that still has its initial default password is blocked (`403 password-change-required`) until a new password is set.
3. **DNS rebinding protection (`Origin` validation)**:
   * Non-browser MCP clients that do not send an `Origin` header are allowed.
   * Requests carrying an `Origin` header are rejected with `403 Forbidden` unless the origin is same-origin or explicitly listed in `jhipster.cors.allowed-origins` / `allowed-origin-patterns` (under `dev`, loopback origins such as `http://localhost:*` are also allowed for tools like MCP Inspector).
4. **CORS**: when CORS is configured, Gateway automatically permits the MCP HTTP methods (`POST`, `GET`, `DELETE`, `OPTIONS`) and headers (`Authorization`, `Content-Type`, `Accept`, `Mcp-Session-Id`, `MCP-Protocol-Version`, `Last-Event-ID`) and exposes `Mcp-Session-Id`.
5. **`dev` profile**: under `dev`, `/mcp/**` is open without authentication (matching `/api/**`).

### Obtaining a JWT token

Authenticate an admin user against `/api/authenticate`:

```bash
TOKEN=$(curl -s -X POST http://localhost:8080/api/authenticate \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"<your-admin-password>"}' \
  | jq -r .id_token)
```

---

## Connecting an MCP client

### Agent client configuration

Add one or both endpoints to your MCP client configuration (such as Claude Desktop, Claude Code, Cursor, or another Streamable HTTP MCP client):

```json
{
  "mcpServers": {
    "assimbly-integration": {
      "url": "http://localhost:8080/mcp/integration",
      "headers": {
        "Authorization": "Bearer <GATEWAY_JWT>"
      }
    },
    "assimbly-broker": {
      "url": "http://localhost:8080/mcp/broker",
      "headers": {
        "Authorization": "Bearer <GATEWAY_JWT>"
      }
    }
  }
}
```

> In `dev` mode (default port `8088`), the `headers` block is optional.

### Exploring with MCP Inspector

You can interactively inspect tools, resources, and prompts with the official [MCP Inspector](https://github.com/modelcontextprotocol/inspector):

```bash
npx @modelcontextprotocol/inspector
```

Select **Streamable HTTP**, enter `http://localhost:8080/mcp/integration` (or `http://localhost:8088/mcp/integration` in `dev`), and add the `Authorization: Bearer <GATEWAY_JWT>` header when running outside `dev`.

---

## Transport modes and reverse proxies

### Streamable HTTP (`protocol: streamable`, default)

Uses `POST`, `GET` (optional server-initiated SSE stream), and `DELETE` (session teardown) on `/mcp/integration` and `/mcp/broker`.

If Gateway sits behind Nginx or a Kubernetes Ingress controller, disable response buffering for `/mcp/` so Server-Sent Events (`text/event-stream`) stream without stalling:

```nginx
location /mcp/ {
    proxy_pass http://gateway:8080;
    proxy_http_version 1.1;
    proxy_set_header Connection '';
    proxy_buffering off;
    proxy_cache off;
    chunked_transfer_encoding off;
}
```

### Stateless HTTP (`protocol: stateless`)

When running multiple Gateway replicas behind a load balancer **without** sticky sessions, switch to stateless mode:

```bash
ASSIMBLY_MCP_INTEGRATION_PROTOCOL=stateless
ASSIMBLY_MCP_BROKER_PROTOCOL=stateless
```

---

## Integration MCP reference (`/mcp/integration`)

### Tools

Tools marked **Write** are hidden when `assimbly.mcp.integration.read-only=true` (`ASSIMBLY_MCP_READ_ONLY=true`).

#### Lifecycle

| Tool | Access | Description |
| :--- | :---: | :--- |
| `get_integration_info` | Read | Runtime summary (state, uptime, version, route counts). |
| `is_integration_started` | Read | Check whether the integration runtime is started. |
| `list_flows` | Read | List loaded Flows, optionally filtered by status (`started`, `stopped`, `suspended`). |
| `count_flows` | Read | Count loaded Flows and steps, optionally filtered by status. |
| `get_integration_errors` | Read | Recent errors across all Flows (bounded by `max-entries-limit`). |
| `get_integration_alerts_count` | Read | Today's failure alert counts per Flow. |
| `get_threads` | Read | Inspect active JVM threads, optionally filtered by name or top CPU. |
| `start_integration` | Write | Start the integration runtime container. |
| `stop_integration` | Write | Stop the integration runtime container and all running Flows. |

#### Flows

| Tool | Access | Description |
| :--- | :---: | :--- |
| `get_flow_info` | Read | Summary for a Flow (name, version, environment, status, uptime, last error). |
| `get_flow_status` | Read | Lifecycle status (`started`, `stopped`, `suspended`) of a Flow. |
| `get_flow_uptime` | Read | Human-readable uptime of a running Flow. |
| `has_flow` | Read | Check whether a Flow ID is configured in the runtime. |
| `get_flow_route` | Read | Generated Apache Camel route definition (JSON or XML). |
| `get_flow_errors` | Read | Recent errors and last error for a Flow. |
| `get_step_errors` | Read | Recent errors for a specific Step inside a Flow. |
| `get_flow_alerts` | Read | Failure alerts log and count for a Flow. |
| `get_flow_events` | Read | Recent lifecycle and failure events for a Flow. |
| `install_flow` | Write | Configure and start a Flow from a DIL (JSON or XML) configuration. |
| `uninstall_flow` | Write | Stop and uninstall a running Flow. |
| `test_flow` | Write | Install and test a DIL Flow configuration without permanently deploying it. |
| `set_flow_configuration` | Write | Set or update a Flow's DIL configuration without starting it. |
| `remove_flow` | Write | Remove a Flow definition from the runtime. |
| `start_flow` | Write | Start a configured Flow. |
| `stop_flow` | Write | Stop a running Flow. |
| `restart_flow` | Write | Restart a Flow. |
| `pause_flow` | Write | Pause (suspend) a running Flow without removing it. |
| `resume_flow` | Write | Resume a paused Flow. |

#### Health and statistics

| Tool | Access | Description |
| :--- | :---: | :--- |
| `get_health` | Read | Health check status for all Flows or a comma-separated subset (`route`, `consumer`, `producer`). |
| `get_flow_health` | Read | Detailed health check status for a single Flow. |
| `get_step_health` | Read | Detailed health check status for a specific Step. |
| `get_integration_stats` | Read | Overall statistics for the integration runtime. |
| `get_flows_stats` | Read | Statistics for all Flows or a subset of Flow IDs. |
| `get_flow_stats` | Read | Detailed statistics for a single Flow (with optional per-step breakdown). |
| `get_step_stats` | Read | Statistics for a specific Step inside a Flow. |
| `get_flow_exchanges` | Read | Exchange counts (total, completed, failed, pending) for a Flow. |
| `get_flow_transactions` | Read | Transaction counts (total, completed, failed, pending) for a Flow. |
| `get_metrics` | Read | Current or historical runtime metrics. |
| `reset_stats` | Write | Reset statistics counters across all Flows. |
| `reset_flow_stats` | Write | Reset statistics counters for a single Flow. |

#### Catalog and validation

| Tool | Access | Description |
| :--- | :---: | :--- |
| `get_catalog_summary` | Read | Summary of available Camel components, languages, dataformats, models, and transformers. |
| `list_catalog_items` | Read | List catalog items by type (`components`, `dataformats`, `languages`, `models`, `beans`, `transformers`, `others`). |
| `get_catalog_schema` | Read | JSON schema for a specific Camel catalog item. |
| `list_components` | Read | List available integration components (optionally including custom Assimbly components). |
| `get_component_schema` | Read | Property schema for a Camel/Assimbly component or Kamelet. |
| `get_component_documentation` | Read | Documentation and parameter options for a component. |
| `list_step_templates` | Read | List available Assimbly DIL step templates. |
| `get_step_template` | Read | Definition of a specific Assimbly DIL step template. |
| `validate_uri` | Read | Validate a Camel endpoint URI and its query options. |
| `validate_cron` | Read | Validate a Quartz/Camel cron expression. |
| `validate_expression` | Read | Validate Camel expressions or predicates (`simple`, `xpath`, `jsonpath`, `groovy`). |
| `validate_regex` | Read | Validate a regular expression pattern. |
| `validate_script` | Read | Validate and dry-run a script (for example Groovy) against a sample exchange. |
| `validate_xslt` | Read | Validate an XSLT stylesheet by URL or inline XML. |
| `validate_url` | Read | Validate an HTTP/HTTPS URL. |
| `test_connection` | Read | Test TCP connectivity from the runtime to a host and port. |

#### Messages and cache

| Tool | Access | Description |
| :--- | :---: | :--- |
| `get_installed_flows_cache` | Read | List installed Flows currently tracked in the runtime flow index cache. |
| `send_message` | Write | Send a fire-and-forget message with optional headers to a Camel URI. |
| `send_request` | Write | Send a request-reply message to a Camel URI and return the reply payload. |
| `invalidate_flow_cache` | Write | Evict a specific Flow ID from the installed Flows cache. |
| `invalidate_all_cache` | Write | Clear all entries from the installed Flows cache. |

### Resources

| URI | Description |
| :--- | :--- |
| `integration://info` | Summary of integration runtime state, uptime, and version. |
| `integration://flows` | List of loaded Flows with details. |
| `integration://catalog/summary` | Summary of available Camel catalog components, languages, dataformats, and models. |
| `integration://flows/{flowId}/info` | Detailed runtime information for a specific Flow. |
| `integration://flows/{flowId}/route` | Generated Apache Camel route definition for a specific Flow. |

### Prompts

| Prompt | Arguments | Description |
| :--- | :--- | :--- |
| `diagnose_flow` | `flowId` | Step-by-step workflow for diagnosing an unhealthy, failing, or stalled Flow. |
| `design_and_validate_flow` | `description` | Guided workflow for designing a new DIL Flow using the Camel catalog and validating it before deployment. |

---

## Broker MCP reference (`/mcp/broker`)

All broker tools accept an optional `brokerType` parameter (`activemq` or `artemis`), defaulting to `assimbly.mcp.broker.default-type`. Tools marked **Write** are hidden when `assimbly.mcp.broker.read-only=true` (`ASSIMBLY_MCP_READ_ONLY=true`).

### Tools

#### Lifecycle

| Tool | Access | Description |
| :--- | :---: | :--- |
| `get_broker_status` | Read | Current lifecycle status (`started` or `stopped`) of the broker. |
| `get_broker_info` | Read | Broker runtime info (name, version, uptime, protocol details). |
| `get_broker_stats` | Read | Broker statistics (memory, store, connections, message counts). |
| `get_broker_connections` | Read | List active client connections. |
| `get_broker_consumers` | Read | List active message consumers. |
| `get_broker_configuration` | Read | Read the XML configuration file of the broker. |
| `set_broker_configuration` | Write | Write a new XML configuration file for the broker (restart to apply). |
| `start_broker` | Write | Start the broker (`file` or `embedded` configuration). |
| `stop_broker` | Write | Stop the running broker. |
| `restart_broker` | Write | Restart the running broker. |

#### Queues and topics

| Tool | Access | Description |
| :--- | :---: | :--- |
| `list_queues` | Read | List all queues with message counts, consumers, and enqueue/dequeue stats. |
| `get_queue` | Read | Detailed information for a specific queue. |
| `create_queue` | Write | Create a new queue. |
| `delete_queue` | Write | Permanently delete a queue and its messages. |
| `clear_queue` | Write | Purge all messages from a specific queue. |
| `clear_all_queues` | Write | Purge all messages across every queue on the broker. |
| `list_topics` | Read | List all topics with details. |
| `get_topic` | Read | Detailed information for a specific topic. |
| `create_topic` | Write | Create a new topic. |
| `delete_topic` | Write | Permanently delete a topic. |
| `clear_topic` | Write | Remove all messages from a specific topic. |
| `clear_all_topics` | Write | Remove all messages from every topic on the broker. |

#### Messages

| Tool | Access | Description |
| :--- | :---: | :--- |
| `list_messages` | Read | List messages on a queue or topic, optionally filtered by a JMS selector. |
| `count_messages` | Read | Count messages on a queue or topic. |
| `count_messages_from_list` | Read | Count total messages across a comma-separated list of queues or topics. |
| `get_flow_message_counts` | Read | Message counts grouped per integration Flow across broker queues. |
| `count_delayed_messages` | Read | Count delayed/scheduled messages on a queue or topic. |
| `browse_message` | Read | Inspect a single message by JMS message ID without consuming it. |
| `browse_messages` | Read | Browse messages with pagination without consuming them (bounded by `max-browse-messages`). |
| `send_broker_message` | Write | Send a message with optional JMS headers to a queue or topic. |
| `move_message` | Write | Move a single message by ID from one queue to another. |
| `move_messages` | Write | Move all messages from a source queue to a target queue. |
| `remove_message` | Write | Permanently delete a single message by ID from a queue or topic. |
| `remove_messages` | Write | Permanently delete all messages from a queue or topic. |

### Resources

| URI | Description |
| :--- | :--- |
| `broker://default/status` | Current status of the default configured broker. |
| `broker://default/queues` | List of queues and statistics on the default broker. |
| `broker://default/topics` | List of topics and statistics on the default broker. |
| `broker://{brokerType}/status` | Current lifecycle status for a specific broker type (`activemq` or `artemis`). |
| `broker://{brokerType}/queues` | List of queues for a specific broker type. |
| `broker://{brokerType}/topics` | List of topics for a specific broker type. |

### Prompts

| Prompt | Arguments | Description |
| :--- | :--- | :--- |
| `diagnose_broker_backlog` | `brokerType` (optional) | Step-by-step investigation guide for diagnosing message backlogs, stalled consumers, or dead-letter queues. |

---

## See also

* [User guide](https://github.com/assimbly/gateway/wiki/user-guide)
* [Deployment](https://github.com/assimbly/gateway/wiki/deployment)
* [Docker](https://github.com/assimbly/gateway/wiki/Docker)
* [Broker](https://github.com/assimbly/gateway/wiki/Broker)
