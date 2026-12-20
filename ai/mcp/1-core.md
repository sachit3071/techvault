# MCP Core Learning Notes

## 01. What and Why

### Problem with tools
1. Maintenance problem
2. security fragmentation
3. cost and time wastage


### MCP vs Plain Tool Calling
Plain tool calling works for simple, single-client scenarios. MCP shines when you need the same tools usable by many different AI hosts (Claude Desktop, Cursor, custom agents, etc.).

| Aspect | Plain Tool Calling | MCP |
|---|---|---|
| Tool definition | Client-specific schema/format | Standard JSON Schema + MCP server |
| Discovery | Hardcoded in client | Dynamic via `tools/list` |
| Transport | Usually direct API calls | stdio or Streamable HTTP |
| Lifecycle | Ad-hoc | Standardized JSON-RPC lifecycle |
| Ecosystem | Vendor-locked | Open, interoperable |


---

## 02. Architecture

### MCP Primitives

1. **Host** — The AI application (e.g., Claude Desktop, an IDE agent). Owns the LLM and decides when to call tools.
2. **Client** — The MCP client library inside the host. Manages connections to servers and forwards JSON-RPC messages.
3. **Server** — A lightweight program exposing capabilities (tools, resources, prompts) over a transport.


```
+-----------------------------+
|                             |
|                +----------+ |       +----------+
|                | Client 1 |-+------>| Server 1 |
|                +----------+ |       +----------+
|                             |
|                +----------+ |       +----------+
|     Host       | Client 2 |-+------>| Server 2 |
|                +----------+ |       +----------+
|                             |
|                +----------+ |       +----------+
|                | Client 3 |-+------>| Server 3 |
|                +----------+ |       +----------+
|                             |
+-----------------------------+
```

### MCP consists of two layers:
1. **Data layer**: Defines the JSON-RPC based protocol for client-server communication, including capability and version discovery, and core primitives, such as tools, resources, prompts and notifications.
2. **Transport layer**: Defines the communication mechanisms and channels, including connection establishment, message framing, and authorization.

### Data Layer: JSON-RPC

MCP uses JSON-RPC 2.0 as its message format:

| Request | Success response | Error response | Notification |
|---------|------------------|----------------|--------------|
| ``` { "jsonrpc": "2.0", "id": 1, "method": "tools/list", "params": {...} } ``` | ``` { "jsonrpc": "2.0", "id": 1, "result": {...} } ``` | ``` { "jsonrpc": "2.0", "id": 1, "error": {"code": -32600, "message": "..."} } ``` | no `id`, no response expected (e.g., progress, logging) |

**Error object** — replaces `result` in a response. A response sets either `result` or `error`, never both. `id` is the same as the request `id` (string or number).

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32602,
    "message": "Unknown tool: invalid_tool_name",
    "data": {
      "optional": "server-defined detail"
    }
  }
}
```

| Field | Type | Required | Meaning |
|---|---|---|---|
| `code` | integer | yes | Error type. Must be an integer. |
| `message` | string | yes | Short description, one concise sentence. |
| `data` | any | no | Sender-defined detail (nested error, context). May be omitted. |

**Standard codes:**

| Code | Meaning |
|---|---|
| `-32700` | Parse error — invalid JSON received |
| `-32600` | Invalid Request — not a valid Request object |
| `-32601` | Method not found |
| `-32602` | Invalid params (MCP also uses this for an unknown tool) |
| `-32603` | Internal error |
| `-32000` to `-32099` | Server error — reserved, implementation-defined |

All other codes are application-defined.

The data layer implements a JSON-RPC 2.0 based exchange protocol that defines the message structure and semantics. This layer includes:
1. **Discovery**: supported protocol versions, capabilities, and identity
2. **Server features**: provide tools, resources, and prompts for interaction templates from and to the client
3. **Client features**: elicit input from the user.
4. **Utility features**: Supports additional capabilities like notifications for real-time updates and progress tracking for long-running operations


### Transport layer
- Manages communication channels and authentication between clients and servers. It handles connection establishment, message framing, and secure communication between MCP participants.
- MCP supports two transport mechanisms:
1. **Stdio transport**: Standard input/output streams for direct process communication.
2. **Streamable HTTP transport**: Uses HTTP POST for client-to-server messages with optional Server-Sent Events for streaming capabilities. This transport supports standard HTTP authentication methods including bearer tokens, API keys, and custom headers. MCP recommends using OAuth to obtain authentication tokens.

### Lifecycle

There are only three steps in the lifecycle:

1. **Initialization (Init)** — client and server exchange the protocol version, capabilities, and identity.
2. **Operations** — normal message exchange: requests/responses for the primitives (tools, resources, prompts), plus notifications (progress, logging, etc.).
3. **Shutdown** — graceful close of the connection (e.g. client closes stdio / the HTTP stream, server exits).


##### **Version Negotiation**: client disconnects if the it does not support the server version

#### Initialization — Sequence Diagram

```text
Client (MCP Client)                                        Server (MCP Server)
   |                                                                |
   |  1. initialize  (request, id=1)                                |
   | -------------------------------------------------------------->|
   |                                                                |
   |  2. result  (id=1)                                             |
   |  protocolVersion + capabilities                                |
   | (tools, resources, prompts, logging, completions) + serverInfo |
   |                                                                |
   | <--------------------------------------------------------------|
   |                                                                |
   |  3. notifications/initialized  (notification,                  |
   |     no id, no response expected)                               |
   | -------------------------------------------------------------->|
   |                                                                |
   |  ===== Operations may now begin =====                          |
   |                                                                |
