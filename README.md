# Hydro Lodge App

## Overview

The Hydro Lodge App is the companion application being developed as part of the broader Hydro Lodge growing system. Built with React Native, Expo, and Expo Router, it provides the digital interface for managing growing units, plants, monitoring information, and educational resources.

## Purpose

The App is being developed to:
- Give users a way to manage their Hydro Lodge growing units and plants.
- Provide access to growing information and monitoring features.
- Connect users with Hydro Lodge articles, events, and educational resources.
- Provide the application layer for the future integration of growing-unit sensor data and backend services.

## Relationship to Other Projects

The App is part of the Physical pillar of [YSSL Inc.](https://github.com/ysslincofficial/YSSL-Inc-Official) and one component of the broader [Hydro Lodge](https://github.com/ysslincofficial/Hydro-Lodge) project. Its development connects with several supporting repositories:

- **[Hydro Lodge](https://github.com/ysslincofficial/Hydro-Lodge)** — Central project overview and physical growing-system development.
- **[Hydro Lodge Server](https://github.com/ysslincofficial/Hydrolodge-Server)** — Backend services, account management, growing-unit data, and application connections.
- **[Hydro Lodge Sensor](https://github.com/ysslincofficial/Hydro-Lodge-Sensor)** — Experimental EIT measurement and reconstruction technology.
- **[Hydro Lodge General](https://github.com/ysslincofficial/Hydrolodge-General-Repo)** — Technical references and draft API schema.
- **[Hydro Lodge WordPress](https://github.com/ysslincofficial/HydroLodge-WordPress)** — Website development materials and supporting content.
- **[Hydro Lodge WordPress Database](https://github.com/ysslincofficial/Hydrolodge-WordPress-Database)** — Database-related files supporting the wider project.

These components are maintained separately as development continues toward a connected growing system.

## Repository Contents

This repository contains the companion application's source code and development configuration:

- **Application screens and routes** — Account, growing-unit, plant-management, monitoring, article, event, and educational sections.
- **Application assets** — Images, icons, fonts, and other interface resources.
- **Navigation and layout** — Expo Router configuration and application structure.
- **API client** — Configuration for communication with the separate Hydro Lodge Server.
- **Development files** — Package configuration, dependency lockfile, TypeScript configuration, and linting setup.

The application source and its package files are located in `HydrolodgeCompanionApp/`.

## Setup and Running

**Requirements:** Node.js 24 and npm. The required Node.js version is specified in the repository's `.nvmrc` file.

Clone the repository and enter the application directory:

\`\`\`sh
git clone https://github.com/ysslincofficial/Hydro-Lodge-App.git
cd Hydro-Lodge-App/HydrolodgeCompanionApp
\`\`\`

Install dependencies and launch the web development preview:

\`\`\`sh
npm ci
npm run web
\`\`\`

Other available commands:

- `npm start` — Starts the Expo development server.
- `npm run android` — Launches the Android development target.
- `npm run ios` — Launches the iOS development target.
- `npm run lint` — Runs the available code checks.

Android and iOS development require the corresponding platform tools.

**Backend connection:** The App's API client connects to the Hydro Lodge Server on port 3000. The web preview can be launched separately, but features that make API requests require the [Hydro Lodge Server](https://github.com/ysslincofficial/Hydrolodge-Server) to be running and reachable.

## Development Status

The App is an active prototype built with React Native, Expo, and Expo Router. Current development includes account screens, growing-unit and plant-management interfaces, monitoring views, and educational content.

Some monitoring views use demonstration data, and service-dependent features require backend configuration and further validation. The App is not yet connected to live physical sensor measurements, and the application, server, and experimental sensor remain separate components.

## Development Direction

Development is focused on improving the existing application and connecting it with the wider Hydro Lodge system. This includes:
- Connecting application features with the separate backend services.
- Integrating experimental sensor code and measurement data.
- Developing more complete growing-unit and plant-monitoring functionality.
- Moving toward a connected system linking the physical growing unit, sensor technology, server, and companion application.

## Licensing

Original Hydro Lodge materials owned by or authorized for licensing by YSSL Inc. are governed by the [Hydro Lodge project MIT License](LICENSE). Third-party software and materials remain subject to their respective terms.

## Support

Support helps YSSL advance application development, improve and test existing features, connect backend services, and work toward sensor integration.

We share what is working, what remains experimental, and what we are working toward.

**[Sponsor YSSL on GitHub Sponsors](https://github.com/sponsors/ysslincofficial)** to support company-level development. For partnership inquiries or other support arrangements, contact [hi@yoursweetspot.life](mailto:hi@yoursweetspot.life).
