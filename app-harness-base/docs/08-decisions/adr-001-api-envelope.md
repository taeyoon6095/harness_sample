# ADR-001 API Response Envelope

## Status

Accepted

## Context

Frontend and backend need a predictable response shape for success and failure cases.

## Decision

Use a response envelope with `success` and either `data` or `error`.

## Consequences

- Client code can handle errors consistently.
- API responses are slightly more verbose.
- Documentation examples must include the envelope.
