# Aether Nexus SkyGen v0.10.148 — STABLE

**Approved by project owner on December 2, 2026.** The owner reported “Everything works as it should” after receiving the v0.10.148 Chronicle Floor Height Hotfix. This supersedes v0.10.147 as the development baseline. The owner's report is gameplay confirmation, not an independently observed exhaustive test or Realm performance certification.

## Frozen package identity

- Filename: `Aether_Nexus_SkyGen_v0.10.148_Chronicle_Floor_Height_Hotfix.mcaddon`
- Size: 31,440,340 bytes
- SHA-256: `1c868f27f9ea1b7cc6215c64af374f2b8d1fe3652d7d5d80b5489d2797bbbe63`
- Both pack manifest versions: 0.10.148
- Behavior pack entries: 469
- Resource pack entries: 724

The original package was inspected and its SHA-256 and outer/nested ZIP integrity independently verified when preparing this record. The original binary has not been rebuilt or renamed.

## Changes and retained functionality

The floor-height fix derives full-block support height from grid coordinates and checks actual support when the airborne flag is unreliable; slab heights use permutation states. It addresses the reported erroneous “Stand on the floor, not in the air. Feet Y: 1.00.” rejection. The placement radius, removal, reward, animation and narration logic are unchanged relative to v0.10.147. Prior Chronicle, themed menu, audio, animation and district slime fixes carry forward.

## Verification record

The original audit records 20 passing mocked Bedrock API placement checks, changed JavaScript syntax validation, manifest checks and outer/nested ZIP CRC validation. It lists four changed entries relative to v0.10.147 (behavior manifest, chronicle_runtime.js, release_config.js, resource manifest), 1,189 unchanged entries and zero removals. Mock results alone do not establish live engine behavior; the later owner report is the basis for stable designation. Unknown or nonflat blocks may still be rejected.

## Repository availability

This commit records the approved stable baseline and checksum; the binary .mcaddon and complete source ZIP are not yet hosted in this repository. Existing published downloads and historical source snapshot remain unchanged.

Future changes must be made in a separate working copy and must not overwrite the approved baseline.
