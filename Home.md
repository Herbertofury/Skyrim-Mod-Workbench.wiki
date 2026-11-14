# Skyrim Mod Workbench

Dedicated general Skyrim SE creation, diagnosis, repair and management tool project. Initial scope is read-only diagnostic analysis, not a completed editor or mod manager.

## Boundaries

Reuse maintained upstream tools rather than replace their parsers, VFS or deployment semantics. Coordinate management adapters with [Modhunter](https://github.com/Herbertofury/Modhunter). Keep private code, credentials, proprietary game assets and personal saves out of this repository.

## Research

[24-tool primary-source license and integration review](https://github.com/Herbertofury/Skyrim-Animation-Research/wiki/Skyrim-Tooling-and-Integration) covers Creation Kit, xEdit, Mutagen, LOOT, MO2, Vortex, Wrye Bash, BodySlide, PyNifly, SKSE, Pandora and repair tooling. Source review is not native compatibility evidence.

## Delivery gates

1. Strict read-only manifest validation and deterministic dependency diagnostics.
2. Supported upstream adapters, exact tool/runtime identities and isolated outputs.
3. Creation and repair plans with previews, backups and rollback; no silent game writes.
4. Representative author-owned fixtures, Windows/native game acceptance and measured comparison before adoption.

See repository README and tests for the actual implemented scope. No complete-backlog or in-game acceptance claim.