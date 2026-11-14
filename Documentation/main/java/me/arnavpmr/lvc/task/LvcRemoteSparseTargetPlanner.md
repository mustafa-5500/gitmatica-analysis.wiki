# LvcRemoteSparseTargetPlanner

> **Software Detailed Documentation:** [LvcRemoteSparseTargetPlanner_SDD.md](./LvcRemoteSparseTargetPlanner_SDD.md)  
> **Source File:** [LvcRemoteSparseTargetPlanner.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcRemoteSparseTargetPlanner.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcRemoteSparseTargetPlanner (Constructor)](#lvcremotesparsetargetplanner-constructor)
- [include](#include)
- [blockEntityMatchesTrackedPayload](#blockentitymatchestrackedpayload)
- [scannedBlocks](#scannedblocks)
- [stateMismatches](#statemismatches)
- [blockEntityMismatches](#blockentitymismatches)
- [ignoredBlockEntityTargets](#ignoredblockentitytargets)
- [furnaceXpCleanupCandidates](#furnacexpcleanupcandidates)
- [affectedRegionIds](#affectedregionids)
- [commandMutations](#commandmutations)
- [addCommandMutationIfNeeded](#addcommandmutationifneeded)
- [addFurnaceXpCleanupCandidateIfNeeded](#addfurnacexpcleanupcandidateifneeded)
- [addAffectedRegions](#addaffectedregions)
- [isFurnaceLikeBlockState](#isfurnacelikeblockstate)
- [CommandMutation (record)](#commandmutation-record)
- [CommandMutation (Constructor)](#commandmutation-constructor)
- [See Also](#see-also)


## Usage

`LvcRemoteSparseTargetPlanner` decides which blocks of a commit actually differ from the live world, so a remote apply only pastes the dirty ones. `LvcRemoteServerApplyTask` constructs it for every mode except `CLEAR`, passes `include` to `LvcSemanticSchematicBuilder.beginSchematicBuild` as the block-inclusion predicate, and later reads `commandMutations()`, `furnaceXpCleanupCandidates()` and `affectedRegionIds()` to build its `/setblock`-style command queue and cleanup work. The predicate runs while the schematic is built on the task-scheduler thread, needs a world reader that can see the live blocks, and throws `IOException` when a tracked block cannot be read instead of silently skipping it.

---

## Decomposition Diagram

Function-level call decomposition for `LvcRemoteSparseTargetPlanner.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

```plantuml
@startuml

'
' Light theme
'

'
' Colors
'
!$color_bg = "#FFFFFF"
!$color_fg = "#000000"
!$color_arrow = "#6b7280"

!$color_primary = "#333333"
!$color_sydd_bg = "#f0f7ff"
!$color_sydd_border = "#a9baccff"
!$color_sydd_main_border = "#2b6cb0"

!$color_srs_bg = "#fffbea"
!$color_srs_border = "#b7791f"

!$color_component_bg = "#e2e8f0"
!$color_component_border = "#4a5568"
!$color_external_component_bg = "#8eb2c0"
!$color_external_component_border = "#355360"

skinparam {
  BackgroundColor $color_bg

  DefaultFontName "Segoe UI"
  DefaultFontColor $color_fg

  ArrowColor $color_arrow
  ArrowFontSize 10
  ArrowFontStyle bold

  RectangleBackgroundColor $color_bg
  RectangleBorderColor $color_primary
  RectangleBorderThickness 2

  ComponentBackgroundColor $color_sydd_bg
  ComponentBorderColor $color_sydd_main_border
  ComponentBorderThickness 2

  ComponentStereotypeFontColor $color_fg
  Shadowing false
}

skinparam rectangle<<ZC>> {
  BackgroundColor $color_bg
  BorderColor $color_primary
  BorderThickness 2
}

skinparam rectangle<<SyDD>> {
  BackgroundColor $color_sydd_bg
  BorderColor $color_sydd_border
  BorderThickness 2
  BorderStyle dashed
}

skinparam rectangle<<SyDDMain>> {
  FontStyle plain
  BackgroundColor $color_sydd_bg
  BorderColor $color_sydd_main_border
  BorderThickness 2
  BorderStyle solid
}

skinparam rectangle<<SRS>> {
  BackgroundColor $color_srs_bg
  BorderColor $color_srs_border
  BorderThickness 2
  BorderStyle solid
}

skinparam rectangle<<SRSMain>> {
  FontStyle plain
  BackgroundColor $color_srs_bg
  BorderColor $color_srs_border
  BorderThickness 2
  BorderStyle solid
}

skinparam component<<External>> {
  BackgroundColor $color_external_component_bg
  BorderColor $color_external_component_border
  BorderThickness 2
  BorderStyle dashed
}


skinparam rectangle<<FileLevel>> {
  BackgroundColor #dbeafe
  BorderColor #2b6cb0
  BorderThickness 2
}
skinparam rectangle<<ClassLevel>> {
  BackgroundColor #eff6ff
  BorderColor #5b7fb6
  BorderThickness 1
}
skinparam component<<FunctionLevel>> {
  BackgroundColor #f8fbff
  BorderColor #6b8bbd
  BorderThickness 1
}

hide stereotype
left to right direction
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcRemoteSparseTargetPlanner.java
skinparam packageStyle rectangle

rectangle "LvcRemoteSparseTargetPlanner.java" <<FileLevel>> as file_LvcRemoteSparseTargetPlanner {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcRemoteSparseTargetPlanner {
    component "LvcRemoteSparseTargetPlanner.java::<b>CommandMutation()</b>" <<FunctionLevel>> as m_1
    component "LvcRemoteSparseTargetPlanner.java::<b>LvcRemoteSparseTargetPlanner()</b>" <<FunctionLevel>> as m_2
    component "LvcRemoteSparseTargetPlanner.java::<b>addAffectedRegions()</b>" <<FunctionLevel>> as m_3
    component "LvcRemoteSparseTargetPlanner.java::<b>addCommandMutationIfNeeded()</b>" <<FunctionLevel>> as m_4
    component "LvcRemoteSparseTargetPlanner.java::<b>addFurnaceXpCleanupCandidateIfNeeded()</b>" <<FunctionLevel>> as m_5
    component "LvcRemoteSparseTargetPlanner.java::<b>affectedRegionIds()</b>" <<FunctionLevel>> as m_6
    component "LvcRemoteSparseTargetPlanner.java::<b>blockEntityMatchesTrackedPayload()</b>" <<FunctionLevel>> as m_7
    component "LvcRemoteSparseTargetPlanner.java::<b>blockEntityMismatches()</b>" <<FunctionLevel>> as m_8
    component "LvcRemoteSparseTargetPlanner.java::<b>commandMutations()</b>" <<FunctionLevel>> as m_9
    component "LvcRemoteSparseTargetPlanner.java::<b>furnaceXpCleanupCandidates()</b>" <<FunctionLevel>> as m_10
    component "LvcRemoteSparseTargetPlanner.java::<b>ignoredBlockEntityTargets()</b>" <<FunctionLevel>> as m_11
    component "LvcRemoteSparseTargetPlanner.java::<b>include()</b>" <<FunctionLevel>> as m_12
    component "LvcRemoteSparseTargetPlanner.java::<b>isFurnaceLikeBlockState()</b>" <<FunctionLevel>> as m_13
    component "LvcRemoteSparseTargetPlanner.java::<b>scannedBlocks()</b>" <<FunctionLevel>> as m_14
    component "LvcRemoteSparseTargetPlanner.java::<b>stateMismatches()</b>" <<FunctionLevel>> as m_15
  }
}

cloud "blockEntityBytes()" as ext_11
cloud "blockEntityNbtAt()" as ext_4
cloud "blockState()" as ext_10
cloud "blockStateAt()" as ext_9
cloud "canReadAt()" as ext_6
cloud "canonicalTrackedBlockState()" as ext_8
cloud "encodeTrackedBlockEntityContent()" as ext_3
cloud "fromList()" as ext_1
cloud "id()" as ext_2
cloud "pos()" as ext_5
cloud "worldPos()" as ext_7

m_3 --> ext_1
m_3 --> ext_2
m_4 --> m_1
m_5 <--> m_13
m_7 --> ext_3
m_7 --> ext_4
m_9 --> ext_5
m_12 --> ext_6
m_12 --> ext_7
m_12 --> ext_8
m_12 --> ext_9
m_12 --> ext_10
m_12 --> m_4
m_12 --> m_5
m_12 --> m_3
m_12 --> ext_11
m_12 <--> m_7
@enduml
```

PlantUML sources: [light theme](LvcRemoteSparseTargetPlanner_decomposition_light.puml) · [dark theme](LvcRemoteSparseTargetPlanner_decomposition_dark.puml)

---

## Fields

- `backend` (`LvcWorldBackend`)  -  Backend resolved by the owning task; `COMMANDS` disables block-entity comparison and enables `CommandMutation` recording.
- `reader` (`LvcWorldReader`)  -  Live-world reader for the same dimension as the site; queried for block states and block-entity NBT.
- `site` (`LvcManifest.Site`)  -  Site from the target commit's manifest; `regions()` supplies the half-open bounds used to attribute changes to region ids.
- `furnaceXpCleanupCandidates` (`List<BlockPos>`)  -  Mutable list of live furnace-like positions that changed and therefore may hold stale `RecipesUsed` experience.
- `commandMutations` (`List<CommandMutation>`)  -  Mutable list of exact block writes; populated only on the `COMMANDS` backend.
- `affectedRegionIds` (`Set<String>`)  -  Mutable set of manifest region ids that contain at least one differing project position.
- `scannedBlocks` (`int`)  -  Number of target blocks whose live state was successfully read and compared.
- `stateMismatches` (`int`)  -  Count of blocks whose canonical block-state string differs from the target.
- `blockEntityMismatches` (`int`)  -  Count of blocks whose canonical tracked inventory payload differs from the target.
- `ignoredBlockEntityTargets` (`int`)  -  Count of target blocks on the `COMMANDS` backend whose block state matched but whose block-entity payload cannot be written and was skipped.

---

## LvcRemoteSparseTargetPlanner (Constructor)

### Signature
```java
public LvcRemoteSparseTargetPlanner(LvcWorldBackend backend, LvcWorldReader reader, LvcManifest.Site site)
```

### Description
Stores the three collaborators after `requireNonNull` checks with the messages `backend`, `reader` and `site`; every counter starts at zero and both collections start empty. No world access happens here, so the constructor is cheap and safe to call from a task's `init()`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `backend` | `LvcWorldBackend` | Resolved backend for the target world; determines whether block-entity data is compared or only counted as ignored. |
| `reader` | `LvcWorldReader` | Live reader used by every `include` call; must address the same dimension and origin as the site placement. |
| `site` | `LvcManifest.Site` | Site of the commit being applied, used for region attribution. |

### Returns
`LvcRemoteSparseTargetPlanner` instance.

---

## include

### Signature
```java
public boolean include(LvcSemanticSchematicBuilder.TargetBlock block, BlockState targetState) throws IOException
```

### Description
The inclusion predicate: returns `true` when the target block differs from the live world and must be part of the sparse paste. It first rejects an unreadable position with `IOException("LVC remote sparse target diff cannot read tracked block at " + block.blockPos())` before any counter moves, then canonicalises both states through `LvcChunkCodec.canonicalTrackedBlockState` and compares them. A state difference counts as `stateMismatches`, records a command mutation when the backend is `COMMANDS`, records a furnace-XP cleanup candidate when the live block is furnace-like, attributes the change to its regions and returns `true`. When the states match, the `COMMANDS` backend returns `false` (counting `ignoredBlockEntityTargets` if the target had block-entity bytes at all), while a block-entity-capable backend compares tracked inventory payloads and returns `true` only on a difference.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `block` | `LvcSemanticSchematicBuilder.TargetBlock` | Target block from the schematic build; must be non-null and carry a readable `worldPos()`/`projectPos()`. |
| `targetState` | `BlockState` | Parsed target state of that block, stored verbatim in a `CommandMutation` on the `COMMANDS` backend. |

### Returns
`true` when the block must be written by the sparse apply, otherwise `false`.

---

## blockEntityMatchesTrackedPayload

### Signature
```java
private boolean blockEntityMatchesTrackedPayload(LvcIntPosition worldPos, @Nullable byte[] targetBlockEntity) throws IOException
```

### Description
Compares only the verifier-visible part of a block entity: both the target and the live NBT are reduced with `LvcChunkCodec.encodeTrackedBlockEntityContent`, which returns `null` when the block entity holds no inventory items, and the two reduced arrays are compared with `Arrays.equals`. Two `null`s therefore match, which is why non-inventory drift (custom name, cook time) never triggers a paste, and why a live reader that cannot supply the block-entity NBT looks identical to a target without items. Encoding failures propagate as `IOException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `worldPos` | `LvcIntPosition` | World position whose live block-entity NBT is read from `reader`. |
| `targetBlockEntity` | `byte[]` | Canonical block-entity NBT from the commit, or `null` when the target has no block entity. |

### Returns
`true` when the tracked inventory payloads are equal.

---

## scannedBlocks

### Signature
```java
public int scannedBlocks()
```

### Description
Returns how many target blocks were read and compared so far. It is incremented after the readability check, so it also tells how far a failed build got before the unreadable block aborted it.

### Parameters
None.

### Returns
`int` scanned block count.

---

## stateMismatches

### Signature
```java
public int stateMismatches()
```

### Description
Returns the number of blocks included because their canonical block-state string differs from the live world. On the `COMMANDS` backend this equals the number of `CommandMutation` entries, and the owning task logs it as the changed-block count.

### Parameters
None.

### Returns
`int` block-state mismatch count.

---

## blockEntityMismatches

### Signature
```java
public int blockEntityMismatches()
```

### Description
Returns the number of blocks included only because their tracked inventory payload differs; it stays at zero on the `COMMANDS` backend, which never reads live block-entity NBT.

### Parameters
None.

### Returns
`int` tracked block-entity mismatch count.

---

## ignoredBlockEntityTargets

### Signature
```java
public int ignoredBlockEntityTargets()
```

### Description
Returns how many matching-state blocks carried block-entity bytes that a command-only backend cannot reproduce, and were therefore left untouched. It is a diagnostic counter, not an error: those blocks are not queued and keep whatever contents they currently have.

### Parameters
None.

### Returns
`int` ignored target count.

---

## furnaceXpCleanupCandidates

### Signature
```java
public List<BlockPos> furnaceXpCleanupCandidates()
```

### Description
Returns an unmodifiable view over the live positions identified as furnace-like when a mismatch was found. The view is live, so it reflects additions made by later `include` calls. `LvcRemoteServerApplyTask` reads it through `activeFurnaceXpCleanupCandidates()` and uses it as the preflight set of `data remove block ... RecipesUsed` cleanup targets instead of the scan-based `cleanupPlan`; because the view is never `null`, it is the candidate set whenever a sparse target schematic is built.

### Parameters
None.

### Returns
Unmodifiable `List<BlockPos>` backed by the planner's list.

---

## affectedRegionIds

### Signature
```java
public Set<String> affectedRegionIds()
```

### Description
Returns an unmodifiable view over the manifest region ids that contain at least one differing project position. The owning task counts it to report how many regions need entity cleanup; an empty set means no tracked region changed.

### Parameters
None.

### Returns
Unmodifiable `Set<String>` of region ids, backed by the planner's set.

---

## commandMutations

### Signature
```java
public List<CommandMutation> commandMutations()
```

### Description
Returns the exact block writes for the `COMMANDS` backend, copied and sorted by X, then Y, then Z so the emitted command sequence is deterministic regardless of region iteration order. The returned list is a new unmodifiable copy, so later `include` calls do not change it.

### Parameters
None.

### Returns
Unmodifiable `List<CommandMutation>` in ascending coordinate order, empty on block-entity-capable backends.

---

## addCommandMutationIfNeeded

### Signature
```java
private void addCommandMutationIfNeeded(BlockPos pos, BlockState targetState)
```

### Description
Appends `new CommandMutation(pos.immutable(), targetState)` when, and only when, `backend == LvcWorldBackend.COMMANDS`. The `immutable()` call is a cheap guard: it returns the same instance for the immutable `BlockPos` the schematic builder produces and a snapshot for a mutable one, so a queued mutation can never follow later reuse of the caller's position.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `pos` | `BlockPos` | Target block position; captured immutably. |
| `targetState` | `BlockState` | State to write at that position. |

### Returns
`void`

---

## addFurnaceXpCleanupCandidateIfNeeded

### Signature
```java
private void addFurnaceXpCleanupCandidateIfNeeded(String currentBlockState, BlockPos pos)
```

### Description
Adds `pos` to `furnaceXpCleanupCandidates` when `isFurnaceLikeBlockState(currentBlockState)` matches the live state string. It is called only from the two mismatch paths, so a furnace that already matches its target is not a cleanup candidate. The position is stored as supplied, without copying.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `currentBlockState` | `String` | Canonical live block-state string of the position. |
| `pos` | `BlockPos` | Live position of the block, added when it is furnace-like. |

### Returns
`void`

---

## addAffectedRegions

### Signature
```java
private void addAffectedRegions(LvcIntPosition projectPos)
```

### Description
Attributes a changed project position to every manifest region whose half-open bounds contain it: `min <= p < min + size` per axis, with both `min` and `size` decoded through `LvcIntPosition.fromList`. Region ids are added to a set, so a region is reported once no matter how many blocks inside it changed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `projectPos` | `LvcIntPosition` | Position in project space, as carried by the target block. |

### Returns
`void`

---

## isFurnaceLikeBlockState

### Signature
```java
private static boolean isFurnaceLikeBlockState(String blockState)
```

### Description
Recognises the three vanilla furnace blocks by exact id or by property-suffixed form (`minecraft:furnace`, `minecraft:furnace[...]`, and the same for `minecraft:blast_furnace` and `minecraft:smoker`). An identical private predicate exists in `LvcCaptureSession`; the two copies are independent, so a change to the furnace set must be made in both places.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `blockState` | `String` | Canonical block-state string, non-null. |

### Returns
`true` for furnace, blast furnace and smoker.

---

## CommandMutation (record)

### Signature
```java
public record CommandMutation(BlockPos pos, BlockState targetState)
```

### Description
One exact block write for the command backend, pairing the position with the parsed target state so `LvcRemoteServerApplyTask` can serialise it with `BlockStateParser.serialize`. `pos` is made immutable in the constructor, so the record can be handed to a later loop without copying; record equality compares the position by value but the `BlockState` by reference, which is why callers compare mutations built from the same cached vanilla state instances.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `pos` | `BlockPos` | Immutable target position. |
| `targetState` | `BlockState` | State the sparse apply writes there. |

### Returns
`CommandMutation` instance.

---

## CommandMutation (Constructor)

### Signature
```java
public CommandMutation
```

### Description
Compact canonical constructor that forces `pos` to a non-null immutable value (`Objects.requireNonNull(pos, "pos").immutable()`) and rejects a null `targetState`. Coercing immutability here means callers cannot later mutate a position already queued for a command.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `pos` | `BlockPos` | Position; non-null, replaced by its immutable copy. |
| `targetState` | `BlockState` | Target state; non-null. |

### Returns
`CommandMutation` instance.

---

## See Also

- **Software Detailed Design:** [LvcRemoteSparseTargetPlanner_SDD.md](./LvcRemoteSparseTargetPlanner_SDD.md)
