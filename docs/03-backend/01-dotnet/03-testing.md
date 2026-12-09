# .NET testing guidance

## Unit tests

Test domain and application behavior without relying on network services or a real database. Cover important decisions and edge cases.

## Integration tests

Exercise meaningful boundaries such as HTTP routing, serialization, authentication, and persistence. Use isolated test resources and clean them up reliably.

## Test quality

- Name tests by behavior and expected result.
- Keep tests deterministic and independent.
- Assert observable outcomes rather than private implementation details.
- Add a regression test when fixing a defect where practical.
