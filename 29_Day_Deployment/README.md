# Day 29 — Solutions, Sharing and Deployment

**Estimated time:** 150 minutes

**Capstone milestone:** Release a controlled test version with every dependency and permission understood.

## Learning outcomes

- Distinguish save, publish and share
- Inventory app, flow, connection and SharePoint dependencies
- Choose a deployment approach appropriate to the environment
- Create release, support and rollback notes

## Deployment paths

### Microsoft 365 learning path

For a same-environment SharePoint learning deployment:

1. Save with final version notes.
2. Publish the tested version.
3. Share the app with an approved security group where possible.
4. Grant matching SharePoint list permissions.
5. Ensure flow connections and run-only access are configured.
6. Test as a non-owner.

### Solution-aware enterprise path

Where an environment with Dataverse and formal ALM is available, place the canvas app and flow in a solution and use connection references and environment variables where supported. Export/import through the organisation’s approved pipeline. Do not claim a canvas-only package is complete ALM for an app with flow and connection dependencies.

## Release checklist

- App owner and backup owner
- Audience/security group
- SharePoint site and list permissions
- Flow owner, connections and run-only users
- Environment-specific URLs/settings
- Support contact and known limitations
- Test results and release decision
- Previous published version or rollback method

Power Apps creates saved versions, but users run the published version. Sharing gives app access; it does not replace data-source permissions.

## Verification

Use an approved non-owner account. Launch from the shared link, complete requester and role-appropriate journeys, and verify that an unauthorised identity is blocked by the data source as designed.

## Exercises

- **Level 1 — Follow:** Publish and share to a test audience.
- **Level 2 — Modify:** Complete a dependency inventory.
- **Level 3 — Build:** Write release and rollback notes for another administrator to execute.

## Completion checklist

- [ ] Tested version is published
- [ ] App and data permissions align
- [ ] Flow ownership and connections are healthy
- [ ] Non-owner test passed
- [ ] Rollback and support notes exist

## Knowledge check

1. Do saved changes reach users automatically? 2. Does app sharing grant list permission? 3. Why use connection references in formal ALM?

<details><summary>Suggested answers</summary>

1. No, the version must be published. 2. No. 3. They separate solution components from environment-specific connections.

</details>

## Next

Day 30 proves the complete business outcome and records the learner’s portfolio story.

## Official references

- [Share a canvas app](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/share-app)
- [Canvas app source and ALM guidance](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/power-apps-yaml)
