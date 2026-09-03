# Day 30 — Final Challenge and Demonstration

**Estimated time:** 180 minutes

**Capstone milestone:** Demonstrate a complete business outcome and explain the engineering decisions behind it.

## Final mission

Complete Workplace Service Desk without step-by-step instructions. A requester must submit and track a request, an approver must make a controlled decision and an administrator must understand configuration and activity.

## Required demonstration

1. State the original business problem in 20 seconds.
2. Launch as a requester and show responsive navigation.
3. Show true empty or no-results behaviour.
4. Create an invalid request and explain the correction.
5. Submit a valid request with an attachment.
6. Show its server-generated reference and timeline.
7. Review and decide it as an approver.
8. Show updated requester status and notification.
9. Show the administrator configuration boundary.
10. Explain one delegation, security and recovery decision.

## Evidence pack

- Problem statement and intended users
- Data model and permission matrix
- Desktop and mobile screenshots
- Requester, approver and administrator journey results
- Loading, empty, filtered, validation, error, offline and no-access states
- Delegation and performance notes
- App/Accessibility checker evidence
- Regression and manual test results
- Dependency and deployment checklist
- Three-to-five-minute demonstration recording or live script

## Assessment rubric

Score each area from 0–4: 0 missing, 1 unsafe/incomplete, 2 functional, 3 strong, 4 production-conscious.

| Area | Evidence |
| --- | --- |
| Business fit | Solves the stated tracking problem |
| Usability | State and next actions are clear |
| Data | Relationships and history are maintainable |
| Formula quality | Formulas are readable and safe |
| Delegation | Large-data behaviour is tested/documented |
| Responsiveness | Core journeys work narrow and wide |
| Reliability | Validation, failures and retries are handled |
| Accessibility | Meaning, labels, focus and contrast are reviewed |
| Security | UI roles and source permissions are distinct |
| Operations | Owners, dependencies, release and support are documented |

Maximum score: 40. A suggested completion threshold is 28 with no zero in Security, Reliability or Data.

## Go/no-go check

Do not demonstrate as “production-ready” if critical tests fail, permissions are unverified, duplicate approvals are possible or delegation can omit records. Demonstrate honestly as a learning release and name the blockers.

## Reflection

Write:

1. The most important mistake you corrected
2. One design decision you can defend
3. One limitation you would address next
4. The next app you are prepared to build
5. A short portfolio description using problem, approach and result

## Exercises

### Level 1 — Follow

Run the required demonstration once without an audience. Time it, record every failed step and fix any issue that blocks the core requester-to-approval story.

### Level 2 — Modify

Shorten the demonstration to five minutes while preserving the business problem, one complete journey and one meaningful engineering decision. Remove clicks that do not add evidence.

### Level 3 — Build

Give the demonstration to another person. Ask them to score the rubric independently, identify one confusing moment and name the strongest production-readiness decision. Record the feedback and your response in the evidence pack.

## Completion checklist

- [ ] Every required journey works
- [ ] Evidence pack is complete
- [ ] Rubric is scored honestly
- [ ] Critical gaps are resolved or declared
- [ ] Final version is saved and published to the approved test audience
- [ ] Demonstration was delivered

## Knowledge check

1. Why should a failed critical test prevent a production-ready claim?
2. What makes evidence stronger than saying that a feature “works on my machine”?
3. Why does the rubric require separate evidence for interface roles and data-source permissions?

<details>
<summary>Suggested answers</summary>

1. A critical failure means an essential journey, security boundary or recovery path is not dependable; the release status should describe that risk honestly.
2. Reproducible steps, expected and actual results, environment details and screenshots or logs let someone else verify the claim.
3. Hiding an action in the app improves usability but does not secure the underlying data; SharePoint permissions must independently enforce access.

</details>

## Congratulations

You have completed 30 Days of Power Apps when you can build the app, explain why it works, prove how it was tested and identify its limitations honestly. The goal was never to memorise controls. It was to become a maker who can turn a business process into a responsible application.

## Continue learning

- Replace SharePoint with Dataverse and compare security, relationships and delegation.
- Add a model-driven administration experience.
- Package the solution through a formal ALM pipeline.
- Mentor another learner through the challenge.
