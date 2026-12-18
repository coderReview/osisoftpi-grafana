# Testing with the PI Web API simulator

The unit tests and the Playwright tests in `tests/` run without PI Web API: the provisioned datasource points to
`https://server.name/piwebapi`, so panels show no data. To check that the plugin works end to end (queries, annotations,
variables, query editors, shared dashboards), run Grafana with the plugin next to the
[PI Web API simulator](https://hub.docker.com/r/hshpvms/pi-webapi-simulator), an unofficial PI Web API for development
and testing.

## Start Grafana and the simulator

1. Build the plugin: `npm run build` and `mage -v build:linux`.
2. Start Grafana with the plugin. `GRAFANA_VERSION` selects the Grafana version (also test 11.6, the oldest supported).
   Turn off anonymous access, as CI does: by default anonymous users are Admin, so a private window could call the
   datasource resources and the externally shared dashboard check below would pass even when broken. Sign in with
   `admin` / `admin`.

   ```bash
   ANONYMOUS_AUTH_ENABLED=false GRAFANA_VERSION=13.2.2 docker compose up -d --build
   ```

3. Start the simulator on the network of the compose project (`<folder name>_default`, e.g.
   `osisoftpi-grafana_default`), so that Grafana reaches it as `http://pisim:8080`:

   ```bash
   docker run -d --name pisim --network osisoftpi-grafana_default -p 8080:8080 hshpvms/pi-webapi-simulator:1.5.0
   ```

   When Grafana is recreated (`docker compose down` / `up`), connect the simulator again:
   `docker network connect osisoftpi-grafana_default pisim`.

4. In Grafana, add a datasource of type OSIsoft PI (do not change `provisioning/`, which the e2e tests use):

   | Setting     | Value                          |
   | ----------- | ------------------------------ |
   | URL         | `http://pisim:8080/piwebapi`   |
   | PI Server   | `PISIM` (with "Use PI Points") |
   | AF Server   | `AFSIM`                        |
   | AF Database | `TankControlSim`               |

   "Save & test" must succeed. The simulator's own dashboard and API docs are at `http://localhost:8080/` and
   `http://localhost:8080/docs`.

## Simulator data

- AF elements: `\\AFSIM\TankControlSim\SimPlant\U-100\` `T-101` (tank), `P-101` (pump), `LV-101` (valve), `LIC-101`
  (level controller), `LSHH-101` (interlock). `T-101` has the attributes `Level`, `Volume`, `Pressure`,
  `Inlet Flow`, `Outlet Flow`, …; `P-101` and `LV-101` both have `Flow`.
- PI points on `PISIM`: `T-101.Level`, `T-101.Pressure`, `P-101.Flow`, `P-101.Status` (digital), `LV-101.Position`,
  `LIC-101.PV`, `LIC-101.SP`, … (`curl "localhost:8080/piwebapi/dataservers?name=PISIM"`, then
  `/dataservers/<WebId>/points`).
- Event frames: about 25 in 12 hours, categories `Disturbance`, `Safety` and `Data Quality` (templates
  `Pump Trip`, `Valve Fail-to-Close`, `Interlock Trip`, `Transmitter Failure`, …).
- 12 hours of history at 10 s, with bad data (`PISIM_BAD_DATA=false` turns it off). The history is generated when the
  container starts, with a fixed seed: the values of a past time range stay the same while the container runs.

## What to check

Create a dashboard with one panel per case. Every panel must show data, without panel errors, console errors or
error popups:

| Case                 | Query                                                                                |
| -------------------- | ------------------------------------------------------------------------------------ |
| AF attributes        | `AFSIM\TankControlSim\SimPlant\U-100\T-101`, attributes `Level`, `Volume`            |
| PI points            | Is Pi Point?, `T-101.Level`, `P-101.Flow`                                            |
| Summary              | `T-101.Level`, Average and Maximum, period `10m`                                     |
| Interpolate          | `P-101` `Flow`, period `1m`                                                          |
| Recorded values      | `LV-101.Position`, max 500                                                           |
| Calculation          | `T-101.Level`, expression `'.' * 2`                                                  |
| Last value           | `T-101.Level`, `P-101.Flow`, Use Last Value                                          |
| Digital states       | `P-101.Status`, Digital States (string values: use a table or state timeline panel)  |
| Display name         | `T-101.Level`, regex `T-101` → `Tank`                                                |
| Multi-value variable | element `${elem}`, attribute `Flow`                                                  |
| Variable             | query `elements \\AFSIM\TankControlSim\SimPlant\U-100 nameFilter=*-101`, multi-value |
| Annotations          | event frames of `TankControlSim`, category `Disturbance`                             |

Also check:

- Query editors: the AF path and attribute dropdowns of the AF panel, and the PI point search of the PI point panel.
- Externally shared dashboard: share the dashboard externally and open the link in a private window. No
  "Unauthorized" popup may appear and no request may go to `/api/datasources/uid/<uid>/resources/...`
  (issue GridProtectionAlliance/osisoftpi-grafana#198). Externally shared dashboards do not support template variables
  or annotations: a panel that fails there must fail the same way with the build of `master`.
- Streaming: enable "Enable Streaming Support" in the datasource and "Enable Streaming" in a PI point query with a
  range ending now: new values must arrive without refreshing.

## Comparing two builds

To check a change for regressions, run the same dashboard with the build of `master` and with the build of the
change, against the same simulator container and Grafana version:

1. Build the frontend of `master` in a worktree: `git worktree add ../master origin/master`, `npm ci` (or link
   `node_modules`) and `npm run build` there.
2. Copy its `dist/module.js` over `dist/module.js` of the checkout and restart Grafana
   (`docker restart gridprotectionalliance-osisoftpi-datasource`), then the other way round. A backend change needs
   the binary of each build too (`mage -v build:linux`).
3. Use an absolute past time range (e.g. 3 hours ending 30 minutes ago), so that both builds read the same values.
   Compare the `/api/ds/query` responses of the panels (in the browser's network tab, the query inspector or a
   Playwright script recording them) and the requests to `/api/datasources/uid/<uid>/resources/...`.

A frontend change that only reformats code builds a byte-identical `module.js`: compare the two builds with `cmp`.
