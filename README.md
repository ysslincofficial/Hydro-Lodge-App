# Hydro Lodge Companion App

This repository contains the Hydro Lodge mobile application, built with React Native, Expo, and Expo Router. For the full project mission and related components, see [Project Overview](https://github.com/ysslincofficial/Hydro-Lodge).

## Requirements

Use a current Node.js version compatible with Expo SDK 54. The app dependencies and scripts are defined in `HydrolodgeCompanionApp/package.json`; the npm lockfile is in that directory.

## Install and run

```sh
cd HydrolodgeCompanionApp
npm ci
npm run web
```

This starts the Expo web development preview. To start the Expo development server for a device or emulator, run `npm start`; the `npm run android` and `npm run ios` scripts launch the corresponding Expo targets where the required platform tools are installed.

The app currently opens on the login screen. Some monitoring views use demonstration data, and service-dependent screens may require separately configured backend services. The sensor and companion app are separate project components and are not yet a single fully integrated deployed system.

## Available checks

```sh
npm run lint
```

## Source layout

Application routes and screens are under `HydrolodgeCompanionApp/src/app/`. Plant monitoring screens are under `src/app/screens/plant-monitoring/`; account, article, event, and educational screens are in sibling directories.

## What support enables

Support helps us build and test app features for managing growing units, tracking plants, and making growing education accessible. It also supports the work needed to connect the app with Hydro Lodge's backend and experimental monitoring efforts; some service-dependent features remain in development.

We share what is working, what remains experimental, and what we are working toward.

**[Sponsor YSSL on GitHub Sponsors](https://github.com/sponsors/ysslincofficial)** to support our company-level work. For partnership inquiries or other support arrangements, contact [hi@yoursweetspot.life](mailto:hi@yoursweetspot.life).
## License

Original Hydro Lodge project materials are governed by the single [Hydro Lodge project MIT License](LICENSE). The license applies to materials YSSL Inc. owns or is authorized to license; third-party software and materials remain subject to their own terms.
