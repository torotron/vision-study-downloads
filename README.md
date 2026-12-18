# Vision for the team

[Get Vision for Mac or Windows](https://github.com/joshleong/vision-downloads/releases/latest) · [Download the team farm](https://github.com/torotron/vision-study-downloads/releases/latest/download/Vision-Team-Farm.zip)

**Already using Vision?** Open **Settings → Releases → Check for updates** and choose **Update and restart**. Installed clients check the studio's update service when they open. The farm in this guide needs Vision **0.2.169** or later.

**First install?** On the [latest desktop release](https://github.com/joshleong/vision-downloads/releases/latest), open **Assets**. Choose the file ending in `_universal.dmg` on Mac or `_x64-setup.exe` on Windows. On Mac, drag Vision into Applications. On Windows, run the installer.

## Present the Airform Max CO₂ cycle

[Download the CO₂ CAD presentation](https://github.com/torotron/vision-study-downloads/releases/download/airform-co2-2026-12-18-cad/Vision-CO2.zip). Unzip it and open **Vision-CO2.html** in a current WebGL 2 browser with graphics acceleration. Follow the compressor ramp in **States**, inspect the **Circuit** and **Brazed plates**, then choose **3D cycle** and drag to orbit. Select **Cutaway** to see the scroll compressor. The marker in each control shows the target and the fill follows the simulated response. Choose **← Product** and **Lighting** for the tower finish.

[Download the 37-second video](https://github.com/torotron/vision-study-downloads/releases/download/airform-co2-2026-12-18-cad/Vision-CO2.mp4) for playback without 3D support. This interactive study runs offline. The pressure and phase estimates are illustrative. The download does not install or update Vision.

## Explore the farm

Extract **Vision-Team-Farm.zip**. Open **Vision-Team-Farm.html** in a browser with WebGL 2 and graphics acceleration. It runs offline. Choose **Orchard** to see the trees under the panels, or pick **SolarForm** or **Max** on the timeline to replay an installation. Click a machine name to follow it.

![Team grove 01 in the offline preview with six Max towers, 36 solar trees and the crew timeline](team-grove.webp)

## Compare designs in Vision

1. In **RobotForm → Airform Max → Project**, save any work in progress. Use **Import design** to open `tower-design.json`, enter **Team grove 01** as the revision note and click **Save revision**.
2. In **Model → SolarForm**, use **Import notes** to open `solarform-notes.json`.
3. In **RobotForm → Agrivoltaic farm → Equipment**, select **Team grove 01** for Airform Max and **Cooling grove · Team grove 01** for SolarForm. Match the site settings in **Read me.txt**.

You should have **36 solar trees** and **6 Max towers** with **12 battery, 3 cooling and 3 compute** modules across the field.

To compare a teammate’s alternative, import their Max design and switch between **Current Max draft** and **Team grove 01** in Equipment. Give each variation its own revision name.

## Share your changes privately

- **Airform Max** exports the current design from **Project → Design**.
- **SolarForm** uses **Save revision** then **Export notes**. The export includes your **entire SolarForm revision history**. Review it before sharing.
- Send your teammate the files, revision name, site settings and simulated time of day through your private team channel.

Updating Vision distributes the application. These studies stay local until you share them. The offline HTML opens the original sample in a fresh browser profile and keeps changes in that browser when storage is available. Download a new ZIP for a newer offline edition.

Energy estimates are illustrative. The construction replay is separate from operating totals.
