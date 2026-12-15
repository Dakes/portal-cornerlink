# Changelog

## Unreleased

### Minecraft 26.4

- Updated to Minecraft 26.4: NeoForm `26.4-1`, Fabric API `0.169.4+26.4`, NeoForge
  `26.4.0.34-beta` (26.4 is beta-only upstream so far). Build tooling: Loom 1.19.7 (1.17.19
  fails to set up 26.4 with `NumberFormatException: For input string: "3-mojang"`), which in
  turn needs Gradle 9.9.3.
- **The jars now target Minecraft 26.4.x only** (`~26.4` on Fabric, `[26.4,26.5)` on
  NeoForge) instead of all of 26.x. 26.4 changed `PoiTypes.NETHER_PORTAL` from a
  `ResourceKey<PoiType>` to a `Holder<PoiType>`. The source compiles against both, but a 26.x
  jar is bound to the exact field type, so a jar built for one side fails on the other.
  Use the 26.3 build on 26.1 - 26.3.
- Fabric now requires Fabric Loader 0.20.1 or newer. Fabric API for 26.4 needs 0.20.0 or
  newer anyway.
- No source changes.
- Verified on real (non-dev) servers with the built jars: Fabric 26.4, NeoForge
  26.4.0.34-beta and Fabric 26.4.1-rc-3. On each, an arrow through a portal with white corners
  exits the matching portal 12 blocks out instead of the nearer decoy, and the same rig with
  the corners removed falls back to vanilla. A portal's chunk ticket re-loads a force-unloaded
  destination, and a minecart rides through to the matching portal. Negative checks: the 26.3
  jar boots on 26.4 but crashes the server on the first linked portal (`NoSuchFieldError:
  PoiTypes ... ResourceKey NETHER_PORTAL`), and the 26.4 jar is refused at startup on 26.3
  ("requires any version between 26.4 (inclusive) and 26.5- (exclusive)").

### Minecraft 26.3

- Updated to Minecraft 26.3: NeoForm `26.3-1`, Fabric API `0.161.0+26.3`, NeoForge
  `26.3.0.7-beta` (26.3 is beta-only upstream so far). ModDevGradle moved to 2.0.147 - the
  older NeoFormRuntime's Vineflower step runs out of memory decompiling the 26.3 jar.
- No source changes were needed: the vanilla portal APIs the mixin binds to are unchanged in
  26.3. Verified in game on a headless 26.3 Fabric dev server - a pig entering a portal with
  matching glazed terracotta corners reached the matching destination portal 12 blocks away
  rather than the nearer unmarked one, and the same rig without corners fell through to
  vanilla.

## 1.1.0

### Added

- NeoForge support. The mod now ships for both Fabric and NeoForge from a shared codebase.

## 1.0.1

### Performance

- Portal frames are now resolved once per portal instead of once per portal block. Large portals
  previously triggered a separate frame search for every block they contained.
- The matched portal's frame is reused instead of being recomputed, and candidates are scored once
  and picked in a single pass instead of being fully sorted.

### Other

- Updated to Minecraft 26.x. Now requires Java 25.
