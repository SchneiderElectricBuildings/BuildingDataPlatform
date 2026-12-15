# Using the Postman Collection

## Goal

Import the EcoStruxure™ Building Data Platform API collection and its two environment files
(Postman Collection Format v2.1) into a REST client, so you can send every request without
writing any code and see the visual tour of your building.

The files are in the [`postman/`](../postman/README.md) folder, the gallery of what the tour
draws is in [Visualizer Gallery](visualizer-gallery.md), and the images and animations are in
[`images/visualizers/`](../images/visualizers/README.md).

## Prerequisites

- A REST client that supports the Postman Collection Format v2.1, for example
  Postman, Insomnia, Bruno, Thunder Client, or Hoppscotch. The visual tour draws in
  Postman, and the requests and their tests run in any of them.
- The three files in the `postman/` folder, being
  `EcoStruxure_Building_Data_Platform_API.postman_collection.json`,
  `Building_Data_Platform_UAT.postman_environment.json` and
  `Building_Data_Platform_PROD.postman_environment.json`.
- Client credentials in your client's vault (see
  [Setup Credentials for API Clients](setup-credentials-api-clients.md)).

## Steps

1. Open your client's import screen.

   The action is usually named **Import**. It is commonly available from a toolbar
   button, the File menu, or a workspace-level "+" menu.

   ![Client import screen](assets/import-collection-open-dialog.png)

2. Select the collection file and the environment files.

   Point the import dialog at the `.postman_collection.json` file and the two
   `.postman_environment.json` files from the `postman/` folder. Most clients detect the
   format automatically, so you do not need to pick a format manually.

3. Confirm the import target.

   Some clients ask which workspace or folder to import into. Choose your personal
   workspace, not a shared one, so you do not share collection variables with
   teammates before you have set your own credentials.

   ![Import confirmation with workspace selector](assets/import-collection-confirm.png)

4. Select an environment and locate its variables.

   Each environment holds the API host of that environment, the ids the requests use,
   and references to four credentials in your client's vault, such as
   `{{vault:BDP_UAT_CLIENT_ID}}`. Switching the environment switches the host and the
   credentials together. Do not edit the committed files to add a credential. Instead,
   follow [Setup Credentials for API Clients](setup-credentials-api-clients.md) to store
   the credentials in your client's vault.

5. Send a request.

   Send `0 Start here / Get access token` first. It stores a token in the selected
   environment, and every request inherits it through the collection's **Bearer Token**
   authorization. Then send `0 Start here / Discover your site`, and any request in
   `1 Tour`, and open the **Visualize** tab of the response pane.

## Expected Outcome

- The collection appears in your client's sidebar with its seven folders.
- Environment variables are visible and editable from the environment settings.
- Sending a request before `Get access token` produces a `401` from the API, since the
  bearer token resolves to an empty value.
- Each request in `1 Tour` draws a page like the ones in the
  [Visualizer Gallery](visualizer-gallery.md).

## Notes

### Running the whole collection

Most clients include a way to run every request in a collection in sequence and see a
pass/fail summary (Postman calls this the **Runner**; other clients have equivalent
features).

### Keeping the file in the repository unchanged

Treat the imported collection as read-only reference material. If you need different
defaults (a different host, extra requests), fork it into your own workspace rather
than editing the checked-in file, so the collection stays a reliable starting point for
the next person.

## What's Next

- [Postman Collection](../postman/README.md)
- [Visualizer Gallery](visualizer-gallery.md)
- [Setup Credentials for API Clients](setup-credentials-api-clients.md)
- [Setup Credentials](setup-credentials.md)
