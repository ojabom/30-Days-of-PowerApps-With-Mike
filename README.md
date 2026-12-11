# 30 Days of Power Apps

**From blank canvas to a responsive, production-ready business app.**

Created by **Michael Ojabo** as a practical, project-based learning challenge for new and developing Power Apps makers.

> You do not need to finish this challenge in 30 consecutive calendar days. Treat each “day” as a focused learning module and move at a pace that lets you understand and practise the material.

## What you will build

Across the challenge, you will build **Workplace Service Desk**, a responsive request and approval application with:

- Request submission and editing
- A searchable “My Requests” workspace
- Attachments and activity history
- Requester, approver and administrator experiences
- Approval automation and notifications
- Loading, empty, success, error and no-access states
- Responsive desktop and mobile layouts
- Testing, performance optimisation and deployment guidance

The core path uses **Power Apps canvas apps, Power Fx, SharePoint and Power Automate** so Microsoft 365 learners can participate without requiring premium connectors. Optional Dataverse notes can be added as extension material.

## Who this is for

This challenge is for:

- Complete beginners who have never built an app
- Excel and SharePoint users ready to move into low-code development
- Citizen developers who want stronger engineering habits
- Power Apps makers who can build prototypes but want production-ready practices
- Trainers looking for a structured, reusable Power Apps curriculum

No traditional programming experience is required. Familiarity with Microsoft 365 is helpful.

## Learning approach

Every lesson follows the same rhythm:

1. Today’s mission
2. Learning outcomes
3. Concepts explained in plain language
4. A real business scenario
5. Guided build
6. Explained Power Fx formulas
7. Common mistakes
8. Three exercise levels: Follow, Modify and Build
9. Completion checklist
10. Knowledge check
11. Next-day preview

## Challenge map

| Day | Topic | Status |
| ---: | --- | --- |
| 01 | [Welcome to Power Apps](01_Day_Welcome/README.md) | Complete |
| 02 | [Power Apps Studio and your app shell](02_Day_Power_Apps_Studio/README.md) | Complete |
| 03 | [Controls, properties and behaviours](03_Day_Controls_Properties_Behaviours/README.md) | Complete |
| 04 | [Power Fx fundamentals](04_Day_Power_Fx_Fundamentals/README.md) | Complete |
| 05 | [Variables and collections](05_Day_Variables_Collections/README.md) | Complete |
| 06 | [Responsive containers](06_Day_Responsive_Containers/README.md) | Complete |
| 07 | [Theme and design system](07_Day_Theme_Design_System/README.md) | Complete |
| 08 | [Designing the data model](08_Day_Data_Model/README.md) | Complete |
| 09 | [Building the SharePoint backend](09_Day_SharePoint_Backend/README.md) | Complete |
| 10 | [Connecting to data](10_Day_Connecting_Data/README.md) | Complete |
| 11 | [Records and tables](11_Day_Records_Tables/README.md) | Complete |
| 12 | [Galleries](12_Day_Galleries/README.md) | Complete |
| 13 | [Search, filter and sort](13_Day_Search_Filter_Sort/README.md) | Complete |
| 14 | [Delegation](14_Day_Delegation/README.md) | Complete |
| 15 | [Forms and form modes](15_Day_Forms/README.md) | Complete |
| 16 | [Patch and CRUD](16_Day_Patch_CRUD/README.md) | Complete |
| 17 | [Validation](17_Day_Validation/README.md) | Complete |
| 18 | [Error handling and recovery](18_Day_Error_Handling/README.md) | Complete |
| 19 | [Complex fields and relationships](19_Day_Complex_Fields/README.md) | Complete |
| 20 | [Attachments and media](20_Day_Attachments_Media/README.md) | Complete |
| 21 | [Users, roles and permissions](21_Day_Users_Roles/README.md) | Complete |
| 22 | [Components and navigation](22_Day_Components_Navigation/README.md) | Complete |
| 23 | [Responsive mobile experience](23_Day_Responsive_Mobile/README.md) | Complete |
| 24 | [Professional UX states](24_Day_UX_States/README.md) | Complete |
| 25 | [Power Automate approval](25_Day_Power_Automate_Approval/README.md) | Complete |
| 26 | [Notifications and status updates](26_Day_Notifications_Status/README.md) | Complete |
| 27 | [Performance optimisation](27_Day_Performance/README.md) | Complete |
| 28 | [Testing and debugging](28_Day_Testing_Debugging/README.md) | Complete |
| 29 | [Solutions, sharing and deployment](29_Day_Deployment/README.md) | Complete |
| 30 | [Final challenge and demonstration](30_Day_Final_Challenge/README.md) | Complete |

## Before you begin

You need:

- Access to [Power Apps](https://make.powerapps.com/)
- Permission to create canvas apps in a suitable learning environment
- Access to a SharePoint site where you may create lists, beginning on Day 9
- Power Automate access for Days 25 and 26
- A desktop browser for the building exercises

Read [Getting started](docs/getting-started.md) before Day 1 and [Control baseline](docs/control-baseline.md) before copying formulas.

Instructors can use the [facilitation guide](docs/instructor-guide.md), and learners can keep the [progress tracker](templates/learner-progress.md).

## Repository guide

```text
30-Days-Of-Power-Apps/
├── 01_Day_.../                 Daily lessons
├── app/                        App packages and weekly checkpoints
├── assets/sample-data/         Safe fictional learning data
├── docs/                       Setup and compatibility guidance
├── formulas/                   Reusable Power Fx patterns
├── solutions/                  Exercise solution guidance
└── templates/                  Authoring templates
```

## How to use the challenge

1. Fork or download the repository.
2. Create one dedicated Power Apps learning environment or use an environment approved by your organisation.
3. Complete the daily guided build.
4. Attempt the exercises before opening any solution guidance.
5. Save each milestone with meaningful version notes.
6. Keep a simple learning journal with screenshots, formulas and mistakes you corrected.
7. Demonstrate the final app to another person on Day 30.

## Formula compatibility

Power Apps control properties can differ between modern and classic controls. Each completed lesson identifies its assumed control type and calls out differences that matter, such as the modern Dropdown's `Default` property, the modern Combo box selecting multiple items by default, and when a modern text input updates its `Text` value. See [docs/control-baseline.md](docs/control-baseline.md).

Power Fx list separators and chaining separators can also vary by authoring locale. The examples use the English-style comma for function arguments and semicolon for behaviour chaining.

## Official references

- [Canvas apps documentation](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/)
- [Microsoft Power Fx overview](https://learn.microsoft.com/en-us/power-platform/power-fx/overview)
- [Create a blank canvas app](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/create-blank-app)
- [Understand Power Apps Studio](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/power-apps-studio)
- [Build responsive canvas apps](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/build-responsive-apps)

## Inspiration and originality

The daily-challenge format was inspired by the structure and learning momentum of [30 Days of Python](https://github.com/Asabeneh/30-Days-Of-Python). All Power Apps curriculum, examples, explanations, exercises, sample data and capstone materials in this repository are original.

## Contributing

Corrections, accessibility improvements, clearer explanations and alternative solutions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request.

## Licence

This repository is available under the [MIT License](LICENSE).

---

Build something useful. Understand why it works. Then make it better.
