# Components and templates

## Components

- Give each component one clear UI responsibility.
- Prefer inputs and outputs for component boundaries; use shared state services when state truly spans features.
- Keep components small enough that their template and behavior can be reviewed together.
- Use OnPush change detection where compatible with the feature's state model.

## Templates

- Use the built-in control flow supported by the project's Angular version.
- Track repeated items with a stable identifier.
- Keep complex transformations out of templates; compute them in TypeScript or a dedicated pipe.
- Provide accessible labels, keyboard behavior, and visible focus states.
