# signet-contacts

Rust crate for the consumer half of the contacts-v2 wire format for Signet: building a pairing request, reading the ack, opening the vault envelope and parsing the projection. It is a port of a TypeScript reference. The reference's wire specification (`docs/WIRE.md`, v2, frozen) wins over this crate; where they disagree, this crate has the bug. It does no relay I/O and no storage: strings and events go in, parsed values come out. It has no pairing-request parser, projection builder, proposals, contact exchange, invites, cards, state, app invites or channel checks. Library code must not name any application or game.

**Needs:** Rust. No network, no storage, no money; it parses and builds contacts events, using the nostr crate for crypto.

## Build & Test

| Command | Purpose |
|---------|---------|
| `cargo test` | Run all tests (the only command the README documents; there is no CI workflow) |

Cargo fetches dependencies on first build. No lint or format command is documented. Rust edition 2024 is required (the code uses let-chains).

## Structure

```
src/
  lib.rs          crate root and re-exports of the most-used items
  constants.rs    event kinds, freshness/staleness limits, size caps, Capability
  pairing.rs      build_pairing_uri, web_carrier, Directory, PairingError
  ack.rs          parse_ack, decrypt_ack_event, ack_event_is_fresh
  code.rs         pairing_code, format_pairing_code
  envelope.rs     open_vault_envelope, open_vault_envelope_text
  projection.rs   parse_projection and its types
  sanitise.rs     sanitize_wire_text
  tags.rs         projection_tag, proposal_tag, ack_tag, scoped_contact_id
  guards.rs, coverage.rs
  tests.rs        asserts every case in the five vector files
  vectors/        five vector files copied byte for byte from the reference
tests/            no_game_names.rs, vectors_match_conformance.rs
```

## Conventions

- British English in prose and comments.
- The app id, name and callback are parameters; library code names no application. A name may appear only in test code (below `#[cfg(test)] mod tests`, and in `tests.rs`) and in `vectors/`.
- `nostr` is pinned exactly (`=0.44.8`) because its types appear in the API.
- Keep the crate consumer-only unless the scope is deliberately widened.

## Key Files

| File | Purpose |
|------|---------|
| `Cargo.toml` | Dependencies and edition 2024 |
| `src/vectors/*.json` | Frozen vectors: pairing, pairing-code, envelope, projection, sanitise |
| `src/tests.rs` | Vector-driven unit tests |
| `tests/vectors_match_conformance.rs` | Checks each vector file's SHA-256 against the conformance manifest |
| `tests/no_game_names.rs` | Fails if an application or game name appears in library code |
| `NOTICE` | Where the code and vectors came from |

## Common Pitfalls

- Do not edit `src/vectors/`. The files are byte-identical to the shared conformance copies and their hashes are asserted.
- Do not change a test's expected value to make it pass; the vectors define the wire.
- Do not add a name of an application or game to library code; `tests/no_game_names.rs` fails.
- Five further vector files and all `vectors/cases/` files are not yet exercised here; do not assume coverage of them.
