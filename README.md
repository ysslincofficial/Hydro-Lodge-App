# Hydro Lodge

**A YSSL Inc. community-development project exploring accessible indoor food growing, education, and sensor research.**

YSSL Inc. is a generative development company. We create products, community-development resources, and policy ideas intended to measurably improve the lives of the people and organizations that use them. Hydro Lodge is one way we explore practical tools and learning opportunities around food, technology, and community participation.

## Project overview

Hydro Lodge brings together an indoor-growing companion app, educational resources, community activities, and experimental sensing. The aim is to develop useful resources that can support learning and local food-growing efforts. The project is in research and development; the app, server, website, and sensor work are separate components and are not yet a single fully integrated deployed system.

### What exists today

- **Companion app:** a React Native and Expo application with screens for accounts, growing units and plants, plant monitoring, articles, and events. It can be launched as a local browser preview (see below); some monitoring views use demonstration data.
- **Sensor research:** a separate Electrical Impedance Tomography (EIT) research project with measurement-acquisition code, experimental scan data, and conductivity reconstruction outputs. These outputs are not proof that individual roots are resolved; reliability and interpretation remain subjects of validation.
- **Supporting infrastructure:** separate server, WordPress, database, and coordination repositories support the wider project. Their current integration and deployment status varies.

## Try the app preview

From the app repository:

```sh
cd HydrolodgeCompanionApp
npm install
npm run web
```

This starts the Expo web development preview. It is not a production deployment, and screens that depend on connected services or sensor data may not show live integrated data.

## Repositories

- [Hydro Lodge Companion App](https://github.com/ysslincofficial/Hydro-Lodge-App) — mobile application and local web preview.
- [Hydro Lodge Sensor](https://github.com/ysslincofficial/Hydro-Lodge-Sensor) — EIT measurement and experimental reconstruction work.
- [Hydro Lodge Server](https://github.com/ysslincofficial/Hydrolodge_Server) — supporting server code.
- [Hydro Lodge WordPress](https://github.com/ysslincofficial/HydroLodge_WordPress) — website-related code.
- [Hydro Lodge WordPress database files](https://github.com/ysslincofficial/Hydrolodge_WordPress_Database) — technical database files; inspect carefully before reuse or deployment and do not treat as a production database.
- [Hydro Lodge coordination repository](https://github.com/ysslincofficial/Hydrolodge-General-Repo) — project-related coordination and supporting materials.

## What support makes possible

Sponsorship and other support help develop and test the products, pay people contributing to the work, grow a small team, and prepare useful resources for community use. For Hydro Lodge, that includes improving the companion app, continuing sensor experiments and validation, and developing education and community resources. Progress and experimental limitations should be communicated clearly.

## License

Original Hydro Lodge project materials are governed by the single [Hydro Lodge project MIT License](https://github.com/ysslincofficial/Hydro-Lodge-App/blob/main/LICENSE). Third-party software, data, and materials remain subject to their own license terms.
