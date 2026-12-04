# Aether Nexus SkyGen v0.10.161 — STABLE

## Owner acceptance
- Approval date: December 4, 2026.
- Owner report: “Everything works as intended.”
- Status: owner-approved stable development baseline.
- Previous approved baseline: v0.10.148, retained for rollback.
- Original package name: `Aether_Nexus_SkyGen_v0.10.161_Consolidated_Security_Test.mcaddon`.
- Size: 31,455,378 bytes.
- SHA-256: `04125ff111ec9d610dd14610bd99f93776989ba296c96af966ae5bb23a80fcf9`.
- Both pack manifests identify version 0.10.161; original candidate naming and bytes are preserved.
- Installer and matching source archive are published as GitHub release assets.

## Changelog since v0.10.148
- v0.10.149–150: maintenance and unified Aether scoreboard/gear branding, retaining compatibility identifiers.
- v0.10.151–153: economy integrity, quoted generator pricing, transaction recovery, trade and shop safeguards, generator and resource pricing analysis.
- v0.10.154–155: repeat-opponent reward safeguards, rank-based minigame rewards, economy balancing, sell-only resources, lower Auto Miner entry price, admin economy snapshot.
- v0.10.156–157: anti-duplication interaction and placement mitigations, admin protection modes, persistent diagnostics and bounded piston monitoring.
- v0.10.158–159: suspicious sales alerts, Claim Box and Marketplace recovery hardening.
- v0.10.160: bounded log-write retries and Sell-All scheduler reliability.
- v0.10.161: yielding, single-flight gear lore refresh at 40-tick intervals; avoids unchanged inventory writes.

## Validation
Final candidate audit reported 98 JavaScript syntax checks, 243 JSON checks, 187 relative script import checks and 54 source-level/mock regression tests (582 total). Earlier suites were not all rerun. At publication, the local installer SHA-256 was independently matched to the audit and the outer and both nested ZIP archives passed CRC checks; 477 behavior-pack and 725 resource-pack files (1,202 total). Owner acceptance is reported separately from automated validation. Detailed individual live test results and measured multiplayer TPS were not supplied.

## Known limitations
Native Bedrock inventory transfers cannot be fully controlled through the add-on. Anti-duplication mitigations are not proof that all duplication variants are eliminated. Active protection restricts direct dropper access and some machinery configurations. Stationary normal hoppers are intended to remain available. Economy alerts are advisory, not proof of cheating. Alternative villager trading routes and measured multiplayer performance remain incompletely characterized.

## Installation and rollback
Back up the world before replacing packs. Use the exact approved package identified by the checksum, activate both matching packs, and verify behavior in a disposable copy before live Realm migration. Preserve v0.10.148 for rollback; do not assume downgrading an already migrated world is safe without restoring a corresponding backup.

[Checksum](../../releases/SHA256SUMS_v0.10.161.txt) · [Previous stable release record](Aether_Nexus_SkyGen_v0.10.148_STABLE.md)

## Matching source archive prepared
The full source ZIP `Aether_Nexus_SkyGen_v0.10.161_Source.zip` (31,714,972 bytes) has been generated from the exact approved installer. All 1,202 files were individually compared by SHA-256 against the two embedded packs, with matching file paths and bytes. The ZIP passed CRC validation. Its SHA-256 is `73a6819cc6e274e9ddc3b275bc2db36f0821512c9f5a66056e908846d94df818`.

Both binary artifacts were published on December 4, 2026. GitHub reports SHA-256 digests matching both recorded files.

[Official stable release](https://github.com/Smoke-bit-os/SkyGen-Core/releases/tag/v0.10.161) · [Download MCADDON](https://github.com/Smoke-bit-os/SkyGen-Core/releases/download/v0.10.161/Aether_Nexus_SkyGen_v0.10.161_Consolidated_Security_Test.mcaddon) · [Download matching source ZIP](https://github.com/Smoke-bit-os/SkyGen-Core/releases/download/v0.10.161/Aether_Nexus_SkyGen_v0.10.161_Source.zip)
