# Hydro Lodge App

## Overview
The Hydro Lodge App is the software application being developed as part of the Hydro Lodge growing system. Built with React Native, Expo and Expo Router, it provides the application layer for the wider project.

## Purpose
The App is intended to let users manage growing units and plants, monitor growing information, and access Hydro Lodge articles, events and educational resources.

## Relationship to Other Projects
The App is part of the Physical pillar of [YSSL Inc.](https://github.com/ysslincofficial/YSSL-Inc-Official) and one component of [Hydro Lodge](https://github.com/ysslincofficial/Hydro-Lodge). Its intended role is to connect the growing unit with the separate server, sensor technology and supporting resources.

## Repository Contents
The repository contains the React Native application, including its routes, screens, reusable components, assets and development configuration. The application source and its package files are in `HydrolodgeCompanionApp/`.

## Setup and Running
**Requirements:** Node.js 24 (specified in the repository's `.nvmrc`) and npm.

From the repository directory, run:

```sh
cd HydrolodgeCompanionApp
npm ci
npm run web
```

This starts the Expo web development preview. For the Expo development server, run `npm start`; use `npm run android` or `npm run ios` to launch the corresponding target when its platform tools are installed. Run `npm run lint` for the available code check.

The web preview can be started separately, but features that make API requests require the Hydro Lodge Server to be running and reachable on port 3000.

## Development Status
The App is an active prototype with account, growing-unit, plant-management, monitoring, article, event and educational screens. Some monitoring views use demonstration data, and service-dependent features require backend configuration and further validation. The App is not yet integrated with live physical sensor measurements.

## Development Direction
Development is focused on improving the App and connecting it with the separate backend and experimental sensor code and measurement data. The longer-term direction is an integrated system linking the growing unit, sensor technology, server and App.

## Licensing
Original Hydro Lodge materials owned by or authorized for licensing by YSSL Inc. are governed by the [Hydro Lodge project MIT License](LICENSE). Third-party software and materials remain subject to their own terms.

## Support
Support helps advance application development, testing, backend connection and future sensor integration.

**[Sponsor YSSL on GitHub Sponsors](https://github.com/sponsors/ysslincofficial)** to support company-level work, or contact [hi@yoursweetspot.life](mailto:hi@yoursweetspot.life) for partnership inquiries and other support arrangements.
