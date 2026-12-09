# .NET API conventions

- Use resource-oriented routes and consistent naming.
- Validate input at the API boundary and return useful validation errors.
- Use the correct HTTP status codes and avoid returning internal exception details.
- Make asynchronous I/O methods asynchronous end to end.
- Pass a CancellationToken through request-driven operations.
- Keep secrets in the hosting environment or an approved secret store.
- Document breaking changes and keep OpenAPI output aligned with runtime behavior.
