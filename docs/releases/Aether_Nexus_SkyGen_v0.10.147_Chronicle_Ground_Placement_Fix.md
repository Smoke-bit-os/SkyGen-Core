# Aether Nexus SkyGen v0.10.147 — Chronicle Ground Placement Fix

**Status:** Development test build; not certified for live Realm deployment.

## Changes
- Replaces the teleport-oriented ground validator with a dedicated compact Chronicle stand validator.
- Supports full blocks, slabs and supported carpet surfaces in mocked placement tests.
- Preserves placement height; provides more specific obstruction and dimension messages.
- Adds loaded orphan-book discovery and placement recovery, while protecting unloaded saved placements.
- Retains the existing 24-block horizontal spawn-anchor placement limit.
- Carries forward the compact Chronicle, narration hotfix, animation correction, original themed menus, one-time 50,000 Credits reward and district slime protection.

## Audit
The local v0.10.147 audit reports 20 passing mocked Bedrock API checks: full floor, two-cell overhead, lower slab, upper slab, carpet, near-integer Y, grounded Creative player, flying rejection, void rejection, water rejection, blocked stand rejection, wrong dimension, unloaded rejection, stair rejection, place/remove/place, orphan repair, orphan removal, missing record replacement, unloaded record preservation and duplicate prevention.

The audit reports four modified entries (BP manifest, Chronicle runtime, release configuration and RP manifest), 1,189 unchanged entries and no removals relative to v0.10.146. Changed JavaScript syntax passed. Both manifests and all nested ZIP archives were validated. In the local package, both manifests independently identify version 0.10.147; the behavior pack contains 469 entries and the resource pack 724.

**Limitations:** Mock checks do not establish actual Bedrock raycast behavior, visual fit, camera clearance, Xbox audio or Realm behavior. Test in a clean world before live deployment.

## Package identity
- Filename: `Aether_Nexus_SkyGen_v0.10.147_Chronicle_Ground_Placement_Fix.mcaddon`
- Size: 31,665,964 bytes
- SHA-256: `11aeb530d9b00530cc422f81073bdcfaf26ee329a7cbd9a2b78dde01cf9bbc61`

The package and complete source archive are not yet hosted in this repository. This release record documents the locally available build and is not a GitHub binary release. Existing published stable and test artifacts are untouched.

## Test procedure
Import both packs from the matching add-on in a clean test world. Use Admin Axe → Chronicle Management → Place at my feet. Verify floor placement, removal/replacement, reading distance, opening direction, narration and reward behavior before approving a stable release.
