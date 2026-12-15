# Setup Credentials for API Clients

## Goal

Store your BDP client credentials in a GUI REST client (Postman, Insomnia, Bruno, or
similar) using its secret/vault storage, so they never land in an exported or committed
collection or environment file.

This page complements [Setup Credentials](setup-credentials.md), which covers
environment variables and `.env` files for scripted examples. Use this page instead
when you are working from an API collection file, see
[Using the Postman Collection](using-the-postman-collection.md).

## Prerequisites

- A REST client with a secret-storage feature. Names differ by tool:
  - Postman: **Vault** (Settings -> Vault), or an environment variable marked secret
  - Insomnia: environment variables marked **Secret**, or a linked private environment
  - Bruno: collection **Secrets**, stored outside the synced `.bru` files
  - Other clients: check for a "secret", "private", or "vault" variable type
- Client credentials for each environment you use, being the tenant id, client id,
  client secret and scope. See [Retrieve Client Credentials](retrieve-client-credentials.md).

## Steps

1. Open your client's secret storage.

   In Postman, open **Settings -> Vault** and enable it if this is the first time you
   are using it. Vault values stay on your machine only; they are never synced to your
   Postman account or included in exports.

2. Create one secret entry per credential and environment.

   The environment files of the [Postman Collection](../postman/README.md)
   read these secrets.

   | Environment | Vault secrets |
   | --- | --- |
   | Building Data Platform - UAT | `BDP_UAT_TENANT_ID`, `BDP_UAT_CLIENT_ID`, `BDP_UAT_CLIENT_SECRET`, `BDP_UAT_SCOPE` |
   | Building Data Platform - PROD | `BDP_PROD_TENANT_ID`, `BDP_PROD_CLIENT_ID`, `BDP_PROD_CLIENT_SECRET`, `BDP_PROD_SCOPE` |

   ![Adding a secret to the vault](assets/vault-add-secret.png)

3. Let the environment reference the secrets, instead of typing the values.

   - Postman Local Vault: the environment files already reference each secret, for
     example `{{vault:BDP_UAT_CLIENT_ID}}`. No separate variable is needed.
   - If your client does not support direct vault references, set each environment
     variable (`tenantId`, `clientId`, `clientSecret`, `scope`) as a secret-typed
     variable with the value from your secret storage.

   ![Variable referencing a secret](assets/vault-reference-variable.png)

4. Verify nothing sensitive is included when you export.

   Export the collection and the environments and open the exported files. Confirm that
   each credential is a vault reference or empty, never the real value, and that
   `accessToken` is empty.

## Expected Outcome

- The credentials are stored in your client's local secret/vault storage, not in a
  collection or environment file.
- Exporting or sharing the collection or the environments does not leak a credential.
- `Get access token` succeeds in each environment, and the requests after it are
  accepted.

## Notes

### Why not just use a normal variable?

A normal collection or environment variable's **initial value** is included when the
file is exported or synced to a team workspace. A token stored that way can leak the
moment the file is shared, even accidentally. Vault/secret storage keeps the value
local to your machine and out of every export.

### Rotating credentials

Tokens are short-lived by design. When requests start failing with `401`, send
`Get access token` again. When you rotate the client secret in the portal, update the
same secret entry, with no change to the collection or the environments.

See [Troubleshooting](troubleshooting.md) if a request fails after setting the token.

## What's Next

- [Using the Postman Collection](using-the-postman-collection.md)
- [Setup Credentials](setup-credentials.md)
- [Access Model and Permissions](access-model-and-permissions.md)
- [Postman Collection](../postman/README.md)
