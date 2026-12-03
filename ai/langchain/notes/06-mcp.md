# Chapter 6 — Model Context Protocol (MCP)

## What is MCP?

![MCP Architecture](assets/mcp-architecture.png)

MCP is an open standard — **USB-C for AI**. Instead of writing custom integrations for every external service (GitHub, databases, docs systems), services expose their tools through a universal protocol your agent can plug into.

**Without MCP:** different API, auth, and data format per service — custom code every time.
**With MCP:** one standard client, one `.getTools()` call, tools flow into your agent unchanged.

The agent pattern stays identical to Chapter 5 — only the tool *source* changes.

---

## Transport Types

| Transport | How it communicates | Use when |
|---|---|---|
| **Streamable HTTP** | Network (HTTP requests to a URL) | Server is a separate process/service, local or remote |
| **stdio** | Process streams (stdin/stdout) | Server runs as a subprocess of your app |

> In LangChain.js you use `transport: "http"` for Streamable HTTP — the library handles the protocol automatically.

---

## Connecting to an MCP Server

```ts
import { MultiServerMCPClient } from "@langchain/mcp-adapters";
import { createAgent, HumanMessage } from "langchain";

// 1. Connect to MCP server
const mcpClient = new MultiServerMCPClient({
  context7: {
    transport: "http",
    url: "https://mcp.context7.com/mcp",
    // headers: { "Authorization": `Bearer ${process.env.CONTEXT7_API_KEY}` } // optional
  }
});

// 2. Fetch tools from the server
const tools = await mcpClient.getTools();

// 3. Same createAgent() pattern — just different tool source
const agent = createAgent({ model, tools });

const response = await agent.invoke({
  messages: [new HumanMessage("How do I use React useState? Get the latest docs.")]
});
const answer = response.messages[response.messages.length - 1].content;

// 4. Always close the connection
await mcpClient.close();
```

---

## stdio Transport (Local Subprocess)

Run the MCP server as a subprocess — the client spawns and manages its lifecycle.

```ts
const mcpClient = new MultiServerMCPClient({
  localCalc: {
    transport: "stdio",
    command: "npx",
    args: ["tsx", join(__dirname, "servers/stdio-calculator-server.ts")]
  }
});

const tools = await mcpClient.getTools(); // same API
const agent = createAgent({ model, tools });
```

The server communicates through stdin/stdout pipes instead of HTTP. Lifecycle is tied to your process — it starts and stops with your app.

---

## Multiple Servers Simultaneously

Pass multiple servers to one client — tools from all are merged and the agent picks the right one.

```ts
const mcpClient = new MultiServerMCPClient({
  context7: {
    transport: "http",
    url: "https://mcp.context7.com/mcp"      // remote docs server
  },
  calculator: {
    transport: "stdio",
    command: "npx",
    args: ["tsx", "servers/stdio-calculator-server.ts"] // local math server
  }
});

const tools = await mcpClient.getTools(); // tools from BOTH servers, combined
const agent = createAgent({ model, tools });

// Agent auto-routes:
// "What is 25 * 4?" → calculator tool
// "What is React?"  → context7 docs tool
```

Mix transport types freely. Scale to dozens of servers without changing agent code.

---

## Error Handling & Production Patterns

```ts
// 1. Retries — reuse withRetry() from Ch 2, works the same way
const modelWithRetry = model.withRetry({ stopAfterAttempt: 3 });
const agent = createAgent({ model: modelWithRetry, tools });

// 2. Timeout — wrap invoke in a race
const response = await Promise.race([
  agent.invoke({ messages: [new HumanMessage(query)] }),
  new Promise((_, reject) =>
    setTimeout(() => reject(new Error("Query timed out")), 30_000)
  )
]);

// 3. Always close in finally
try {
  const tools = await mcpClient.getTools();
  // ... use agent
} finally {
  await mcpClient.close(); // prevent hanging processes
}
```

**Production checklist:**
- `withRetry()` on the model
- Timeout on `agent.invoke()`
- `mcpClient.close()` in `finally`
- Fallback server or cached data if primary is down
- Log errors with context (which server, which tool)

---

## Building a Custom MCP Server

Expose your own tools through MCP so any agent can consume them.

```ts
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StreamableHTTPServerTransport } from "@modelcontextprotocol/sdk/server/streamableHttp.js";
import { ListToolsRequestSchema, CallToolRequestSchema } from "@modelcontextprotocol/sdk/types.js";

// 1. Create server
const mcpServer = new Server(
  { name: "my-calculator", version: "1.0.0" },
  { capabilities: { tools: {} } }
);

// 2. Declare tools
mcpServer.setRequestHandler(ListToolsRequestSchema, async () => ({
  tools: [{
    name: "calculate",
    description: "Perform mathematical calculations",
    inputSchema: {
      type: "object",
      properties: {
        expression: { type: "string", description: "Math expression, e.g. '25 * 4'" }
      },
      required: ["expression"]
    }
  }]
}));

// 3. Handle execution
mcpServer.setRequestHandler(CallToolRequestSchema, async (request) => {
  if (request.params.name === "calculate") {
    const result = evaluate(request.params.arguments.expression);
    return { content: [{ type: "text", text: String(result) }] };
  }
  throw new Error(`Unknown tool: ${request.params.name}`);
});

// 4. Serve over HTTP (add Express + StreamableHTTPServerTransport)
// Full sample: 06-mcp/samples/basic-mcp-server.ts
```

Clients connect with:
```ts
const mcpClient = new MultiServerMCPClient({
  myServer: { transport: "http", url: "http://localhost:3000/mcp" }
});
```

---

## Common Issues

| Problem | Likely cause | Fix |
|---|---|---|
| Connection timeout | Server not running / wrong URL | Verify URL, check server logs |
| Zero tools returned | Bad auth or server bug | Add `headers: { Authorization }`, check server logs |
| Agent ignores tools | Vague tool descriptions | Be explicit: "Use the calculate tool to compute 5 * 10" |
| `Module not found` (stdio) | Wrong file path | Use `join(__dirname, "path/to/server.ts")` |
| `Session terminated` | Connection dropped mid-use | Wrap in try/finally, always call `mcpClient.close()` |
| Tool name conflicts | Two servers expose same name | Check `tools.map(t => t.name)`, rely on descriptions for routing |
