# SummitOS — Smart Solar Safety Jacket Companion

A responsive, front-end web prototype for the **Smart Solar Safety Jacket** college team project. The interface is inspired by wearable-device companion apps: users can sign in to a demo profile, register a jacket model, preview heating controls, view illustrative power information and explore emergency-readiness screens.

> **Important:** This repository is a UI/software prototype. It does not connect to a physical jacket, operate heating pads, charge a battery, detect real crashes, provide GPS tracking, transmit SOS alerts or contact rescue services. All such controls are simulated. Browser geolocation is requested only after the user clicks the location button and is not transmitted anywhere.

## Features

- Responsive sign-in screen (demo profile; no password/account backend).
- Jacket model registration using a demo `SSJ-` model-number format.
- Simulated device pairing and connection state.
- Heating presets matching the project brief: **35°C, 45°C and 55°C**, plus OFF.
- Illustrative battery percentage and solar top-up interaction.
- Safety center with a clearly labelled SOS confirmation preview.
- Demo fall-sensor status interaction.
- Optional browser location preview with explicit permission.
- Project overview and original presentation included in `docs/`.

## Run locally

No build tools or package installation are required.

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Enter a name and email on the sign-in screen.
4. Open **My jacket** and register a model such as `SSJ-2026-001`.
5. Pair the demo device and explore the dashboard.

For the best local development experience, use VS Code with the **Live Server** extension.

## Deploy with GitHub Pages

1. Create a new GitHub repository, for example `smart-solar-safety-jacket`.
2. Upload all files and folders from this project.
3. In the repository, open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then save.
6. Wait for GitHub Pages to publish the site.

## Project structure

```text
smart-solar-safety-jacket/
├── index.html
├── styles.css
├── app.js
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── project-overview.md
│   └── Smart_Solar_Safety_Jacket_1.pptx
└── assets/
    └── (optional project images)
```

## Project concept from the team presentation

The presentation describes a wearable jacket for bikers, trekkers and solo travellers in cold, remote Himalayan regions. Its proposed system combines:

- Carbon-fibre heating pads on the chest, back and collar.
- Flexible solar panels on the shoulders, upper back and chest.
- USB power-bank support and a secondary cold-resistant battery slot.
- Smartphone app monitoring over Bluetooth.
- GPS location, satellite/low-power communication and SOS.
- Fall/crash sensing, reflective piping, emergency whistle and detachable tether.

The presentation explicitly notes that **GPS can calculate location but cannot transmit an SOS without a network or satellite communication link**. The real-world system therefore needs appropriate communications hardware and field testing.

## Future hardware integration

A real product would need a documented hardware interface and safety review before the UI can control it. A possible development path:

1. Select a microcontroller with Bluetooth Low Energy support.
2. Define and document a BLE GATT service/characteristic protocol.
3. Add authenticated device provisioning and secure user/device association.
4. Integrate battery telemetry and a certified heating power controller.
5. Design fail-safe thermal cut-off, current protection and watchdog behaviour.
6. Evaluate motion sensing with carefully validated thresholds and false-alarm handling.
7. Integrate a suitable satellite communicator or supported network service for remote SOS.
8. Conduct electrical, thermal, waterproofing, usability and field safety testing.

Do not connect experimental heating or emergency hardware to people without qualified engineering review and appropriate testing.

## Tech stack

- HTML5
- CSS3 (responsive layout)
- Vanilla JavaScript
- Browser Local Storage for demo model registration
- Browser Geolocation API (optional, user-permission based)

## Academic use

This is a student project prototype. Update the team names, project details, screenshots and credits before submission. Do not present simulated features as completed physical hardware.

## License

See [LICENSE](LICENSE).
