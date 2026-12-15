# Postman Collection

![Postman](https://img.shields.io/badge/Postman-FF6C37?logo=postman&logoColor=white)

> This folder holds one API collection in the Postman Collection Format v2.1, with one
> environment file per environment. The visualizations use the Postman visualizer, so they
> draw in Postman. The requests and their tests also run in other clients and headless.

## Goal

Gives you every call of the EcoStruxure™ Building Data Platform REST and GraphQL APIs in one
collection, without writing code, and shows what the semantic model of a building gives an
application. Each request in the tour finds what it needs by Brick class, never by point or
room name, and draws the answer in the **Visualize** tab of the response pane. The same
collection works on any building that models those classes, and explains what is missing on a
building that does not.

The collection contains seven folders.

- `0 Start here` gets an access token and discovers your site and building.
- `1 Tour` holds the visual requests. Each one reads, with one GraphQL query, only the equipment
  classes its page draws.
- `2 History` picks a meter and a room with GraphQL, then reads a week of their history with
  REST.
- `3 REST reference` holds every REST route a consumer reads, by resource, with a schema test
  and a saved example for each status it answers.
- `4 GraphQL reference` holds starting points for your own GraphQL queries.
- `5 Writes (UAT only)` holds the requests that change data. They are sent only in the UAT
  environment.
- `6 Errors you will meet` provokes each kind of error answer on purpose and explains it, being
  an empty `401`, a problem description with a `traceId`, a bare list of messages, and a GraphQL
  `errors` array, which arrives with HTTP 200 when the request sends `Accept: application/json` and
  with 400 without it.

Everything a tour page shows follows from the values in the answer by a fixed rule, so the same
answer always draws the same page. A result is a reason to look, not a verified fault.

## Prerequisites

- Postman, desktop app or web
- Client credentials for each environment you use (see
  [Retrieve Client Credentials](../docs/retrieve-client-credentials.md))
- A consumer with the Current Value API type enabled, and the Historical API type for `2 History`
- Network, outbound HTTPS (443) to `login.microsoftonline.com` and the API host of each
  environment

## Files

| File | Purpose |
| --- | --- |
| `EcoStruxure_Building_Data_Platform_API.postman_collection.json` | The collection, with its seven folders |
| `Building_Data_Platform_UAT.postman_environment.json` | The environment "Building Data Platform - UAT", with the API host and references to the UAT vault secrets |
| `Building_Data_Platform_PROD.postman_environment.json` | The environment "Building Data Platform - PROD", with the API host and references to the production vault secrets |

## Steps

### 1. Import the Collection and Both Environments

Follow [Using the Postman Collection](../docs/using-the-postman-collection.md) and import the
three files. The environments are separate files, so switching between UAT and production is a
choice in the environment list, and nothing in the collection changes.

### 2. Add Your Credentials to the Vault

Each environment reads four credentials from your Postman Vault. Add the secrets of every
environment you use (see
[Setup Credentials for API Clients](../docs/setup-credentials-api-clients.md)).

| Environment | Vault secrets |
| --- | --- |
| Building Data Platform - UAT | `BDP_UAT_TENANT_ID`, `BDP_UAT_CLIENT_ID`, `BDP_UAT_CLIENT_SECRET`, `BDP_UAT_SCOPE` |
| Building Data Platform - PROD | `BDP_PROD_TENANT_ID`, `BDP_PROD_CLIENT_ID`, `BDP_PROD_CLIENT_SECRET`, `BDP_PROD_SCOPE` |

No file in this folder contains a credential. The token is stored as a secret in the environment and is
never shown in the **Visualize** tab or the console. The raw response body of `Get access token` holds it,
as the answer of any token endpoint does, so do not share that response or a picture of it.

### 3. Start Here

Select an environment, then send the two requests in `0 Start here`.

1. `Get access token` stores the token and its expiry in the selected environment.
2. `Discover your site` lists the sites and buildings your consumer can see, and stores
   `siteId` and `buildingId`. Set `siteName` in the environment to choose a site. The UAT
   environment selects the BDP Demo Site by default.

### 4. Take the Tour

Send any request in `1 Tour` and open the **Visualize** tab. The requests do not depend on
each other.

### 5. Read the History

Send the four requests in `2 History`, in order.

1. `Choose the history points` picks, by fixed rules, the electrical meter with the highest
   active power, a room with a thermal power meter, and the seven days up to the newest
   reading, and stores them in the environment.
2. `Site details` reads the site with REST, stores its time zone so the history pages show
   hours as the building lives them, and shortens the window to the site's retention span.
3. `Energy over time` reads the picked meter's active power.
4. `A room's week` reads the picked room's thermal power, and its test script reads the
   room's occupancy, air temperature and CO2 from the same route.

### 6. Use the References

Send the requests in `3 REST reference` from the top of each resource folder. A list request
stores the id of an item it returned, such as `floorId` or `deviceId`, when the variable is
empty or names an item that is not in the list, so the requests after it have an id. Each
request carries a schema test, and its saved examples show the answer for each status.

`4 GraphQL reference` lists the root queries of the schema, the fields of one type (set
`typeName` in the environment) and a first query over the spatial model.

### 7. Write in UAT Only

The requests in `5 Writes (UAT only)` change data. They are sent only when the selected
environment sets `writesAllowed` to `true`, which the UAT environment does. In the production
environment they are not sent, and their tests are skipped. Replace the placeholder ids in each
body, such as `POINT-GUID`, with ids from your site, and undo what you change.

## Expected Outcome

- Every request's tests pass in the test results panel.
- `Building health` names the three things to look at first, from simple rules on the
  latest values of the fan coil units, air handling units and electrical meters.
- `Fan coil check` places every fan coil unit on its level, colored by the rule it hit.
- `Equipment in 3D` draws an air handling unit, a chiller, an electrical meter and an
  electric vehicle charger with their live values. The air handling unit is a cutaway with its
  air path, and a component the unit does not model is drawn as an empty dashed frame.
- `Meeting room in 3D` draws a template meeting room with each device the room models.
- `Choose the history points` names the meter and the room it picked, and the rule behind each.
- `Energy and metering` shows the largest loads, phase balance, power factor and meters that
  read zero.
- `Building pulse` draws every room on every level as a tile, colored by how far its air
  temperature is from its own setpoint.
- `Energy over time` draws the week as an hour by day heat map, with the energy used, base
  load and peak.
- `A room's week` sets thermal power against occupancy, air temperature and CO2 on one time
  axis.
- Each request in `3 REST reference` passes its schema test on a site that holds the resource.

### What the Pages Look Like

These pages were drawn from recorded answers of a large office building, with every name and id replaced, so
your building draws its own values and names. Every page is in the [Visualizer Gallery](../docs/visualizer-gallery.md).

![The visual tour, page by page](../images/visualizers/visual-tour.gif)

![Equipment in 3D, the air handling unit with its fan turning](../images/visualizers/air-handling-unit.gif)

## Notes

### What Each Visual Needs

Each visual names the Brick classes it reads. When a building does not model them, the visual
says which classes are missing instead of drawing an empty chart.

| Visual | Brick classes |
| --- | --- |
| Building health | Any of `Fan_Coil_Unit`, `Air_Handling_Unit`, `Electrical_Meter`, with `Fault_Status` for the fault rule |
| Fan coil check | `Fan_Coil_Unit` with the point classes each rule names |
| Equipment in 3D | Any of `Air_Handling_Unit`, `Chiller`, `Electrical_Meter`, `Electric_Vehicle_Charging_Station` |
| Meeting room in 3D | A room of class `ConferenceRoom` or `Conference_Room` with any of `Fan_Coil_Unit`, `Air_Temperature_Sensor`, `CO2_Sensor`, `Occupancy_Sensor`, `Lighting_Level_Command` |
| Energy and metering | Any of `Electrical_Meter`, `Thermal_Power_Meter`, `Electric_Vehicle_Charging_Station` with their sensor classes |
| Building pulse | Room classes, `Air_Temperature_Sensor`, `Air_Temperature_Setpoint` on the room or on a `Fan_Coil_Unit` or `Room_Control_Equipment` in it |
| Choose the history points | `Electrical_Meter` with `Active_Power_Sensor`, and `Thermal_Power_Meter` placed in rooms |
| Energy over time | `Electrical_Meter` with `Active_Power_Sensor` |
| A room's week | A room with a `Thermal_Power_Meter`, `Thermal_Power_Sensor`, an occupancy point, `Air_Temperature_Sensor` and `CO2_Sensor` |

### Large Buildings

The time a GraphQL query takes grows with the number of points it returns, and the API stops a
query that runs longer than its execution limit with a GraphQL error. Each request in the tour
therefore asks only for the equipment classes its page draws, and finds that equipment through
its class and its location rather than by walking every room. When a query is stopped, the
Visualize tab says so. Your own queries follow the same rule. Ask for the classes you need, not
for every point of the building.

### Errors Are Explained in Place

When a request fails, the Visualize tab names the cause and the next step, for each of the
error answers the API gives. These include an empty `401`, an empty `403` for an API type that
is not enabled, a `403` page from the gateway, a problem description with its `traceId`, and a
GraphQL `errors` array in a `200`. See [Troubleshooting](../docs/troubleshooting.md).

### Tokens Belong to One Environment

A token issued for UAT is refused in production, and the other way round. After switching the
environment, send `Get access token` again. The collection warns in the console when the token
of the selected environment is missing or has expired.

### Running Headless

The vault references are resolved by the Postman app only. To run the collection with Newman or
the Postman CLI, pass the four credentials as environment variables at run time, for example
with `--env-var`, and never write them into the environment file.

## What's Next

- [Using the Postman Collection](../docs/using-the-postman-collection.md)
- [Visualizer Gallery](../docs/visualizer-gallery.md)
- [GraphQL Quickstart (Python)](../examples/graphql-quickstart-python/README.md)
- [REST Quickstart (Python)](../examples/rest-quickstart-python/README.md)
- [Access Model and Permissions](../docs/access-model-and-permissions.md)
- [Consuming Data](../docs/consuming-data.md)
