# Installation

## Requirements

- A supported Home Assistant installation with administrator access.
- One or more configured Home Assistant `climate` entities.
- No external account, API key or cloud service.

## Install with HACS

Until the integration is available in the default catalog, add the repository
as a HACS custom repository:

1. Open **HACS → Integrations**.
2. Open the three-dot menu and choose **Custom repositories**.
3. Add `https://github.com/BenAhrdt/home-assistant-climate-planner`.
4. Select **Integration** as the repository type.
5. Install **Climate Planner** and restart Home Assistant.

After a GitHub release has been published, select the desired release in HACS
when updating. The release archive contains the
`custom_components/climate_planner` integration folder.

## Manual installation

1. Download a release archive from the
   [GitHub Releases page](https://github.com/BenAhrdt/home-assistant-climate-planner/releases),
   or use the repository source.
2. Copy `custom_components/climate_planner` into the `custom_components`
   directory of your Home Assistant configuration.
3. Restart Home Assistant.

The final path must be:

```text
<home-assistant-config>/custom_components/climate_planner/manifest.json
```

Do not copy the repository's development notes or its `tests` directory into
Home Assistant.

## Add the integration

1. Open **Settings → Devices & services**.
2. Choose **Add integration**.
3. Search for **Climate Planner**.
4. Enter a name for the local planner and submit the form.

Climate Planner uses one local Config Entry. The planner name is only the
display title; heating plans, modes and their persistent configuration are
maintained in the Climate Planner panel.

After setup, open **Climate Planner** from the Home Assistant sidebar. If the
panel is not visible, restart Home Assistant once more and check that the
Config Entry is loaded.

## Updating

Install the latest HACS release or replace the integration folder with the
desired release and restart Home Assistant. The planner data is stored by Home
Assistant and is migrated by the integration when the schema changes.

Before an update, keep a normal Home Assistant backup. Do not edit the stored
planner JSON while Home Assistant is running.

## Removing the integration

Remove the Climate Planner Config Entry from **Settings → Devices & services**
and then remove the `custom_components/climate_planner` folder if it was
installed manually. Removing the Config Entry does not silently delete the
stored planner data; handle Home Assistant storage cleanup only as part of an
intentional backup and removal procedure.
