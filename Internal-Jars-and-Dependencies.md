# Internal Jars and Dependencies

This page breaks down exactly what ships **inside** the LSO jar, what must be installed **alongside** it, and what is **optional**. It is generated from `build.gradle` on the [`lso-fabric-1-20-1`](https://github.com/Atlasroar/LegendarySurvivalOverhaul/blob/lso-fabric-1-20-1/build.gradle) branch — treat that file as the source of truth and this page as a guided reading of it.

## How to read `build.gradle`'s dependency block

```groovy
dependencies {
    minecraft "com.mojang:minecraft:${minecraft_version}"
    mappings loom.officialMojangMappings()

    modImplementation "net.fabricmc:fabric-loader:${loader_version}"
    modImplementation "net.fabricmc.fabric-api:fabric-api:${fabric_version}"
    modImplementation "dev.emi:trinkets:${trinkets_version}"
    // Fzzy Config's license forbids jar-in-jar, so it (and Fabric Language Kotlin) must be installed separately.
    modImplementation "me.fzzyhmstrs:fzzy_config:${fzzy_config_version}"
    modImplementation "net.fabricmc:fabric-language-kotlin:${fabric_kotlin_version}"
    modLocalRuntime "com.terraformersmc:modmenu:${modmenu_version}"
    modImplementation "dev.onyxstudios.cardinal-components-api:cardinal-components-base:${cardinal_components_version}"
    modImplementation "dev.onyxstudios.cardinal-components-api:cardinal-components-entity:${cardinal_components_version}"
    include "dev.onyxstudios.cardinal-components-api:cardinal-components-base:${cardinal_components_version}"
    include "dev.onyxstudios.cardinal-components-api:cardinal-components-entity:${cardinal_components_version}"
    modCompileOnly("curse.maven:serene-seasons-291874:6398228") { transitive = false }
    modCompileOnly("curse.maven:glitchcore-955399:5787838") { transitive = false }
    // GlitchCore's config classes (used by the Serene Seasons integration) extend night-config types; GlitchCore bundles it at runtime.
    compileOnly "com.electronwill.night-config:core:3.6.7"
}
```

Loom's `include(...)` is Fabric's jar-in-jar mechanism: Loom embeds that dependency's jar inside LSO's own output jar and Fabric Loader extracts/loads it at runtime automatically, so the player never installs it themselves. `modImplementation` without `include(...)` means the mod is compiled/run against, but **not** embedded — the player must obtain that jar separately. `modCompileOnly`/`compileOnly` means the dependency is visible only at compile time (for calling its API in optional-integration classes); it is never bundled and never required at runtime unless the player already has it installed for its own sake.

## Bundled (jar-in-jar — no separate download needed)

| Artifact | Version key | Why it's bundled |
| --- | --- | --- |
| `cardinal-components-base` | `cardinal_components_version` | Backing store for `PlayerSurvivalComponents.PLAYER_SURVIVAL` (temperature/wetness/thirst/health/body-damage persistence). Small, compatible license, safe to embed. |
| `cardinal-components-entity` | `cardinal_components_version` | Entity-attachment module of the same API; required alongside `-base` for the player component to attach to `Player` entities. |

Both were introduced with the original Fabric port foundation — [#1 "Start Fabric 1.20.1 port foundation"](https://github.com/Atlasroar/LegendarySurvivalOverhaul/pull/1) — as the Fabric replacement for Forge's `IPlayerCapability` attachment, and expanded with the full survival/health/Trinkets port in [#7 "Port effect interception, health handling, and Trinkets support"](https://github.com/Atlasroar/LegendarySurvivalOverhaul/pull/7).

## Required, separate downloads (`modImplementation`, not `include`d)

| Artifact | Why it is **not** jar-in-jar'd |
| --- | --- |
| Fabric API | Always assumed already present by essentially every Fabric mod; embedding it would duplicate a dependency the player already has and can cause classloading conflicts with other mods' copies. |
| Trinkets | A real gameplay API other mods also implement against; embedding a private copy would fragment the ecosystem's shared Trinkets registry. |
| Fzzy Config | **License-forbidden.** Fzzy Config's distribution terms explicitly disallow jar-in-jar packaging — see the inline comment in `build.gradle` and [Credits and Licenses](Credits-and-Licenses). |
| Fabric Language Kotlin | Bundled alongside Fzzy Config's own requirement for it; embedding a second private copy of the Kotlin runtime per mod is explicitly discouraged by FabricMC and by Fzzy Config's own install instructions. |

Fzzy Config and Trinkets were added together in [#7](https://github.com/Atlasroar/LegendarySurvivalOverhaul/pull/7) (Trinkets support) and formalized as the full config backend in [#31 "Migrate config to Fzzy Config + Mod Menu support (2.0.0)"](https://github.com/Atlasroar/LegendarySurvivalOverhaul/pull/31), which replaced an earlier Forge Config API Port-based system.

## Optional, local-runtime only

| Artifact | Gradle configuration | Behavior without it |
| --- | --- | --- |
| Mod Menu | `modLocalRuntime` | Mod Menu is only used in the *development* run configuration to test the config-button integration. It is never required by players; if absent, Fzzy Config simply has no Mod Menu entry point, and LSO otherwise functions identically. |

## Optional, compile-only integrations (never shipped, never required)

| Artifact | Gradle configuration | Used for |
| --- | --- | --- |
| Serene Seasons (`curse.maven:serene-seasons-291874`) | `modCompileOnly`, `transitive = false` | Compiling `common/integration/sereneseasons` and `client/integration/sereneseasons` against Serene Seasons' real classes, guarded at runtime by `LegendarySurvivalOverhaul.sereneSeasonsLoaded` (a Fabric Loader mod-presence check). If the player doesn't have Serene Seasons installed, none of this code path executes and the dependency is never loaded. |
| GlitchCore (`curse.maven:glitchcore-955399`) | `modCompileOnly`, `transitive = false` | Serene Seasons' own config classes extend GlitchCore's `night-config`-based types; LSO needs those types visible at compile time for the same integration package above. |
| `com.electronwill.night-config:core` | `compileOnly` | Direct transitive type needed to compile against GlitchCore's config classes. GlitchCore bundles its own copy of this at runtime, so LSO does not need to provide or embed one. |

`transitive = false` on the Curse Maven entries prevents Loom from also pulling in those projects' own (potentially large or license-incompatible) transitive dependency trees just to satisfy compile-time type-checking.

This pattern — `modCompileOnly` plus a `LegendarySurvivalOverhaul.<mod>Loaded` boolean gate at the call site — is the established way to add an optional integration in this codebase. See [Architecture and APIs](Architecture-and-APIs) and [Mod Compatibility](Mod-Compatibility) for the equivalent **non-compile-time** integrations (LevelZ, HardcoreLite-inspired mechanics, Item Descriptions, Field Guide), which don't even need a compile-time dependency because they only communicate through vanilla attributes, lang-file conventions, or pure data files — see [Compatibility Hook Internals](Compatibility-Hook-Internals) for those.

## Platform/version table

For the exact pinned versions of every dependency above (e.g. `fabric_version`, `trinkets_version`), see [`gradle.properties`](https://github.com/Atlasroar/LegendarySurvivalOverhaul/blob/lso-fabric-1-20-1/gradle.properties) and the version table already maintained in [Architecture and APIs](Architecture-and-APIs#platformdependency-apis).

[Developer Hub](Developer-Hub) | [Architecture and APIs](Architecture-and-APIs) | [Credits and Licenses](Credits-and-Licenses)
