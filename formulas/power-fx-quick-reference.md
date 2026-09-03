# Power Fx Quick Reference

Use this only after completing the lesson that introduces each pattern.

| Need | Pattern |
| --- | --- |
| Global state | `Set(gblName, value)` |
| Screen state | `UpdateContext({ locName: value })` |
| Replace local table | `ClearCollect(colName, records)` |
| Find one record | `LookUp(Source, condition)` |
| Return matching table | `Filter(Source, condition)` |
| Create source record | `Patch(Source, Defaults(Source), changes)` |
| Update source record | `Patch(Source, sourceRecord, changes)` |
| Submit form | `SubmitForm(frmName)` |
| New form | `NewForm(frmName)` |
| Edit form | `EditForm(frmName)` |
| Discard form edits | `ResetForm(frmName)` |
| Handle error | `IfError(action; success, failure)` |
| Show feedback | `Notify(message, NotificationType.Information)` |
| Navigate | `Navigate(scrName, ScreenTransition.Fade)` |
| Local intermediate value | `With({ name: value }, expression)` |
| Blank-safe fallback | `Coalesce(value, fallback)` |
| Responsive condition | `App.Width < 768` |

## Naming reminders

- `gbl` — global variable
- `loc` — screen context
- `col` — collection
- `scr`, `con`, `lbl`, `txt`, `btn`, `drp`, `cmb`, `gal`, `frm`, `cmp` — controls

## Safety reminders

- Know the control property before pasting a formula.
- Inspect record shapes instead of guessing `.Value`, `.Email` or `.Id`.
- Test delegation with the data row limit set to 1.
- Capture the record returned by `Patch` when later logic needs server values.
- Keep durable multi-user data in a connected source, not a collection.
- Keep security in the source and environment, not in `Visible` formulas.
