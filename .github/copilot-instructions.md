# Copilot Instructions for MCP Server and Client

## Project Overview
This project implements both an MCP server and a CLI client in TypeScript. The server exposes user management resources and tools, while the client allows interactive access to resources, tools, and prompts. User data is stored in `src/data/users.json`.

## Architecture & Data Flow
- **Server Initialization**: Uses `@modelcontextprotocol/sdk` to create and run an MCP server (`src/server.ts`).
- **Resources**: The `users` resource exposes all user data; the `user-details` resource uses a URI template for per-user profiles.
- **Tools**: The `create-user` tool adds users with validated parameters. Random user generation is also supported.
- **Client CLI**: `src/client.ts` provides an interactive CLI for querying resources, tools, and prompts. It uses OpenAI for text generation and supports dynamic resource/template URIs.
- **Transport**: Communication is via standard IO (`StdioServerTransport`/`StdioClientTransport`).

## Key Files
- `src/server.ts`: MCP server logic, resource/tool registration, entrypoint.
- `src/client.ts`: CLI client for interactive access to server resources/tools.
- `src/data/users.json`: User data storage (read/write).
- `package.json`: Scripts, dependencies, and dev tools.
- `tsconfig.json`: TypeScript configuration.

## Developer Workflows
- **Install**: `npm install`
- **Build Server**: `npm run server:build:`
- **Watch Build**: `npm run server:build:watch:`
- **Run Server**: `npm run server:dev` (uses `tsx` for live reload)
- **Run Client CLI**: `npm run client:dev` (interactive CLI for resources/tools)
- **Inspect Server**: `npm run server:inspect` (uses MCP Inspector, disables auth; ensure script runs server directly, not via npm)

## Conventions & Patterns
- **Data Access**: User data is accessed via dynamic import and `fs/promises`.
- **Validation**: Tool parameters use `zod` schemas for validation.
- **Resource Templates**: Use `ResourceTemplate` for parameterized resource URIs (e.g., `users://{userId}/profile`).
- **Client CLI**: Prompts for tool/resource parameters interactively; supports OpenAI-powered queries.
- **Error Handling**: Tool handlers return error messages in the response content array.
- **Extensibility**: Add resources/tools via `server.resource`/`server.tool` in `src/server.ts`. Add CLI features in `src/client.ts`.
- **No tests or custom build steps**; use provided npm scripts.

## External Dependencies
- `@modelcontextprotocol/sdk`: MCP server/client and transport.
- `zod`: Parameter validation.
- `tsx`: Dev server runner.
- `ai`, `@ai-sdk/openai`: OpenAI integration for CLI queries.
- `@inquirer/prompts`: Interactive CLI prompts.
- MCP Inspector: For debugging and inspecting server state.

## Example: Adding a Tool
```typescript
server.tool(
  "tool-name",
  "Tool description",
  { param1: z.string() },
  { title: "Tool Title" },
  async (params) => { /* handler logic */ }
);
```

## Example: Adding a Resource Template
```typescript
server.resource('user-details', new ResourceTemplate('users://{userId}/profile', { list: undefined }), { /* ... */ }, async (uri, { userId }) => { /* handler logic */ });
```

## Integration Points
- All resource/tool handlers can import and modify files in `src/data/`.
- Client CLI interacts with server via STDIO transport; supports dynamic resource/template URIs and OpenAI queries.
- Inspector integration via `server:inspect` script (ensure direct server execution for valid STDIO).

---
**If any conventions or workflows are unclear, please provide feedback for further clarification or updates.**
