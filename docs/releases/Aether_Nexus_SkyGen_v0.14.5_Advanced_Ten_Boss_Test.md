# Aether Nexus SkyGen v0.14.5 — Advanced Ten-Boss Test

**Status:** Test candidate; initial owner gameplay feedback is positive ("So far, it’s all good"). Full native gameplay approval is pending. The approved v0.10.161 stable release remains unchanged.

## Highlights
- Ten redesigned bosses: Forgotten Titan, Venomfang Queen, Inferno Overlord, Thunder Colossus, Frostbound Leviathan, Abyssal Kraken, Hollow King, Chronos the Eternal, Aether Sovereign and Nexus Devourer.
- Adaptive player-position awareness, faster pursuit and turns, defensive repositioning, warned tactical attacks, attack chains, breakable guards and vulnerability windows.
- Enraged special attacks, including Venomfang Queen’s temporary immobilizing web cast.
- Updated difficulty and rewards, native health bars, grounded-boss and arena-mob damage safeguards.
- Ten original synthesized battle themes and personal music/effects volume controls.
- v0.14.5 removes a stray Paint.NET file, updates English pack names, adds 140 boss-name translations across seven locales, synchronizes numeric manifest versions and corrects both manifest display names. UUIDs remain unchanged. Horse armor and gameplay code were not changed.

## Verification
The preceding v0.14.4 checkpoint passed 43 mock regression scripts with 392,464 assertions. The corrected v0.14.5 installer contains 2,193 game files; all 926 JSON files parse and both nested pack archives pass ZIP integrity checks. The exact matching source ZIP is extracted from that installer. In-game testing remains required. The Admin Axe release diagnostic may still display 0.14.4 because scripts were intentionally preserved.

77 of 315 newly authored animation clips are connected as of the combined combat test; remaining clips, physical traveling projectiles, persistent hazards and the fourth combat phase are not complete.

## Distribution
The release binaries are prepared locally but not yet uploaded to GitHub. Do not treat this record as a published downloadable release. Upload the corrected installer and matching source ZIP as a prerelease under tag `v0.14.5`. Verify against [SHA-256 checksums](../../releases/SHA256SUMS_v0.14.5.txt). Use a disposable Bedrock test world, activate both packs, and preserve the stable baseline and live Realm.

Files:
- `Aether_Nexus_SkyGen_v0.14.5_Display_Name_Fix.mcaddon`
- `Aether_Nexus_SkyGen_v0.14.5_Source.zip`
