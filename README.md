# Project Cobblestone

A clean-room Minecraft: Java Edition server written from scratch in Python 3.15. The goal is a server that an unmodified Java Edition 26.4 client (protocol 778) can join, growing era by era from a Beta-style Overworld toward all of 26.4.

**Status:** pre-alpha. Sprint 1 (21 December 2026 to 3 January 2027) is under way, aiming at the Milestone 1 server list ping. Work is tracked in the [issues](https://github.com/moscamj/project-cobblestone/issues) and [milestones](https://github.com/moscamj/project-cobblestone/milestones).

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.

## How this project works

- **Matt writes all the code.** Claude acts as engineering manager, spec writer, Python tutor and reviewer, and never writes project code. See [CLAUDE.md](CLAUDE.md).
- **Clean room.** Nothing here comes from Minecraft's code, decompiled or otherwise. Read [CLEAN_ROOM.md](CLEAN_ROOM.md) before contributing.
- **Every change cites its sources.** Pull requests carry a Sources line, and [docs/provenance.md](docs/provenance.md) maps each subsystem to the public docs and experiments behind it.

## Setup

Development happens in an Ubuntu VM; section 4 of the engineering handbook has the full commands. Steps 3 to 6 work once COB-001 has landed.

1. Install git, uv, Python 3.15 and OpenJDK 25 on Ubuntu 24.04 or newer.
2. Clone the repo: `git clone git@github.com:moscamj/project-cobblestone.git`
3. Install the dev tools into `.venv`: `uv sync`
4. Install the git hooks: `uv run pre-commit install`
5. Check everything passes: `uv run pytest`, `uv run ruff check`, `uv run pyright`
6. Check the entry point: `uv run cobblestone --version`
7. Generate the 26.4 vanilla data into `data/26.4/` with the COB-002 script. It stays out of git.
8. Connect a 26.4 client to the VM on port 25565. The vanilla reference server runs on 25566.

## Repository layout

| Path | What lives there |
| --- | --- |
| `CLEAN_ROOM.md` | The clean-room policy: allowed and forbidden sources, and the process |
| `CLAUDE.md` | The working agreement Claude follows in this repository |
| `docs/provenance.md` | Each subsystem and the public sources behind it |
| `docs/contamination.md` | The log of any accidental exposure to forbidden material |
| `docs/experiments/` | Black-box experiments against vanilla 26.4 |
| `.github/` | Pull request and issue templates |
| `src/cobblestone/`, `tests/` | The server and its tests, from COB-001 on |
| `data/` | Generated vanilla data; ignored and never committed |

## Planning

Tickets are GitHub issues titled `COB-NNN: Title`. The milestones M0 to M45 are the epics, and a GitHub Project board tracks each ticket from Backlog through Ready, In progress and In review to Done.

The project plan, engineering handbook and milestone checklist live in Matt's Claude workspace. They are private:

- [Project plan](https://claude.ai/artifact/FWBe1fZYcPAheFA4n2bUcT): charter, roadmap, sprints, risks
- [Engineering handbook](https://claude.ai/artifact/8Lz2uherhaQrSjPCSSfeXt): clean-room policy, architecture, tooling, quality, conventions
- [Checklist](https://claude.ai/artifact/ABUgxpJULfT6AwKADi9Z7t): every feature, by milestone, with the ticket that covers it

## License

Copyright 2026 moscamj. All rights reserved.

No license is granted to use, copy, modify or distribute this code. Because the repository is public, GitHub's Terms of Service let people view and fork it on GitHub; that grants no other rights.
