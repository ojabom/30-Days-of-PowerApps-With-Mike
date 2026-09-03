# App Packages and Checkpoints

This folder is reserved for tested application artifacts.

## Planned contents

```text
app/
├── starter/              Blank challenge starter
├── week-1-checkpoint/    App shell and local interactions
├── week-2-checkpoint/    Connected data experience
├── week-3-checkpoint/    Complete multi-role business app
└── completed/            Final tested capstone
```

## Packaging rules

- Prefer a solution package when the lesson requires app, flow, connection-reference or environment-variable dependencies.
- An `.msapp` copy may be supplied for simple canvas-only learning checkpoints.
- Keep exported packages free of credentials and real organisational data.
- Record the Power Apps authoring version used for validation.
- Include import instructions and known limitations beside every package.
- Do not treat generated `.pa.yaml` files as universally editable source outside the supported Power Platform Git Integration workflow.

No binary app package is included in the foundation release because Days 1–3 intentionally teach learners to build the shell themselves.
