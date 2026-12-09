# Suggested .NET solution structure

    src/
      Company.Product.Api/             # HTTP endpoints, middleware, composition
      Company.Product.Application/     # use cases and application contracts
      Company.Product.Domain/          # domain rules and types
      Company.Product.Infrastructure/  # database and external integrations
    tests/
      Company.Product.UnitTests/
      Company.Product.IntegrationTests/

## Guidance

- Start with fewer projects when the domain is small; introduce boundaries when they help enforce ownership and dependencies.
- Keep domain rules independent of web and database frameworks.
- Keep infrastructure implementations behind application-facing interfaces where that boundary adds value.
- Avoid moving code into a layer merely to satisfy a diagram.
