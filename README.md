# Cosmosdb Server

<a href="https://github.com/drylikov/Cosmosdb-Server/actions/workflows/ci.yml"><img src="https://github.com/drylikov/Cosmosdb-Server/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a>
<a href="https://learn.microsoft.com/azure/cosmos-db/"><img src="https://img.shields.io/badge/for-Cosmos%20DB-0078D4?logo=microsoftazure&logoColor=white" alt="for Cosmos DB"></a>
<a href="tsconfig.json"><img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript"></a>

A Cosmos DB server implementation for testing your apps locally.

```js
const { default: cosmosServer } = require("@drylikov/cosmosdb-server");
const { CosmosClient } = require("@azure/cosmos");
const https = require("https");

cosmosServer().listen(3000, () => {
  console.log("Cosmos DB server running at https://localhost:3000");

  runClient().catch(console.error);
});

async function runClient() {
  const client = new CosmosClient({
    endpoint: "https://localhost:3000",
    key: "dummy key",
    // disable SSL verification
    // since the server uses self-signed certificate
    agent: new https.Agent({ rejectUnauthorized: false })
  });

  // initialize databases since the server is always empty when it boots
  const { database } = await client.databases.createIfNotExists({ id: "test-db" });
  const { container } = await database.containers.createIfNotExists({ id: "test-container" });

  // use the client
  // ...
}
```

To choose between listening for HTTP and HTTPS, import the right function:

```js
const { createHttpServer, createHttpsServer } = require("@drylikov/cosmosdb-server");
```

To run the server on CLI:

```sh
cosmosdb-server -p 3000
```

Or without SSL:

```sh
cosmosdb-server -p 3000 --no-ssl
```

## Installation

```sh
npm install @drylikov/cosmosdb-server
```

It exposes the `cosmosdb-server` CLI command as well.

## API

### `cosmosServer(opts?: https.ServerOptions): https.Server`

Create a new instance of the Cosmos DB server. You can pass HTTPS server options as the argument.

See [`https.createServer`](https://nodejs.org/api/https.html#https_https_createserver_options_requestlistener) for more information.

## Supported Operations

- Database operations.
- Container operations.
- Item operations.
- User-defined function operations.
- Any SQL queries except the spatial functions `ST_ISVALID` and `ST_ISVALIDDETAILED`. Other spatial functions are supported; however, `ST_DISTANCE` uses centroid distances and results may differ from Cosmos DB values.

It may not support newly added features yet. Please report them via a GitHub issue if you run into any.

## Developing

```sh
yarn build      # Compile TypeScript to lib/
yarn test-code  # Run unit tests with Jest
node lib/cli.js # Run the server from built development code
```

## License

[MIT](./LICENSE) © [Denis Rylikov](https://github.com/drylikov)