```

#### Initialization — The Three JSON Messages

**1. Client → Server — init request:**
- MCP Protocol Version
- Client capabilities
- Client Implementation info
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-06-18",
    "capabilities": {
      "roots": {
        "listChanged": true
      },
      "sampling": {},
      "elicitation": {}
    },
    "clientInfo": {
      "name": "example-client",
      "version": "1.0.0"
    }
  }
}
```

**2. Server → Client — response with available primitives and the protocol version:**
- MCP Protocol Version
- Server capabilities
- Server Implementation info
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "2025-06-18",
    "capabilities": {
      "tools": {
        "listChanged": true
      },
      "resources": {
        "subscribe": true,
        "listChanged": true
      },
      "prompts": {
        "listChanged": true
      },
      "logging": {},
      "completions": {}
    },
    "serverInfo": {
      "name": "example-server",
      "version": "1.0.0"
    }
  }
}
```

**3. Client → Server — initialized notification (`notifications/initialized`, no `id`, no response expected):**

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/initialized",
  "params": {}
}
```

##### Client capabilities — tell the server what the client supports:
  - `roots` — Server can ask the client for file roots.
  - `listChanged` means the client sends a notice when roots change.
  - `sampling` — Server can ask the client to run an LLM completion. The client keeps control of the model.
  - `elicitation` — Server can ask the user for information through the client (`elicitation/create`). The client keeps control of the interaction, and can accept, decline, or cancel.
  - `experimental` — Client supports non-standard experimental features.

##### Server capabilities — tell the client what the server supports:
  - `tools` — Server gives tools to the model. `listChanged` means the server sends a notice when tools change.
  - `resources` — Server gives resources as context. `subscribe` permits update notices. `listChanged` to send a notice when resources change.
  - `prompts` — Server gives prompt templates. `listChanged` means the server sends a notice when prompts change.
  - `logging` — Server sends log messages to the client.
  - `completions` — Server gives argument autocompletion suggestions (for prompt arguments and resource URIs).
  - `experimental` — Server supports non-standard experimental features.

#### Operations

Operations include requests/responses for the primitives (`tools/call`, `resources/read`, `prompts/get`), notifications (progress, logging, list changes), and server-to-client requests (`sampling/createMessage`, `elicitation/create`).

A tool call has three steps:

1. **Discovery** — client sends `tools/list` and gets each tool's `inputSchema`.
2. **Selection** — the model (via the host/client) picks a tool and fills arguments that match the schema.
3. **Invocation** — client sends `tools/call`, server runs the tool, and returns the result to the model.

