# Being a Pilot

Fly for an airline, choose your own routes as a freelance pilot, or practise a specific manoeuvre in the Training Center. Being a Pilot connects to **Microsoft Flight Simulator 2020, Microsoft Flight Simulator 2024 and X-Plane 12** on Windows.

Plan a passenger or cargo flight with SimBrief, respond to unexpected events and review your performance after parking. In airline mode, each flight helps you build a career from Junior First Officer to Captain.

**[Download for Windows](https://github.com/ginoleopoldo/beingapilot-releases/releases/latest)** · [What's new](https://github.com/ginoleopoldo/beingapilot-releases/releases/latest) · [Report a bug](https://github.com/ginoleopoldo/beingapilot-releases/issues/new?template=bug.yml) · [Suggest a feature](https://github.com/ginoleopoldo/beingapilot-releases/issues/new?template=request.yml)

Free for personal use · Windows 10/11 (64-bit) · For flight simulation only

*L’app è disponibile anche in italiano. Puoi inviare segnalazioni e suggerimenti in italiano.*

## Quick start

1. Open the [latest release](https://github.com/ginoleopoldo/beingapilot-releases/releases/latest) and expand **Assets**. Download the file named `BeingAPilot-Setup-x.y.z.exe`, where `x.y.z` is the version number. The source archives do not contain the app.
2. [Install the app](#install) and create your pilot. Choose **Freelance** if you want to pick a route without joining an airline.
3. For a first look without a simulator, open **Briefing → Demo flight**. You can skip the schedule API keys for now.
4. For a live flight, load your aircraft at the departure gate, check **Simulator** for a connection and follow [How a flight works](#how-a-flight-works). For a standalone exercise, open the [Training Center](#training-center).

## Contents

- [What you get](#what-you-get)
- [Requirements](#requirements)
- [Install](#install)
- [First launch](#first-launch)
- [Real schedules: get your free API keys](#real-schedules-get-your-free-api-keys)
- [How a flight works](#how-a-flight-works)
- [Start-up and departure times](#start-up-and-departure-times)
- [Type ratings](#type-ratings)
- [Training Center](#training-center)
- [In-sim panel and widget](#in-sim-panel-and-widget)
- [iPad, tablet or second PC](#ipad-tablet-or-second-pc)
- [Updates](#updates)
- [Your data and backups](#your-data-and-backups)
- [Troubleshooting](#troubleshooting)
- [Bugs and requests](#bugs-and-requests)
- [Privacy](#privacy)
- [License](#license)

## What you get

| Feature | How it works |
|---|---|
| **Two careers** | *Airline pilot*: get hired, fly your airline's routes, pass checks, climb from Junior First Officer to Captain and apply to bigger airlines. *Freelance*: any airport, any real flight, any airline. |
| **Real flights** | Choose passenger or cargo routes. When schedule data includes an aircraft type, the app recommends it. You can still fly another aircraft. |
| **Briefing** | SimBrief flight plan pre-filled in one click and imported automatically. METAR/TAF, NOTAM, gate. |
| **Weather & ATC finder** | Airports ranked by how challenging their weather is right now (wind, gusts, low visibility, storms, snow), with online VATSIM and IVAO controllers. |
| **Training Center** | Practise 36 scenarios independently of your career, including rejected take-offs, single-engine approaches and go-arounds. All 36 are assessed automatically. [See how exercises are assessed](#training-center). |
| **Events** | At most two per flight, each resolved within 30 minutes: cabin, ground ops, cargo, weather, airspace. Your choices are checked in the sim (descend, divert, hold, slow down…). Career events do not trigger aircraft failures. |
| **Start-up times** | Offline, your departure time depends on the aircraft type and on when you are at the gate with the simulator loaded. At 65 A-CDM airports, including Frankfurt, Heathrow and Singapore, you also get a start-up time. [See how it works](#start-up-and-departure-times). |
| **Scoring** | By the rules of the country you're flying over (FAA, Transport Canada, EASA, ICAO): speed limits, stabilised approach, lights, fuel reserve, landing rate, touchdown zone and centreline. |
| **Performance monitor** | What limits your PC in flight (GPU, CPU main thread, VRAM, RAM), FPS, performance by flight phase and targeted advice on which MSFS settings to change, based on your current settings. Read-only: the app never changes your sim settings. |
| **GSX Pro** | Detected automatically. The GSX menu can appear in the app and in the in-sim panel. Optional. |
| **In-sim window** | Toolbar panel in MSFS 2024, FlyWithLua widget in X-Plane 12: both provide access to app actions (events, ATC acknowledge, waits, early slot, end flight, diversion). |
| **Languages** | English, Italiano, Français, Deutsch, Español. |

## Requirements

- Windows 10 or 11, 64-bit.
- One supported simulator: Microsoft Flight Simulator 2020 or 2024 (Microsoft Store or Steam), or X-Plane 12.1.1 or later.
- Internet connection for schedules, weather and SimBrief.
- No extra simulator plugin is needed to fly: MSFS uses SimConnect, and X-Plane uses its built-in Web API and UDP telemetry.
- Optional in-sim window: the toolbar panel in MSFS 2024, or the widget for X-Plane 12 (needs the free FlyWithLua NG+).
- GSX Pro is an optional MSFS integration and is not available in X-Plane.

## Install

1. Download `BeingAPilot-Setup-x.y.z.exe` from the [latest release](https://github.com/ginoleopoldo/beingapilot-releases/releases/latest).
2. Run it. No administrator rights needed; you can choose the folder.
3. If Windows displays a SmartScreen warning, check that you downloaded the installer from the [official releases page](https://github.com/ginoleopoldo/beingapilot-releases/releases). If you are unsure about the file, cancel the installation.
4. Open **Being a Pilot** from the desktop or the Start menu.

The first time, Windows may ask to allow network access. Allow it on *private networks* if you want to use
the app from an iPad or another PC; otherwise you can cancel.

## First launch

1. **Coming from the old version** (`Avvia Being a Pilot.bat`)? The app offers to import your career:
   point it to that folder. Career, backups and recorded flights are copied; the old folder is left untouched.
   You can do it later from **File → Import data from the .bat version**.
2. **MSFS 2024 installed?** The app offers to add its toolbar panel to your Community folder.
3. Create your pilot. Choose **Airline** and pick your first airline, or choose **Freelance**.
4. Start your simulator and load your aircraft at the gate. Check the connection at the top right of the app or open **Simulator** for details.
   In X-Plane, leave **Settings → Network → Disable Incoming Traffic** switched off.

You can explore the briefing with **Demo flight** before connecting your simulator.

## Real schedules: get your free API keys

Being a Pilot shows **real departures and arrivals** using one of two free services. For real schedules you need at least one;
with both, AeroDataBox is used first and OpenSky takes over when the AeroDataBox monthly quota runs out.
Without either, the app shows a plausible network for each airline, clearly marked as *without real schedules*.

| | AeroDataBox | OpenSky Network |
|---|---|---|
| What you get | Today's scheduled flights, aircraft type, gates | Flights that really departed on the same weekday **last week**, shown as today's schedule. No gates |
| Coverage | Worldwide | Best in Europe and North America |
| Cost | Free *Basic* plan with a monthly request quota (paid plans available) | Free account |
| In the app | **Settings → AeroDataBox key (RapidAPI)** | **Settings → OpenSky Network · client_id / client_secret** |

Your keys are stored only on your PC and sent only to that service.

### AeroDataBox (via RapidAPI)

1. Go to **[AeroDataBox on RapidAPI](https://rapidapi.com/aedbx-aedbx/api/aerodatabox)** and **Sign Up** (free; Google or GitHub login works).
2. Open the **Pricing** tab and **Subscribe** to the **Basic** plan (free). Check the monthly quota shown there.
3. Go back to the **Endpoints** tab. In the code panel on the right, copy the value of **`X-RapidAPI-Key`**.
4. In Being a Pilot: **Settings → AeroDataBox key (RapidAPI)**, paste it and press **Save** (the line below shows *AeroDataBox ✓*).
5. Open **Flights & schedules**: real departures appear. Settings also shows how many requests you used this month from this PC.

If the app says *"AeroDataBox key invalid or not subscribed to the API"*, check both the key and your subscription to the API.

### OpenSky Network

1. Create a free account at **[opensky-network.org](https://opensky-network.org)** (*Sign up*, top right) and confirm your e-mail.
2. Log in and open your **[Account page](https://opensky-network.org/my-opensky/account)**.
3. In the **API client** section, create a new client. You get a **`client_id`** and a **`client_secret`**
   (you can also download them as `credentials.json`). Keep the secret private.
4. In Being a Pilot: **Settings → OpenSky Network · client_id** and **client_secret**, paste both,
   press **Save**, then **Test OpenSky**: you should see *"OpenSky credentials valid"*.

Since March 2026 OpenSky only accepts these API client credentials: your website username and password won't work here.
Use is subject to [OpenSky's terms of use](https://opensky-network.org/about/terms-of-use).

### SimBrief (recommended)

With your **SimBrief Pilot ID**, route, flight level, weights, passengers, cargo and fuel are imported automatically.
Find it on **[simbrief.com](https://www.simbrief.com)** → *Account Settings* → **Pilot ID** (a number),
then paste it in **Settings → SimBrief Pilot ID (or username)** and press **Save**.

### Other settings

Units (kg/lb, fuel in kg/lb/litres, hPa/inHg), event probability and language are also in **Settings**.

## How a flight works

1. **Flights & schedules**: pick a real departure from your airport.
2. **Briefing**: *Generate plan with SimBrief* opens SimBrief pre-filled. Press *Generate Flight* there: the app imports the OFP by itself.
3. **Start flight**: with the aircraft parked at the departure airport the flight starts by itself at the gate
   (boarding, with GSX if you use it). Stands without pushback are fine: just taxi out forward.
4. **In flight**: an event may come up. Choose what to do; if it needs an action, the app checks it in the sim.
5. **At the gate**: parking brake set **and** all engines off, and the flight is scored.

Hours, reputation and checks move you up the ranks and open applications to larger airlines.

## Start-up and departure times

When you fly offline, the app works out your departure time from the aircraft type and from when you are at the gate with the simulator loaded and the engines off. It does not use the SimBrief departure time.

- **At 65 A-CDM airports** (Frankfurt, Heathrow, Paris, Istanbul, Singapore, Hong Kong, Sydney, Toronto, Doha, Delhi and others), you say when you will be ready (**TOBT**). The airport assigns your start-up time (**TSAT**), and you request start-up within ±5 minutes of it (±2 in Doha and Abu Dhabi).
- **At other airports**, request start-up when you are ready.

When you fly online on VATSIM or IVAO, follow the controllers instead.

## Type ratings

You earn a type rating by completing **five consecutive clean flights on the same aircraft type**. The app checks items such as take-off configuration, approach stability and touchdown quality. You can fly other types while working towards a rating. Each type has its own progress.

While you are under supervision on a type, flights on it neither increase nor decrease your reputation. When you import an older profile, the app can credit an existing type with at least 15 logged hours during the one-time migration. New pilots follow the five-flight rule.

## Training Center

The app includes **36 simulator exercises**, all assessed automatically. Training sessions leave your career, logbook, reputation and flight statistics unchanged. They have no real-world qualification or certification value.

1. Choose a scenario and read the briefing. It explains the objective, starting conditions and what to prepare in your simulator.
2. For each take-off roll from a standing start, **enter and confirm V1 manually**. The app never suggests a value, imports it from SimBrief or reuses a previous entry.
3. Select **Arm exercise** to start recording telemetry. For ground starts, the exercise begins when the app detects the take-off roll. If the scenario calls for a failure, **trigger it yourself** in the simulator or aircraft add-on at the point described in the briefing.
4. Some warnings are not reported by every simulator or aircraft, such as windshear or a TCAS RA in MSFS. Mark them with one tap when they occur.
5. Review the debrief. The criteria are shown before you start, and each one is explained in the result.

| Result | Meaning |
|---|---|
| **PASS** / **FAIL** | The exercise was assessed against its criteria, with a reason. |
| **TO REVIEW** | Your aircraft does not report a value needed for the assessment. |
| **INVALID** | The exercise could not be assessed, for example because its starting conditions were not met. |

You can arm a prepared exercise in the app, in the browser or tablet widget, or in the X-Plane FlyWithLua widget. The MSFS toolbar panel does not include training controls.

## In-sim panel and widget

- **In MSFS 2024**: open *Being a Pilot* from the toolbar. Flight status, events with their choices,
  countdown, load, fuel, METAR/TAF. Install or update it any time from **Simulator → Install or update the MSFS 2024 panel**,
  or check and reinstall it from **Settings → MSFS 2024 panel**.
  If you don't see the icon, check the toolbar settings wheel; MSFS shows about 13 icons at most.
- **In X-Plane 12**: install the free **[FlyWithLua NG+](https://forums.x-plane.org/index.php?/files/file/82888-flywithlua-ng-next-generation-plus-edition-for-x-plane-12-win-lin-mac/)**,
  download `BeingAPilot-XPlane-FlyWithLua.zip` from the [latest release](https://github.com/ginoleopoldo/beingapilot-releases/releases/latest) and copy `BeingAPilot.lua`
  into `X-Plane 12/Resources/plugins/FlyWithLua/Scripts/`. Open it from **Plugins → FlyWithLua → FlyWithLua Macros → Being a Pilot: widget**,
  or assign a key to the command `BeingAPilot/widget_toggle`. The widget supports training controls. GSX is available only in MSFS.
- **On a second monitor**: **View → Widget window** (F9), always on top.
- **On an iPad or iPhone**: open the flight widget with a QR code. See [iPad, tablet or second PC](#ipad-tablet-or-second-pc).

The browser widget also has an **ATC** tab with the VATSIM and IVAO controllers online and their frequencies, for your
airports and the centres along your route. It is not shown in the in-sim windows.

The app must stay open while you fly: it runs the flight logic.

## iPad, tablet or second PC

Click the **iPad / iPhone** box in the sidebar and scan the QR code (same Wi-Fi). Choose whether it opens the **flight widget** or the **full app**.

**Simulator → Open the app on an iPad or another PC** shows the address to type in the device's browser
(same Wi-Fi). The PC running Being a Pilot remains the one in control.

## Updates

The app checks for new versions at start-up, downloads them in the background and installs them
**when you close it**, never during a flight. You can restart right away when asked, or check manually from **? → Check for updates**.

## Your data and backups

- Everything is stored on your PC in `%APPDATA%\Being a Pilot\data` (**File → Open data folder**).
- The app keeps automatic backups (the last 60). **Settings → Export backup** saves a `.bapbackup` file you can move to another PC.
- Uninstalling the app does **not** delete your career.

## Troubleshooting

| Problem | Try this |
|---|---|
| *"The Being a Pilot bridge is already running"* | Close the black window of the old `Avvia Being a Pilot.bat`, then press **Retry**. |
| The app doesn't see the simulator | Start the flight and wait at the gate for a few seconds, then check **Simulator**. In X-Plane 12.1.1 or later, make sure **Settings → Network → Disable Incoming Traffic** is off. |
| No toolbar icon in MSFS 2024 | Restart the flight (panels load at flight start). Check the toolbar settings wheel. With many add-ons in Community, try with fewer. |
| Panel installation failed | Close MSFS and retry from **Settings → MSFS 2024 panel → Reinstall** (or **Simulator → Install or update the MSFS 2024 panel**). |
| No real schedules | Add an AeroDataBox key or OpenSky credentials: see [Real schedules](#real-schedules-get-your-free-api-keys). |
| No Being a Pilot widget in X-Plane | Check that FlyWithLua NG+ is installed and `BeingAPilot.lua` is in `FlyWithLua/Scripts`. Look for errors in `X-Plane 12/Log.txt` or in `Scripts (Quarantine)`. |
| Windows displays a SmartScreen warning | Check the installer source as described under [Install](#install). |

## Bugs and requests

Use **[Issues](https://github.com/ginoleopoldo/beingapilot-releases/issues/new/choose)**:

- **Bug**: something doesn't work. The in-app *Report a problem* button saves a report file
  (in the data folder, `beta-reports`): review it for personal information and remove any credentials before attaching it to a public issue.
- **Request**: an idea, an airline, an airport, an improvement.

Search existing issues first and add a 👍 to the ones you care about: it's how requests get prioritised.

## Privacy

- No account, no tracking. Career and flights stay on your PC.
- Your AeroDataBox key, OpenSky credentials and SimBrief ID are stored locally and sent only to those services.
- The app contacts public services for data: aviationweather.gov (weather), SimBrief, AeroDataBox,
  OpenSky Network, adsbdb (aircraft types for OpenSky flights), OurAirports (airports and runways), VATSIM and IVAO (online ATC), [VATSpy Data Project](https://github.com/vatsimnetwork/vatspy-data-project) by VATSIM (airspace boundaries, CC BY-SA 4.0), GitHub (updates).
- The Performance monitor reads your PC's load and your MSFS settings file locally; nothing is sent anywhere.

## License

Being a Pilot is **free for personal use**, but it is **not open source**.
Copyright (c) 2026 Gino Leopoldo Patrassi. All rights reserved.

- Do not re-upload, mirror, share or sell the installer or any part of the app. Link to this page instead.
- Do not decompile, reverse engineer, unpack or modify the app, its MSFS panel or its X-Plane widget.
- Do not copy or reimplement its career and game logic, texts, interface or databases in other products.
- Do not scrape or extract its data, or use it to train AI systems.
- No warranty. For flight simulation only, never for real-world aviation.

The installer asks you to accept the full [End User License Agreement](LICENSE.txt).
For permissions, open an issue.

---

Being a Pilot is an independent project, not affiliated with or endorsed by Microsoft, Asobo Studio, Laminar Research, Navigraph/SimBrief, the FlyWithLua authors,
VATSIM, IVAO or any airline. All trademarks belong to their respective owners.
Airline logos are shown only to identify the airlines and belong to them (images from Wikimedia Commons via Wikidata).
The source code is private; this repository hosts releases, bug reports and requests.
