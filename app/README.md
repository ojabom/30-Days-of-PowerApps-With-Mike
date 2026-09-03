# App Packages and Checkpoints

The version 1.0 course is intentionally build-from-scratch: each learner creates the Workplace Service Desk app in their own approved environment by following the daily lessons. No binary app or flow export is required to complete the course.

Future sanitised checkpoint packages may use this structure:

```text
app/
├── starter/              Blank challenge starter
├── week-1-checkpoint/    App shell and local interactions
├── week-2-checkpoint/    Connected data experience
├── week-3-checkpoint/    Complete multi-role business app
└── completed/            Final tested capstone
```

## Packaging rules

- Prefer a solution package when a lesson requires an app, flow, connection reference or environment variable.
- An `.msapp` copy may be supplied for a simple canvas-only checkpoint.
- Keep exported packages free of credentials and real organisational data.
- Record the Power Apps authoring version used for validation.
- Include import instructions and known limitations beside every package.
- Do not treat generated `.pa.yaml` files as universally editable source outside the supported Power Platform Git Integration workflow.

Until companion packages are published, use the completed daily lessons, the [SharePoint schema](../docs/sharepoint-schema.md) and the [sample data](../assets/sample-data/README.md) as the reproducible source of truth.
