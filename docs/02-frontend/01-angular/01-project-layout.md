# Suggested Angular project layout

    src/
      app/
        core/                 # app-wide services and infrastructure
        shared/               # reusable UI and utility code
        features/
          orders/
            data-access/      # API clients and feature data
            pages/
            ui/
            orders.routes.ts
        app.config.ts
        app.routes.ts

## Guidance

- Keep feature-specific code inside its feature folder.
- Put cross-feature UI in shared; avoid turning it into a miscellaneous dumping ground.
- Keep core limited to app-wide concerns such as authentication and telemetry.
- Add a folder only when it makes related code easier to understand.
