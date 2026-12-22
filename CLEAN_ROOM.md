# Clean-room policy

Cobblestone is built from public documentation, Mojang's published data and black-box observation, never from Minecraft's code. Read this before contributing.

The model comes from [TrueCraft](https://github.com/ddevault/TrueCraft), a clean-room server and client for beta 1.7.3. It split contributors into clean developers, who never read Minecraft source, and documentation writers, who described behaviour in plain English and never shared code ([guidelines](https://github.com/SirCmpwn/TrueCraft/wiki/Reverse-engineering-guidelines)).

## Roles

| Role | Rules |
| --- | --- |
| Matt, implementer | Never reads Minecraft code, decompiled or not. Writes all code from specs, public docs and experiments. |
| Claude, spec writer | Writes specs in plain English, byte layouts and equations, never code. Cites a public source for every behaviour, or labels it a hypothesis to test. |

Claude's training data may include decompiled Minecraft code and projects derived from it, and Claude cannot tell which facts came from where. Requiring a public citation or a reproducible experiment for every behaviour keeps the evidence chain outside Claude.

## Allowed sources

| Source | What it gives us |
| --- | --- |
| [minecraft.wiki](https://minecraft.wiki/w/Java_Edition_protocol) protocol pages and game articles | Packet layouts, data types, mechanics, formulas, timings |
| Output of the official data generator, and the vanilla data pack | IDs, registries, block states, recipes, loot tables, worldgen JSON; read as data, never committed |
| Black-box observation | Playing vanilla 26.4, the F3 screen, logging-proxy captures, experiments against the vanilla server |
| Mojang's public changelogs and articles | What changed in each version |
| Public specifications | The documented `java.util.Random` algorithm, xoroshiro, zlib, AES, RSA, UTF-8 |
| TrueCraft's source (MIT, declared clean-room) | Architecture ideas only; it implements beta 1.7.3 behaviour |

## Forbidden sources

- Decompiled or deobfuscated Minecraft code in any form. Since 26.1 the jar ships unobfuscated, so never open it in an IDE, decompiler, archive viewer or class browser.
- Mapping files: Mojang mappings, Yarn, MCP, Parchment.
- Mod loader and server-fork source that contains or patches Mojang code: Fabric, Forge and NeoForge workspaces, Bukkit, Spigot, Paper.
- Other servers that do not declare a clean-room process, such as Pumpkin, FerrumC, Minestom and PicoLimbo. Their READMEs and docs are fine; their code is not.
- Tutorials, forum posts and issue threads that quote vanilla internals.
- Vanilla crash reports beyond the error message line.

## Process

1. Every ticket lists its sources: wiki pages, data generator reports or experiment IDs.
2. A behaviour with no public source becomes an experiment. Matt tests it against the vanilla server and records it in [docs/experiments/](docs/experiments/README.md).
3. Every pull request repeats the Sources line, and review checks it.
4. [docs/provenance.md](docs/provenance.md) maps each subsystem to its sources, including the wiki revision a spec was written from.
5. Where docs and experiments leave a choice open, we choose and record it. Matching observable behaviour matters; matching internals does not.

## If you see something you shouldn't

1. Stop reading.
2. Add an entry to [docs/contamination.md](docs/contamination.md) the same day: the date, what was seen, and the area it touches.
3. Claude rewrites that area's spec from public sources only, and Matt implements from the new spec.
4. The entry is closed with a link to the pull request that resolved it.

An entry is not a failure. An unrecorded exposure is.
