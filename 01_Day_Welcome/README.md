# Day 1 — Welcome to Power Apps

**Estimated time:** 60 minutes
**Capstone milestone:** Create, name, save and run your first responsive canvas app.

## Today’s mission

Today you will enter Power Apps as a maker, create the Workplace Service Desk app from a blank responsive canvas and make your first interaction work. The aim is not to build a complete screen. It is to understand the basic loop you will repeat throughout the challenge: select an object, choose a property, write a formula, preview the result and save a version.

## Learning outcomes

By the end of this lesson, you will be able to:

- Explain what a canvas app is
- Select the correct Power Apps environment
- Create and save a blank responsive canvas app
- Add a control and configure a behaviour formula
- Preview and test the app

## Before you begin

Read [Getting started](../docs/getting-started.md). Confirm that you can sign in to Power Apps and create apps in a safe learning environment.

## Concept in plain language

Power Apps is a low-code platform for turning business processes into applications. A **canvas app** gives you control over the screens, controls, formulas and data connections that shape the user experience.

Power Fx is the formula language that connects those pieces. If you have used Excel formulas, the model will feel familiar: a property contains a formula, and the displayed result changes when its inputs change. Power Fx also supports behaviour formulas for actions such as selecting a button, navigating to another screen or saving data.

## Business scenario

Employees currently send service requests through chat and email. Requests become difficult to track, ownership is unclear and users do not know the current status. Across this challenge, you will replace that process with Workplace Service Desk.

The app will eventually serve three experiences:

- **Requester:** create and track requests
- **Approver:** review and decide requests
- **Administrator:** configure categories and monitor activity

Today, you create the foundation only.

## Guided build

### Step 1 — Open the correct environment

1. Go to [make.powerapps.com](https://make.powerapps.com/).
2. Use the environment picker to select your approved learning environment.
3. Do not continue if the selected environment is production and you have not been authorised to build there.

> **Which environment should I use in 2027?** Unmanaged developer environments created with the Power Apps Developer Plan are deprecated and are suspended from 15 December 2026, and developer environments can no longer be created from the admin center. Most organisations now use **environment routing**, which gives each maker a personal (managed) developer environment the first time they open Power Apps. If your admin has turned it on, you'll land there automatically. Running apps in a managed environment needs a premium licence; a Power Apps trial works for this course. See [docs/getting-started.md](../docs/getting-started.md).

### Step 2 — Create the app

1. Select **Create**.
2. Select **Create from blank**.
3. Choose **Responsive**.
4. Enter `30 Days Service Desk - Your Name` when prompted.
5. Select **Create**.
6. Open **Settings → Updates → New** and check that **Modern controls and themes** is on. New apps usually have it on already. The rest of the course uses modern controls.

If the Responsive option is unavailable, create a tablet canvas app. Day 6 will apply the required responsive settings and container structure.

### Step 3 — Rename the first screen

1. Open **Tree view**.
2. Select the first screen.
3. Rename it to `scrWelcome`.

Good names make formulas readable. `Navigate(scrWelcome)` communicates much more than `Navigate(Screen1)`.

### Step 4 — Add a title

1. Insert a text or label control on `scrWelcome`.
2. Rename it `lblWelcomeTitle`.
3. Set its text to:

```powerfx
"30 Days of Power Apps"
```

4. Add a second text control named `lblWelcomeSubtitle`.
5. Set its text to:

```powerfx
"From blank canvas to a production-ready business app"
```

Do not spend time perfecting the visual design today. Day 7 will introduce the design system.

### Step 5 — Add your first interaction

1. Insert a button.
2. Rename it `btnStartChallenge`.
3. Set its text to `Start the challenge`.
4. Select its `OnSelect` property.
5. Enter:

```powerfx
Notify(
    "Welcome to 30 Days of Power Apps!",
    NotificationType.Success
)
```

### Step 6 — Preview and save

1. Preview the app.
2. Select **Start the challenge**.
3. Confirm that a success notification appears.
4. Exit preview.
5. Save with version notes: `Day 1 - Created app and first interaction`.

## Formula lab

```powerfx
Notify(
    "Welcome to 30 Days of Power Apps!",
    NotificationType.Success
)
```

This formula belongs to `btnStartChallenge.OnSelect`.

- `Notify` asks Power Apps to display an in-app message.
- The first argument is the message text.
- `NotificationType.Success` gives the message a success treatment.
- Because `OnSelect` is a behaviour property, the formula runs when the user selects the button.

## Verify your work

Run the app and select the button three times. You should receive the same success message each time without leaving the screen or changing data.

## Common mistakes

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| You cannot create an app | Missing maker permission or wrong environment | Confirm the environment and ask its administrator for the required maker access |
| The button shows an error | Formula was entered in the wrong property | Select the button and set `OnSelect` |
| Nothing happens in Studio | You are still editing rather than previewing | Hold Alt while selecting or enter Preview mode |
| Your changes disappear | The app was not saved | Save and include version notes before closing |

## Exercises

### Level 1 — Follow

Change the notification text so it includes your first name.

### Level 2 — Modify

Add a second button named `btnShowGoal`. When selected, it should display this information message:

```powerfx
Notify(
    "My goal is to build a useful app, not just follow steps.",
    NotificationType.Information
)
```

### Level 3 — Build

Create a small “What I will build” section with three outcomes from the capstone description. Use clear control names without copying names from the lesson.

## Completion checklist

- [ ] I created the app in a safe environment
- [ ] The first screen is named `scrWelcome`
- [ ] My controls have meaningful names
- [ ] The notification formula works in preview
- [ ] I saved with Day 1 version notes
- [ ] I captured my progress evidence

## Knowledge check

1. What is the difference between a canvas app and Power Fx?
2. Why should you check the selected environment before building?
3. What causes an `OnSelect` formula to run?

<details>
<summary>Show suggested answers</summary>

1. A canvas app is the application experience; Power Fx is the formula language used to calculate values and define behaviours within it.
2. Environments separate applications, data and governance boundaries. Building in the wrong one can create security, ownership and deployment problems.
3. The formula runs when the user selects the control while playing or previewing the app.

</details>

## Stretch challenge

Add a text control that displays the signed-in maker’s name:

```powerfx
"Built by " & User().FullName
```

## Next

On Day 2, you will learn the Power Apps Studio workspace and turn this single screen into a clean, named application shell.

## Official references

- [Create a blank canvas app](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/create-blank-app)
- [Microsoft Power Fx overview](https://learn.microsoft.com/en-us/power-platform/power-fx/overview)
- [Notify function](https://learn.microsoft.com/en-us/power-platform/power-fx/reference/function-showerror)
