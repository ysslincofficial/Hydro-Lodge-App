## About the Project
The Hydro Lodge Companion App is a mobile application developed to support the Hydro Lodge indoor food-growing system. It brings together plant monitoring, growing resources, educational content, and community events in one accessible interface. The application is designed to provide users with a way to interact with their growing system, follow plant conditions, access information about growing and food, and engage with related activities. It is also being developed with the intention of integrating data from the Hydro Lodge sensor system, connecting the application's user interface with ongoing sensor research and development.

## The Technology
The application is built using React Native and Expo, allowing it to run as a cross-platform mobile application. Its architecture uses Expo Router for screen navigation and Axios for API communication. The application is developed in JavaScript and TypeScript, with a modular screen structure that separates the main application areas and their supporting components. This provides a foundation for further development, including additional application features, backend services, and integration with external data sources.

## How It Works
The application is organized around four main areas:
1. **Plant Monitoring:** Provides an interface for managing growing units, organizing plants, and viewing sensor information. The monitoring interface is designed to accommodate data from the Hydro Lodge sensor system as integration develops.
2. **Articles:** Provides a structure for accessing growing information, plant care resources, cultural food content, dietitian support, meal planning, and cooking-related resources.
3. **Kidz Corner:** An area planned for educational and interactive content for younger users.
4. **Events:** Provides an area for displaying Hydro Lodge activities, workshops, and related events.

The application also includes account-related screens for user registration, login, and account management.

## Technical Implementation
**Application development**
* React Native mobile application
* Expo SDK 54
* Expo Router for application navigation
* JavaScript and TypeScript
* Axios for API requests and communication
* Modular screen and component structure

**Application services and data**
The application includes API communication for retrieving user-associated growing units and is structured to support the exchange of information between the mobile interface and supporting services. The plant monitoring interface includes sensor-data displays and plant-management components. Its current demonstration data provides a basis for developing and testing the monitoring experience as the sensor and application systems move toward integration.

## Repository Structure
The main application is contained in the `HydrolodgeCompanionApp/` directory.
| Directory or file | Purpose |
| --- | --- |
| `src/app/screens/` | Main application screens and user-facing features |
| `src/app/screens/plant-monitoring/` | Growing-unit, plant, and sensor-monitoring interfaces |
| `src/app/screens/articles/` | Article categories and content screens |
| `src/app/screens/account/` | Registration, login, and account-management screens |
| `src/app/screens/events.jsx` | Events interface |
| `src/app/screens/kidz-corner.jsx` | Kidz Corner interface |
| `src/app/` | Application navigation and supporting screen components |
| `package.json` | Application dependencies and development scripts |
| `.nvmrc` | Node.js version configuration |

## Project Focus
This app is part of a broader effort to develop an accessible, connected indoor food-growing system. An important area of development is the integration of the application with the Hydro Lodge sensor project, which investigates Electrical Impedance Tomography (EIT) for studying conditions beneath the soil surface and changes associated with plant root development. The sensor system and mobile application are separate development projects with complementary roles. The sensor project focuses on measurement, data acquisition, and reconstruction. The companion application provides the software interface through which growing information and, as integration progresses, sensor data can be presented to users.

The application is therefore being developed with an architecture that can support the continued expansion of the Hydro Lodge system and its connected technologies.

## Collaboration and Development
Hydro Lodge is an ongoing research and development initiative, and we welcome interest from people interested in contributing to the development of the companion application.
We are particularly interested in connecting with people working in or bringing expertise in areas such as:
* Mobile application development
* React Native and Expo
* JavaScript and TypeScript development
* API development and backend integration
* Application architecture and user experience
* Data visualization and sensor-data integration
* Software testing and quality assurance
* Human-computer interaction and accessible application design

Contributions could include technical feedback, application improvements, interface development, API integration, testing, and new approaches to connecting software with the Hydro Lodge growing and sensor systems. Whether you are an experienced developer, software engineer, designer, or someone with a relevant interdisciplinary perspective, we invite you to explore the repository and get in touch through the project's GitHub discussions and issues. Contributions and collaborative development are welcome.

**To get involved email Marguerite Apotre at hi@yoursweetspot.life**
