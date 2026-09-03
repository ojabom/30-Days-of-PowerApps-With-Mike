# Day 2 — Power Apps Studio and Your App Shell

**Estimated time:** 75 minutes
**Capstone milestone:** Build a three-screen application shell with working navigation and disciplined names.

## Today’s mission

Today you will learn the Power Apps Studio workspace by using it. You will add the three initial screens for Workplace Service Desk, organise them in Tree view and connect them with navigation buttons.

## Learning outcomes

By the end of this lesson, you will be able to:

- Identify the key Power Apps Studio authoring areas
- Explain the relationship between a selected object, property and formula
- Add, rename and reorder screens and controls
- Navigate between screens with Power Fx
- Save a meaningful app version

## Before you begin

Complete Day 1 and open your saved app. Keep [Control baseline](../docs/control-baseline.md) available.

## Concept in plain language

Power Apps Studio is the maker’s workspace. Five areas will matter every day:

- **Tree view:** the hierarchy of screens, containers and controls
- **Canvas:** the visible screen being designed
- **Property selector:** the particular characteristic or behaviour being edited
- **Formula bar:** the formula assigned to that property
- **Authoring menu:** data, variables, media, Power Automate and advanced tools

The most important habit is to know exactly what you have selected and which property you are editing before typing a formula.

## Business scenario

Workplace Service Desk needs separate spaces for a landing page, a request list and a request form. The app does not yet need live data; today you are creating its navigation skeleton.

## Guided build

### Step 1 — Explore the Studio deliberately

Open each of these areas and locate it without changing the app:

1. Tree view
2. Insert
3. Data
4. Variables
5. Search
6. Settings
7. App checker
8. Preview

Select `lblWelcomeTitle`, switch among its `Text`, `Visible`, `Color`, `Width` and `Height` properties, and observe how the formula bar changes.

### Step 2 — Add the request list screen

1. Add a blank screen.
2. Rename it `scrRequests`.
3. Add a title control named `lblRequestsTitle`.
4. Set its text to:

```powerfx
"My Requests"
```

5. Add supporting text named `lblRequestsSubtitle`:

```powerfx
"Search, review and track your service requests."
```

### Step 3 — Add the request form screen

1. Add another blank screen.
2. Rename it `scrRequestForm`.
3. Add `lblRequestFormTitle` with this text:

```powerfx
"Create a Request"
```

4. Add `lblRequestFormSubtitle`:

```powerfx
"Tell us what you need and why it matters."
```

### Step 4 — Navigate from Welcome to Requests

Change `btnStartChallenge.OnSelect` to:

```powerfx
Navigate(
    scrRequests,
    ScreenTransition.Fade
)
```

Preview the app and confirm that the button opens `scrRequests`.

### Step 5 — Add request-list actions

On `scrRequests`, add:

- `btnNewRequest` with text `New request`
- `btnRequestsHome` with text `Home`

Set `btnNewRequest.OnSelect`:

```powerfx
Navigate(
    scrRequestForm,
    ScreenTransition.Cover
)
```

Set `btnRequestsHome.OnSelect`:

```powerfx
Navigate(
    scrWelcome,
    ScreenTransition.Fade
)
```

### Step 6 — Add form-screen actions

On `scrRequestForm`, add `btnCancelRequest` with text `Cancel`.

Set its `OnSelect` to:

```powerfx
Back(ScreenTransition.UnCover)
```

For now, this button only returns to the previous screen. Later lessons will add unsaved-change protection.

### Step 7 — Review Tree view

Confirm this minimum structure:

```text
App
├── scrWelcome
│   ├── lblWelcomeTitle
│   ├── lblWelcomeSubtitle
│   └── btnStartChallenge
├── scrRequests
│   ├── lblRequestsTitle
│   ├── lblRequestsSubtitle
│   ├── btnNewRequest
│   └── btnRequestsHome
└── scrRequestForm
    ├── lblRequestFormTitle
    ├── lblRequestFormSubtitle
    └── btnCancelRequest
```

Your order can vary, but no control should still have an unexplained default name such as `Button3`.

### Step 8 — Save with version notes

Save the app with:

`Day 2 - Added three-screen app shell and navigation`

## Formula lab

```powerfx
Navigate(
    scrRequestForm,
    ScreenTransition.Cover
)
```

- `Navigate` opens a specified screen.
- `scrRequestForm` is a direct screen reference.
- `ScreenTransition.Cover` controls the visual movement between screens.
- Navigation should support the user’s mental model; animations should not become decoration that slows the task.

Compare it with:

```powerfx
Back(ScreenTransition.UnCover)
```

`Back` returns through navigation history. It does not guarantee a particular named destination, which is useful for a Cancel action reached from more than one place.

## Verify your work

Test this route:

1. `scrWelcome` → Start the challenge
2. `scrRequests` → New request
3. `scrRequestForm` → Cancel
4. `scrRequests` → Home

You should finish on `scrWelcome` without an error.

## Common mistakes

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Formula points to `Screen2` | Screen was not renamed before writing formulas | Rename it and use the new name in formulas |
| `Back()` goes somewhere unexpected | Preview history contains an earlier route | Restart preview and test from the first screen |
| Control is difficult to find | It still has a generated name | Rename it by purpose in Tree view |
| Editing changes the wrong control | The canvas selection is nested or ambiguous | Confirm the selected item in Tree view before editing |

## Exercises

### Level 1 — Follow

Add a `btnFormHome` button on `scrRequestForm` that navigates directly to `scrWelcome`.

### Level 2 — Modify

Try `Fade`, `Cover`, `UnCover`, `CoverRight` and `UnCoverRight`. Choose one transition rule for forward navigation and one for backward navigation. Record the rule in your learning journal.

### Level 3 — Build

Add a fourth screen called `scrHelp`. Provide a way to reach it from `scrWelcome` and return safely. Use meaningful names without referring to the example tree.

## Completion checklist

- [ ] I can locate the main Studio authoring areas
- [ ] My three required screens have meaningful names
- [ ] Forward and backward navigation works
- [ ] Generated control names have been replaced
- [ ] I saved with Day 2 version notes
- [ ] I captured my progress evidence

## Knowledge check

1. What determines which formula is displayed in the formula bar?
2. When might `Back()` be preferable to `Navigate()`?
3. Why is `btnNewRequest` a better name than `Button1`?

<details>
<summary>Show suggested answers</summary>

1. The selected object and selected property determine the formula shown.
2. When an action should return to whichever screen the user came from rather than a single fixed destination.
3. It communicates the control type and business purpose, making formulas and maintenance easier.

</details>

## Stretch challenge

Set `App.StartScreen` to `scrWelcome` if it is not already the start screen. Avoid placing navigation in `App.OnStart`; keep start-screen selection explicit.

## Next

On Day 3, you will turn static screens into reactive experiences by combining controls, properties and behaviour formulas.

## Official references

- [Understand Power Apps Studio](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/power-apps-studio)
- [Navigate and Back functions](https://learn.microsoft.com/en-us/power-platform/power-fx/reference/function-navigate)
- [StartScreen property](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/app-object)