**Tool call — Client → Server request (`tools/call`, `id` matches the response below):**

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "get_weather",
    "arguments": {
      "location": "New York"
    }
  }
}
```

- `params.name` — name of the tool to run.
- `params.arguments` — arguments object. It must match the tool's `inputSchema` from `tools/list`.

**Tool call — Server → Client response:**

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "Current weather in New York:\nTemperature: 72°F\nConditions: Partly cloudy"
      }
    ],
    "isError": false
  }
}
```

- Same `id` (`2`) as the request — this pairs request and response.
- `result.content` — the tool output, as a list of content blocks (text, image, audio, resource, etc.). The client hands this back to the model.
- `isError: false` — the tool ran successfully. If the tool itself fails (bad input, downstream API error), the server still returns a `result`, but with `isError: true`.
- A protocol-level failure (unknown tool, invalid arguments, server error) is different: no `result`, but a top-level `error` object instead.

##### Ping

- Optional liveness check.
- Either side sends a `ping` request (no parameters, no data) to verify the peer is still responsive and the connection is alive.

**Request:**

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "ping"
}
```

**Response:**

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {}
}
```

**When used:** periodically, on a long-lived or idle connection(interval configerable). If no response arrives within the timeout, treat it as a connection failure — terminate and optionally reconnect.

##### Timeout and Cancellation

Set a timeout per request. On expiry, stop waiting and send `notifications/cancelled` (notification: no `id`, no response). The receiver stops processing and sends no response. The session stays open.

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/cancelled",
  "params": {
    "requestId": 2,
    "reason": "Request timed out"
  }
}
```

##### Progress

- Optional tracking for long-running operations.
- The requester opts in with a `progressToken` (string or integer, unique across active requests) in the request `params._meta`.
- The receiver may then send `notifications/progress` (no `id`, no response).

**Request — opt in:**

```json
{
  "_meta": {
    "progressToken": "abc123"
  }
}
```

**Notification:**

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/progress",
  "params": {
    "progressToken": "abc123",
    "progress": 50,
    "total": 100,
    "message": "Searched 50 out of 100 files"
  }
}
```

#### Shutdown

There is **no shutdown JSON-RPC message** in MCP. Shutdown is signalled by the transport closing, not by a request/response. Usually the client initiates it.

##### Client-initiated shutdown

- **stdio**: the client closes the server's stdin (input stream to the child process), then waits for the server to exit. If it does not exit in reasonable time, the client sends `SIGTERM`, and then `SIGKILL` if it still does not exit.
- **Streamable HTTP**: the client closes the HTTP connection(s) / stream. The server sees the disconnect and cleans up the session.

The server sends no response — the closed transport is the signal.

##### Server-initiated shutdown(in rare cases)

closing the transport ends the session at once, exit process.

---

## 03. Primitives

MCP servers expose three kinds of primitives:

### Tools

Executable functions the model can call. Defined via `tools/list` and invoked via `tools/call`.

- Input schema: JSON Schema
- Output: structured content (text, images, etc.)
- Example: `get_weather`, `send_email`, `query_database`

### Resources

Data the server can expose to the model as context (read-only, URI-addressed). Defined via `resources/list` and read via `resources/read`.

- URI: `file:///path`, `postgres://table/row`, etc.
- MIME type for content interpretation
- Example: file contents, database records, API responses

### Prompts

Templated interactions the server can suggest to the client. Defined via `prompts/list` and rendered via `prompts/get`.

- Named template with arguments
- Returns messages to inject into the conversation
- Example: `code_review`, `summarize_document`, `sql_query_generator`

---

## 04. Transports

### stdio

The server runs as a local subprocess; client communicates over stdin/stdout using newline-delimited JSON-RPC.

**Pros:** Simple, no network stack, easy local development, implicit process lifecycle.
**Cons:** Server must run on the same machine; harder to scale/remotely deploy.

Best for: local tools, file system access, personal dev environments.

### Streamable HTTP

The server is an HTTP endpoint; JSON-RPC messages are POSTed over HTTP. Supports server-initiated messages via a separate endpoint (streamable).

**Pros:** Remote servers, works over networks/firewalls, easier hosting, language-agnostic (any HTTP server).
**Cons:** More setup (CORS, auth, networking), slightly higher complexity.

Best for: remote MCP servers, team-shared tools, production deployments.

### Choosing

- Local, personal automation → stdio
- Shared/remote services → Streamable HTTP

---