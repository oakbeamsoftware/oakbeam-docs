# Angular documentation

This section is a starting point for Angular projects. Replace the examples with the Angular version and conventions used by each product.

## Topics

- [Suggested project layout](01-project-layout.md)
- [Component and template guidance](02-components-and-templates.md)

## Baseline

- Use standalone components for new application code unless a project has a documented reason to use NgModules.
- Keep view logic close to the component and move reusable business behavior into services.
- Prefer Angular signals or RxJS consistently within a feature; avoid mixing state patterns without a reason.
- Follow the Angular version's official upgrade and security guidance.
