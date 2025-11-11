# MCP Server and Client

This project implements a Model Context Protocol (MCP) server and client in TypeScript. It provides user management features and exposes resources and tools via MCP.

## Features
- MCP server with user management
- Data stored in `src/data/users.json`
- Tools for creating and querying users
- Client CLI for interacting with server resources, tools, and prompts

## Getting Started

### Prerequisites
- Node.js >= 18
- npm

### Install dependencies
```sh
npm install
```

### Build and Run Server
```sh
npm run server:build:
npm run server:dev
```

### Run Client
```sh
npm run client:dev
```

### Inspect Server
```sh
npm run server:inspect
```

## Project Structure
- `src/server.ts`: MCP server entry point
- `src/client.ts`: MCP client CLI
- `src/data/users.json`: User data
- `package.json`: Scripts and dependencies
- `tsconfig.json`: TypeScript config

## Contributing
Feel free to open issues or submit pull requests.

## License
MIT
