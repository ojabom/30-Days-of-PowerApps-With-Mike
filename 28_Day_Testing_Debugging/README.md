# Day 28 — Testing and Debugging

**Estimated time:** 150 minutes

**Capstone milestone:** Verify happy paths, failures, roles and layouts with repeatable evidence.

## Learning outcomes

- Use App checker, Accessibility checker and Monitor
- Automate key journeys with Playwright, the supported replacement for Test Studio
- Record defects with reproduction and expected behaviour
- Execute a role-and-device test matrix

## Guided quality pass

### Static checks

Run App checker and Accessibility checker. Resolve errors first, then warnings. Document any accepted limitation and its impact.

### Monitor journey

Run Live Monitor while performing launch, filter, open, edit, attach, submit, approve/reject and refresh. Investigate errors and unexpected data calls.

### Automated tests with Playwright

> **Test Studio is being retired (Message center MC1582700).** From 5 February 2027 you can't create or edit Test Studio tests, from 5 March 2027 they stop running, and on 2 April 2027 Test Studio is removed. Power Apps Test Engine was deprecated in April 2026. Microsoft's recommended path is the **Power Platform Playwright samples**. If you already have Test Studio tests, export them before February 2027 and rebuild them in Playwright.

1. Install Node.js LTS and VS Code, then clone the Power Platform Playwright samples repository linked in the references below.
2. Follow its README to sign in with a **test account** (never your admin account) and point it at the published app URL in your recording environment.
3. Give each control you test a stable name. Playwright finds canvas controls by name, for example `canvasFrame.locator('[data-control-name="btnSubmitRequest"]')`, so the `txt`/`btn`/`gal` naming convention from Day 3 pays off here.
4. Write one test per journey:

1. App launches to a usable screen.
2. Blank request cannot submit.
3. Valid request saves once.
4. Saved reference appears.
5. Search and clear filters work.
6. Requester cannot see approval action.
7. Approver can decide an eligible request.
8. Repeated submit does not duplicate.

Run the suite before every publish. Use test data that can be recreated. Do not point automation at production.

### Manual matrix

| Role | 375px | 768px | 1440px |
| --- | ---: | ---: | ---: |
| Requester | Test | Test | Test |
| Approver | Test | Test | Test |
| Administrator | Test | Test | Test |
| No access | Test | Test | Test |

Record every defect with steps, expected result, actual result, severity and evidence. Retest fixed defects.

## Exercises

- **Level 1 — Follow:** Resolve all App checker errors.
- **Level 2 — Modify:** Automate the blank and valid submission tests in Playwright.
- **Level 3 — Build:** Execute the full matrix and publish a release recommendation.

## Completion checklist

- [ ] Static and accessibility checks ran
- [ ] Monitor journey is clean or limitations documented
- [ ] Core regression tests pass
- [ ] Role/device matrix is complete
- [ ] Fixed defects were retested

## Knowledge check

1. Why test failures deliberately? 2. What belongs in a defect? 3. Can automated tests replace all manual responsive checks?

<details><summary>Suggested answers</summary>

1. Real systems fail outside the happy path. 2. Reproduction, expectation, actual result, severity and evidence. 3. No.

</details>

## Next

Day 29 packages, shares and deploys the tested solution.

## Official references

- [Test Studio (retiring in 2027)](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/test-studio)
- [Power Platform Playwright samples (Microsoft Learn)](https://learn.microsoft.com/power-platform/developer/playwright-samples/overview)
- [Test canvas apps with Playwright](https://learn.microsoft.com/power-platform/developer/playwright-samples/canvas-application)
- [Power Platform Playwright samples repository](https://github.com/microsoft/power-platform-playwright-samples)
- [Monitor for canvas apps](https://learn.microsoft.com/en-us/power-apps/maker/monitor-canvasapps)
- [Accessibility checker](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/accessibility-checker)
