# Experiments

When the docs don't settle a behaviour, we test vanilla 26.4 as a black box and record what we see. For undocumented behaviour, an experiment is the only source the clean-room policy accepts.

## Running one

- **Setup:** the vanilla server on port 25566 in offline mode, a fresh world with a fixed seed, and a 26.4 client. From M2 on, the logging proxy captures the packets.
- **Record observations, not guesses about internals.** Write what the client showed, what the proxy logged and what you measured.
- **Make it repeatable.** List every command, game rule and setting, so anyone can run it again and get the same result.

## Recording it

1. Copy [TEMPLATE.md](TEMPLATE.md) to `EXP-NNN-short-name.md`, numbering in order: `EXP-001-keep-alive-timeout.md`.
2. Fill it in and link it from the ticket.
3. Cite the experiment ID in the pull request's Sources line and in `docs/provenance.md`.

## Index

| ID | Question | Ticket | Result |
| --- | --- | --- | --- |

No experiments yet.
