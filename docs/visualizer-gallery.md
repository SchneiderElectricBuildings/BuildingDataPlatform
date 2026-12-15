# Visualizer Gallery

Every request in the `1 Tour` and `2 History` folders of the
[Postman collection](using-the-postman-collection.md), and each request in `6 Errors you will meet`,
renders its response in the **Visualize** tab. These images show each one, drawn from recorded
answers of a large office building with every name and id replaced, so your building draws its
own values and names. The pages follow the light or dark theme of the operating system, and they
load nothing from the internet. To see every image on one page, open the
[images folder](../images/visualizers/README.md).

## The tour

The tour pages one after another, from building health to a room's week.

![The visual tour, page by page](../images/visualizers/visual-tour.gif)

## Equipment in 3D

*Equipment in 3D* draws an air handling unit, a chiller, an electrical meter and an electric
vehicle charger, each with its live values placed by Brick class. The air handling unit is a
cutaway. Outdoor air enters at the far end and passes the damper, the filter, the coil and the
fan before it leaves through the supply duct. The fan turns and the air moves while the unit
runs, the damper blades follow the damper position, and the coil fills with color as its valve
opens. A component whose classes the unit does not model is drawn as an empty dashed frame.

![Equipment in 3D, the air handling unit with its fan turning](../images/visualizers/air-handling-unit.gif)

## Meeting room in 3D

*Meeting room in 3D* draws a template meeting room with each device the room models, and the air
moving from the fan coil unit while it runs.

![Meeting room in 3D, the air moving from the fan coil unit](../images/visualizers/meeting-room-air.gif)

## Every page

Table – What each request draws

| Request | What it shows |
| --- | --- |
| Building health | [The three things to look at first](../images/visualizers/building-health.png) |
| Fan coil check | [Every fan coil unit on its level, colored by the rule it hit](../images/visualizers/fan-coil-check.png) |
| Equipment in 3D | [An air handling unit, a chiller, an electrical meter and a charger](../images/visualizers/equipment-3d.png) |
| Meeting room in 3D | [Each device placed from its Brick class](../images/visualizers/meeting-room-3d.png) |
| Energy and metering | [Largest loads, phase balance and power factor](../images/visualizers/energy-and-metering.png) |
| Building pulse | [Every room colored by its distance from its setpoint](../images/visualizers/building-pulse.png) |
| Choose the history points | [The meter and the room, and the rule behind each](../images/visualizers/history-points.png) |
| Site details | [The time zone and the retention span](../images/visualizers/site-details.png) |
| Energy over time | [A week as an hour by day heat map](../images/visualizers/energy-over-time.png) |
| A room's week | [Thermal power against occupancy, temperature and CO2](../images/visualizers/a-rooms-week.png) |
| Order by a field that does not exist | [A problem description that names the parameter](../images/visualizers/error-problem-description.png) |
| Ask GraphQL for a field that does not exist | [A GraphQL errors array with HTTP 200](../images/visualizers/error-graphql-errors.png) |

## See also

- [Using the Postman Collection](using-the-postman-collection.md)
- [Postman Collection](../postman/README.md)
- [Troubleshooting](troubleshooting.md)
