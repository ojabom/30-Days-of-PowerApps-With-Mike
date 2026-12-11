# Getting Started

## Use a safe learning environment

Do not build the challenge in a production environment unless your organisation has explicitly approved it. Use a developer, trial, personal learning or designated sandbox environment appropriate to your account.

Before starting, confirm that you can:

1. Sign in at [make.powerapps.com](https://make.powerapps.com/).
2. Select the correct environment from the environment picker.
3. Create and save a canvas app.
4. Create SharePoint lists in a learning site before Day 9.
5. Create cloud flows before Day 25.

Microsoft’s current blank-app guidance lists access to Power Apps and the Environment Maker role as prerequisites. Your organisation may apply additional policies.

## Environment options in 2027

| Option | Good for | Watch out for |
| --- | --- | --- |
| **Personal developer environment through environment routing** | Most learners in a work or Microsoft 365 developer tenant | Your admin turns it on. The environment is managed, so anyone who *runs* the app needs a premium licence (a Power Apps trial is fine for practice). |
| Trial environment | A quick start when you have no admin help | Expires after 30 days. |
| Existing sandbox | Teams that already have one | Needs 1 GB of spare Dataverse database capacity to create a new one. |
| Default environment | Last resort | Shared with everyone in the tenant. Keep the app private and name it clearly. |

Unmanaged developer environments from the Power Apps Developer Plan are deprecated and are suspended from 15 December 2026. Personal environments with Dataverse that sit unused for 60 days are deleted, so open yours at least once a month while you work through the course.

**Admins:** to turn on routing, create an environment group, then go to **Power Platform admin center → Manage → Environment groups → Environment routing**, tick Power Apps and Power Automate cloud flows, and add a rule that points a security group (or Everyone) at that environment group.

## Browser and authoring setup

- Use a supported desktop browser.
- Keep browser zoom at a comfortable level.
- Allow the Power Apps sign-in and connection prompts required by your organisation.
- Close unrelated Power Apps Studio tabs to reduce the chance of editing an old session.
- Save frequently with meaningful version notes.

## Challenge naming

Use these learner-safe names:

- App: `30 Days Service Desk - Your Name`
- SharePoint site: an existing approved learning site
- Primary list: `ServiceRequests`
- Supporting list: `RequestCategories`
- Activity list: `RequestActivities`

Do not use confidential organisational data. The sample data in this repository is fictional.

## App type

Create a **blank responsive canvas app**. If the responsive option is unavailable in your environment, create a tablet app and follow the responsive display settings documented on Day 6.

## Keep evidence of progress

At the end of each day, record:

- One screenshot
- One formula you understood
- One mistake you corrected
- One improvement you want to make later

This becomes your Day 30 portfolio story.

## Official references

- [Create a blank canvas app](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/create-blank-app)
- [Understand Power Apps Studio](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/power-apps-studio)
- [Canvas apps documentation](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/)
- [Environment routing](https://learn.microsoft.com/en-us/power-platform/admin/default-environment-routing)
- [Personal environments](https://learn.microsoft.com/en-us/power-platform/admin/personal-environments-overview)
