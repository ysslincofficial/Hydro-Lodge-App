# Hydro Lodge Companion App

This repository contains the Hydro Lodge companion-app prototype, built with React Native, Expo, and Expo Router. It is one component of the broader project; see the [Hydro Lodge overview](https://github.com/ysslincofficial/Hydro-Lodge) for the mission and related components.

## Requirements

Use a current Node.js version compatible with Expo SDK 54. The app dependencies and scripts are defined in `HydrolodgeCompanionApp/package.json`; the npm lockfile is in that directory.

## Install and run

```sh
cd HydrolodgeCompanionApp
npm ci
npm run web
```

This starts the Expo web development preview. To start the Expo development server for a device or emulator, run `npm start`; the `npm run android` and `npm run ios` scripts launch the corresponding Expo targets where the required platform tools are installed.

The app currently opens on the login screen and includes account, unit and plant-management, article, event, and educational screens. Some monitoring views use demonstration data; service-dependent screens require a separately configured backend. The app and experimental sensor are not an integrated deployed system.

## Available checks

```sh
npm run lint
```

## Source layout

Application routes and screens are under `HydrolodgeCompanionApp/src/app/`. Plant monitoring screens are under `src/app/screens/plant-monitoring/`; account, article, event, and educational screens are in sibling directories.

## What support enables

Support helps us improve and test the app's account, unit, plant-tracking, and educational screens, and work toward reliable integration with the separate backend. Monitoring and service-dependent features still need validation beyond the local prototype.

We share what is working, what remains experimental, and what we are working toward.

**[Sponsor YSSL on GitHub Sponsors](https://github.com/sponsors/ysslincofficial)** to support our company-level work. For partnership inquiries or other support arrangements, contact [hi@yoursweetspot.life](mailto:hi@yoursweetspot.life).
## License

Original Hydro Lodge project materials are governed by the single [Hydro Lodge project MIT License](LICENSE). The license applies to materials YSSL Inc. owns or is authorized to license; third-party software and materials remain subject to their own terms.
