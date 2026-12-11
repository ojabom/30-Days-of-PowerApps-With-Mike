# Control Baseline and Formula Compatibility

Power Apps currently includes modern and classic controls. Their names may look similar while some properties differ. A copied formula can therefore be logically correct but still fail against a different control type.

## Baseline for this challenge

- Use responsive horizontal and vertical containers for page structure.
- Use modern input and display controls when the required properties are available and stable in your environment.
- Use galleries and forms supported by the current studio experience.
- Use classic controls only when a lesson explicitly calls for them or a modern control lacks a required capability.
- Do not replace a working control halfway through a lesson merely to match a screenshot.

## Common differences

| Purpose | Modern control | Classic control |
| --- | --- | --- |
| Read entered text | `txtTitle.Text` | `txtTitle.Text` |
| When `Text` updates | `TriggerOutput` (Keypress by default, Delayed in forms) | `DelayOutput` |
| Dropdown starting value | `Default` (renamed from `DefaultSelectedItems`) | `Default` |
| Combo box selection mode | `SelectMultiple` (true by default) | `SelectMultiple` |
| Set initial text | Often `Default` or a control-specific value property | `Default` |
| Clear an input | `Reset(txtTitle)` | `Reset(txtTitle)` |
| Handle a click | `OnSelect` | `OnSelect` |
| Show or hide | `Visible` | `Visible` |
| Enable or disable | `DisplayMode` when available | `DisplayMode` |

The exact property list is authoritative in your Power Apps Studio session. Select the control and inspect the property selector before changing a formula.

## Turning on modern controls

New apps: **Settings → Updates → New → Modern controls and themes**. Modern controls are generally available for most controls; the modern Dropdown is still in preview at the time of writing, and the modern Table control is deprecated (move to the Data grid before 1 June 2027). Check the Microsoft Learn page *Modern controls overview* before recording, because control status changes between releases.

## Locale differences

The repository writes formulas using:

- Commas between function arguments
- Semicolons between actions in behaviour formulas
- A dot as the decimal separator

Power Apps automatically uses separators appropriate to the authoring locale. In some locales, argument separators and action-chaining separators look different. Follow the suggestions shown by your formula bar rather than mechanically replacing punctuation.

## Naming convention

| Object | Prefix | Example |
| --- | --- | --- |
| Screen | `scr` | `scrHome` |
| Container | `con` | `conHomeBody` |
| Label/Text | `lbl` | `lblPageTitle` |
| Text input | `txt` | `txtRequestTitle` |
| Button | `btn` | `btnCreateRequest` |
| Dropdown | `drp` | `drpPriority` |
| Combo box | `cmb` | `cmbCategory` |
| Gallery | `gal` | `galRequests` |
| Form | `frm` | `frmRequest` |
| Icon | `ico` | `icoSearch` |
| Component | `cmp` | `cmpNavigation` |

Names should explain purpose, not appearance. Prefer `btnSubmitRequest` over `btnGreen`.
