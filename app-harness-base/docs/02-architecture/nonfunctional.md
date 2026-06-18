# Nonfunctional Requirements

## Performance

- Main screen should feel responsive for the expected V1 data size.
- User actions should complete without noticeable delay when running locally.

## Reliability

- Failed actions should not corrupt stored data.
- User should be able to recover from validation errors.

## Observability

- During development, errors should be visible in the browser console or logs.
- QA reports should record what was actually verified.

## Security

- Do not expose secrets in client code.
- Do not render untrusted input as raw HTML.

## Maintainability

- App behavior should be documented in requirements, screen map, and QA strategy.
- Changes to storage shape should update `docs/04-data/*`.
