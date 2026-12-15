# Security: Postman Collection

This scenario ships a Postman Collection Format v2.1 file and two environment files. The
collection requests an access token with the OAuth 2.0 client credentials flow, then sends
REST and GraphQL requests over HTTPS with that token. Only the requests in
`5 Writes (UAT only)` change data, and they are sent only where the environment sets
`writesAllowed` to `true`, which only the UAT environment does.

## Credential Management

- Each environment references its credentials as Postman Vault secrets, for example
  `{{vault:BDP_UAT_CLIENT_SECRET}}`. No committed file contains a credential.
- The token is stored in the selected environment as `accessToken`, typed as a secret, and is
  never shown in the visualizer or written to the console.
- Do not export an environment after sending requests, because it then holds a token. Export
  the files from this folder instead.
- Postman Vault references are resolved by the Postman app only. For a headless run, pass the
  credentials as run-time environment variables and never write them into a file.

## Network Security

The collection connects to `login.microsoftonline.com` and to the API host of the selected
environment, over HTTPS on port 443. Certificate validation should remain enabled.

## Data Handling

The visualizations are drawn in the Postman response pane from the response alone. They load
nothing from the internet, and every text from the API is escaped before it is drawn. The
collection does not write responses to disk.

See [SECURITY.md](../SECURITY.md) at the repository root for vulnerability reporting.
