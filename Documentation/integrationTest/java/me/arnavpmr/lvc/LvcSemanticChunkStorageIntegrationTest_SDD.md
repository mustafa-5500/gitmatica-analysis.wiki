# LvcSemanticChunkStorageIntegrationTest — Software Detailed Design

> **API Documentation:** [LvcSemanticChunkStorageIntegrationTest.md](./LvcSemanticChunkStorageIntegrationTest.md)  
> **Source File:** [LvcSemanticChunkStorageIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcSemanticChunkStorageIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `runAll()`](#5-runall)
- [6. `semanticChunkEncodingIsDeterministicAndRoundTrips()`](#6-semanticchunkencodingisdeterministicandroundtrips)
- [7. `semanticChunkStorageWritesRawPayloads()`](#7-semanticchunkstoragewritesrawpayloads)
- [8. `semanticChunkRejectsDuplicateBlockEntityRecords()`](#8-semanticchunkrejectsduplicateblockentityrecords)
- [9. `semanticChunkDecodeRejectsTruncatedPayloads()`](#9-semanticchunkdecoderejectstruncatedpayloads)
- [10. `semanticChunkStoreWritesContentAddressedObjectsOnce()`](#10-semanticchunkstorewritescontentaddressedobjectsonce)
- [11. `semanticHashIndexCodecStoresFullAndTrackedHashes()`](#11-semantichashindexcodecstoresfullandtrackedhashes)
- [12. `minecraftBlockStateStringsAreCanonical()`](#12-minecraftblockstatestringsarecanonical)
- [13. `canonicalBlockEntityNbtSortsKeysAndIgnoresPosition()`](#13-canonicalblockentitynbtsortskeysandignoresposition)
- [14. `semanticEntityNbtStripsRuntimeEntityIds()`](#14-semanticentitynbtstripsruntimeentityids)
- [15. `servuxBulkEntityNbtBecomesProjectRelative()`](#15-servuxbulkentitynbtbecomesprojectrelative)
- [16. `trackedChunkHashIncludesVerifierVisibleBlockEntityInventory()`](#16-trackedchunkhashincludesverifiervisibleblockentityinventory)
- [17. `trackedChunkHashNormalizesStoredAirVariants()`](#17-trackedchunkhashnormalizesstoredairvariants)


## Usage

The suite sits at the bottom of the verification stack: the chunk bytes it produces are the bytes the semantic repository commits, so the assertions here define what "unchanged" means for every later capture, diff and prune. It is started by `LvcSemanticStorageIntegrationTest.runAll()`, which is itself called from `LvcIntegrationTestSuite.runAll()`, which the Gradle `integrationTest` task reaches through `me.arnavpmr.lvc.LvcRepositoryIntegrationTest.main`. Everything runs on the calling thread, synchronously, with no Minecraft client or server; the only game bootstrap is `SharedConstants.setVersion(...)` plus `Bootstrap.bootStrap()` inside `bootstrapMinecraft()`. Repositories are throwaway temp directories, so the suite has no cleanup contract beyond what the OS performs.

---

## 1. Overview

`LvcSemanticChunkStorageIntegrationTest` pins the encoding contracts of the semantic storage layer. It exercises `LvcChunkCodec` (deterministic full encoding, the raw storage wrapper, tracked-content projection, truncation handling), `LvcChunkStore` (content-addressed object ids, write-once semantics, sha256 fan-out paths), `LvcHashIndexCodec` (in-memory and on-disk full/tracked hash maps), `LvcCanonicalNbt` (key sorting, position stripping, deterministic bytes) and `LvcEntityNbt` (runtime-id stripping and Servux chunk-relative to project-relative rebasing). `LvcMinecraftWorldReader.blockStateString` supplies the canonical block-state spelling that the chunk palette is built from.

The invariants asserted are all equality or inequality of byte arrays: the same semantic chunk must encode identically on every run; the storage wrapper must add only a fixed-size header and must never influence object ids; tracked content must ignore verifier-invisible block-entity NBT, normalize air variants, and project container inventories into a stable `Items` description; and persisted entity NBT must never carry runtime entity ids or absolute world positions. Nothing here touches Git; the tests fail fast with `AssertionError` when a byte contract drifts.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticChunkStorageIntegrationTest.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcSemanticChunkStorageIntegrationTest.java
skinparam packageStyle rectangle

rectangle "LvcSemanticChunkStorageIntegrationTest.java" <<FileLevel>> as file_LvcSemanticChunkStorageIntegrationTest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticChunkStorageIntegrationTest {
    component "LvcSemanticChunkStorageIntegrationTest.java::<b>LvcSemanticChunkStorageIntegrationTest()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticChunkStorageIntegrationTest.java::<b>canonicalBlockEntityNbtSortsKeysAndIgnoresPosition()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticChunkStorageIntegrationTest.java::<b>minecraftBlockStateStringsAreCanonical()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticChunkStorageIntegrationTest.java::<b>runAll()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticChunkStorageIntegrationTest.java::<b>semanticChunkDecodeRejectsTruncatedPayloads()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticChunkStorageIntegrationTest.java::<b>semanticChunkEncodingIsDeterministicAndRoundTrips()</b>" <<FunctionLevel>> as m_6
    component "LvcSemanticChunkStorageIntegrationTest.java::<b>semanticChunkRejectsDuplicateBlockEntityRecords()</b>" <<FunctionLevel>> as m_7
    component "LvcSemanticChunkStorageIntegrationTest.java::<b>semanticChunkStorageWritesRawPayloads()</b>" <<FunctionLevel>> as m_8
    component "LvcSemanticChunkStorageIntegrationTest.java::<b>semanticChunkStoreWritesContentAddressedObjectsOnce()</b>" <<FunctionLevel>> as m_9
    component "LvcSemanticChunkStorageIntegrationTest.java::<b>semanticEntityNbtStripsRuntimeEntityIds()</b>" <<FunctionLevel>> as m_10
    component "LvcSemanticChunkStorageIntegrationTest.java::<b>semanticHashIndexCodecStoresFullAndTrackedHashes()</b>" <<FunctionLevel>> as m_11
    component "LvcSemanticChunkStorageIntegrationTest.java::<b>servuxBulkEntityNbtBecomesProjectRelative()</b>" <<FunctionLevel>> as m_12
    component "LvcSemanticChunkStorageIntegrationTest.java::<b>trackedChunkHashIncludesVerifierVisibleBlockEntityInventory()</b>" <<FunctionLevel>> as m_13
    component "LvcSemanticChunkStorageIntegrationTest.java::<b>trackedChunkHashNormalizesStoredAirVariants()</b>" <<FunctionLevel>> as m_14
  }
}

cloud "BlockEntityRecord()" as ext_12
cloud "EntityRecord()" as ext_17
cloud "LvcChunk()" as ext_10
cloud "LvcIntPosition()" as ext_38
cloud "assertEquals()" as ext_7
cloud "assertTrue()" as ext_4
cloud "blockEntities()" as ext_22
cloud "blockStateAtTrackedOrdinal()" as ext_21
cloud "blockStateString()" as ext_8
cloud "bootstrapMinecraft()" as ext_5
cloud "canonicalNbt()" as ext_23
cloud "captureServuxBulkProjectRelative()" as ext_44
cloud "contains()" as ext_28
cloud "decode()" as ext_14
cloud "decodeUnnamedCompound()" as ext_27
cloud "defaultIndexPath()" as ext_41
cloud "encode()" as ext_13
cloud "encodeBlockEntity()" as ext_3
cloud "encodeHashContent()" as ext_30
cloud "encodeStorageBytes()" as ext_25
cloud "encodeTrackedContent()" as ext_26
cloud "encodeUnnamed()" as ext_36
cloud "entities()" as ext_24
cloud "entityPayload()" as ext_16
cloud "exists()" as ext_34
cloud "fromTrackedBlockStates()" as ext_29
cloud "inventoryBlockEntity()" as ext_15
cloud "itemList()" as ext_2
cloud "materializeForRegion()" as ext_39
cloud "materializeForWorld()" as ext_37
cloud "objectId()" as ext_31
cloud "objectPath()" as ext_33
cloud "of()" as ext_11
cloud "palette()" as ext_20
cloud "put()" as ext_1
cloud "read()" as ext_43
cloud "readObject()" as ext_35
cloud "resolve()" as ext_40
cloud "run()" as ext_9
cloud "setValue()" as ext_6
cloud "singleBlockEntityChunk()" as ext_45
cloud "sizeX()" as ext_18
cloud "trackedCount()" as ext_19
cloud "write()" as ext_42
cloud "writeObjectIfMissing()" as ext_32

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 --> ext_4
m_3 --> ext_5
m_3 --> ext_6
m_3 --> ext_7
m_3 --> ext_8
m_4 --> ext_9
m_5 --> ext_10
m_5 --> ext_11
m_5 --> ext_12
m_5 --> ext_13
m_5 --> ext_14
m_6 --> ext_3
m_6 --> ext_15
m_6 --> ext_16
m_6 --> ext_10
m_6 --> ext_11
m_6 --> ext_12
m_6 --> ext_17
m_6 --> ext_13
m_6 --> ext_4
m_6 --> ext_14
m_6 --> ext_7
m_6 --> ext_18
m_6 --> ext_19
m_6 --> ext_20
m_6 --> ext_21
m_6 --> ext_22
m_6 --> ext_23
m_6 --> ext_24
m_6 --> ext_25
m_6 --> ext_26
m_6 --> ext_27
m_7 --> ext_10
m_7 --> ext_11
m_7 --> ext_12
m_7 --> ext_4
m_7 --> ext_28
m_8 --> ext_29
m_8 --> ext_30
m_8 --> ext_13
m_8 --> ext_14
m_8 --> ext_7
m_8 --> ext_21
m_8 --> ext_4
m_8 --> ext_31
m_9 --> ext_29
m_9 --> ext_11
m_9 --> ext_30
m_9 --> ext_25
m_9 --> ext_31
m_9 --> ext_32
m_9 --> ext_33
m_9 --> ext_7
m_9 --> ext_4
m_9 --> ext_34
m_9 --> ext_35
m_9 --> ext_14
m_9 --> ext_21
m_9 --> ext_28
m_10 --> ext_1
m_10 --> ext_36
m_10 --> ext_37
m_10 --> ext_38
m_10 --> ext_39
m_10 --> ext_4
m_10 --> ext_28
m_11 --> ext_11
m_11 --> ext_13
m_11 --> ext_14
m_11 --> ext_7
m_11 --> ext_40
m_11 --> ext_41
m_11 --> ext_42
m_11 --> ext_4
m_11 --> ext_43
m_12 --> ext_1
m_12 --> ext_44
m_12 --> ext_38
m_12 --> ext_27
m_12 --> ext_7
m_12 --> ext_4
m_12 --> ext_28
m_13 --> ext_15
m_13 --> ext_45
m_13 --> ext_4
m_13 --> ext_30
m_13 --> ext_26
m_13 --> ext_1
m_13 --> ext_2
m_14 --> ext_29
m_14 --> ext_11
m_14 --> ext_26
m_14 --> ext_4
@enduml
```

PlantUML sources: [light theme](LvcSemanticChunkStorageIntegrationTest_decomposition_light.puml) · [dark theme](LvcSemanticChunkStorageIntegrationTest_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

```java
import static me.arnavpmr.lvc.LvcIntegrationFixtures.bootstrapMinecraft;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.inventoryBlockEntity;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.itemList;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.objectId;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.singleBlockEntityChunk;
import static me.arnavpmr.lvc.LvcSemanticTestSupport.*;

import java.nio.file.Files;
import java.nio.file.Path;
import java.util.Arrays;
import java.util.BitSet;
import java.util.List;
import java.util.Map;
import net.minecraft.core.Direction;
import net.minecraft.nbt.CompoundTag;
import net.minecraft.nbt.ListTag;
import net.minecraft.world.level.ChunkPos;
import net.minecraft.world.level.block.Blocks;
import net.minecraft.world.level.block.RepeaterBlock;
import net.minecraft.world.level.block.state.BlockState;
import net.minecraft.world.phys.Vec3;
import fi.dy.masa.malilib.util.nbt.NbtUtils;
import me.arnavpmr.lvc.capture.LvcMinecraftWorldReader;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.model.LvcIntPosition;
import me.arnavpmr.lvc.storage.LvcCanonicalNbt;
import me.arnavpmr.lvc.storage.LvcChunkCodec;
import me.arnavpmr.lvc.storage.LvcChunkStore;
import me.arnavpmr.lvc.storage.LvcHashIndexCodec;
import me.arnavpmr.lvc.util.LvcEntityNbt;
```

- `LvcIntegrationFixtures` (static)  -  `bootstrapMinecraft` for the block registry, `inventoryBlockEntity`/`itemList` for furnace container tags, `singleBlockEntityChunk` for one-record chunk fixtures, and `objectId` for a content hash of arbitrary bytes.
- `LvcSemanticTestSupport.*`  -  wildcard import used here for `entityPayload`, which encodes a canonical unnamed entity tag at a given position.
- `java.nio.file`, `java.util`  -  temp directories, byte comparison, `BitSet` tracked masks, and palette/map literals.
- Minecraft (`net.minecraft.*`)  -  block states (`Blocks`, `RepeaterBlock`, `BlockState`, `Direction`), NBT (`CompoundTag`, `ListTag`), `ChunkPos` and `Vec3` for the entity fixtures.
- `fi.dy.masa.malilib.util.nbt.NbtUtils`  -  writes and reads the `Pos` vector in the entity fixtures.
- Gitmatica  -  `LvcMinecraftWorldReader` for block-state spelling, `LvcChunk`/`LvcIntPosition` model types, and the `LvcCanonicalNbt`, `LvcChunkCodec`, `LvcChunkStore`, `LvcHashIndexCodec`, `LvcEntityNbt` classes under test.

---

## 3. Class Declaration

```java
final class LvcSemanticChunkStorageIntegrationTest
{
```

A package-private `final` class with no base class and no implemented interfaces. `final` plus a private constructor makes it a pure static namespace; all state is local to a test method, so cases stay order-independent even though `runAll` executes them sequentially.

---

## 4. Constructor

```java
private LvcSemanticChunkStorageIntegrationTest()
```

Empty private constructor that blocks instantiation. There is no instance state to initialize, and `runAll` is invoked statically, so this also documents the class as a namespace rather than an object.

---

## 5. `runAll()`

```java
static void runAll() throws Exception
```

Runs twelve `IntegrationTestSupport.run(name, methodReference)` calls in declaration order, covering chunk round-trip, raw storage bytes, duplicate-record validation, truncation handling, content-addressed writes, hash-index encoding, block-state canonicalization, canonical block-entity NBT, entity id stripping, Servux rebasing, tracked inventory projection and air-variant normalization. `IntegrationTestSupport.run` prints `[PASS] <name>` on success and `[FAIL] <name>` plus a stack trace on failure, then rethrows, so the first broken contract aborts the rest of the batch and fails the Gradle task. Every test throws `Exception` or nothing; the harness signature is what forces the `throws Exception` here.

---

## 6. `semanticChunkEncodingIsDeterministicAndRoundTrips()`

```java
private static void semanticChunkEncodingIsDeterministicAndRoundTrips() throws Exception
```

Creates a 16³ `LvcChunk` with a tracked mask over ordinals `0`, `1` and `LvcChunk.DEFAULT_VOLUME - 1`, palette `["minecraft:air", "minecraft:stone"]`, per-ordinal palette indices `{0, 1, 1}`, one `LvcChunk.BlockEntityRecord(1, ...)` built from `LvcCanonicalNbt.encodeBlockEntity(inventoryBlockEntity("minecraft:stone", "Round Trip"))`, and one `LvcChunk.EntityRecord` from `entityPayload("minecraft:armor_stand", 0.5, 1.0, 0.5)`. It encodes twice and compares with `Arrays.equals` to prove `LvcChunkCodec.encode` is deterministic, then decodes and asserts `sizeX()`, `trackedCount()` (`3`), `palette()`, the block state at ordinal `0` (tracked air survives as tracked content) and at ordinal `2`, the single block-entity record's canonical bytes, and the single entity record's canonical bytes. Finally it decodes `LvcChunkCodec.decode(LvcChunkCodec.encodeStorageBytes(LvcChunkCodec.encodeTrackedContent(chunk)))`: that tracked view must contain one block entity whose `Items[0]` reads `slot` `0`, `id` `"minecraft:stone"`, `count` `1`, and must report zero entity records, demonstrating that tracked content is a verifier-facing projection rather than a copy of full content.

---

## 7. `semanticChunkStorageWritesRawPayloads()`

```java
private static void semanticChunkStorageWritesRawPayloads() throws Exception
```

Builds a chunk from `LvcChunk.fromTrackedBlockStates(mask, nCopies(DEFAULT_VOLUME, blockState))` with the mask fully set and a single repeated `minecraft:redstone_wire[...]` state, then compares three byte forms. `encodeHashContent` is the canonical payload, `encode` is the storage form, and the assertion `stored.length == canonical.length + LvcChunkCodec.STORAGE_HEADER_LENGTH` proves the `"raw"` storage mode only prepends its magic header. Decoding `stored` must still yield the repeated state at the last tracked ordinal, and `LvcChunkStore.objectId(canonical)` must differ from `LvcChunkStore.objectId(stored)`, which pins the rule that object identity is computed over canonical content so a storage-format change cannot fork object ids.

---

## 8. `semanticChunkRejectsDuplicateBlockEntityRecords()`

```java
private static void semanticChunkRejectsDuplicateBlockEntityRecords()
```

Constructs a `LvcChunk` with a single tracked ordinal but two `LvcChunk.BlockEntityRecord` entries both keyed to index `0`, each carrying the two-byte payload `{ 10, 0 }`. The constructor must throw `IllegalArgumentException`, and the catch block asserts the message contains `"duplicate block entity"` so callers get an actionable diagnostic rather than a generic failure. If construction succeeds the method throws `AssertionError` itself, making the missing validation a test failure instead of a silently accepted chunk.

---

## 9. `semanticChunkDecodeRejectsTruncatedPayloads()`

```java
private static void semanticChunkDecodeRejectsTruncatedPayloads() throws Exception
```

Encodes a chunk with one block-entity record, then calls `LvcChunkCodec.decode(Arrays.copyOf(bytes, bytes.length - 1))`. The only accepted outcome is an `IOException`: the catch block is empty because the exact failure mode is not part of the contract, only that a truncated object is never accepted. A decode that returns normally reaches `throw new AssertionError(...)`, which fails the case.

---

## 10. `semanticChunkStoreWritesContentAddressedObjectsOnce()`

```java
private static void semanticChunkStoreWritesContentAddressedObjectsOnce() throws Exception
```

Creates a temp repository, builds a one-position `minecraft:stone` chunk, and derives `expectedObjectId` from `LvcChunkStore.objectId(hashContentBytes)` where the hash content comes from `LvcChunkCodec.encodeHashContent` and the stored bytes from `LvcChunkCodec.encodeStorageBytes`. It writes with `LvcChunkStore.writeObjectIfMissing` twice and records `Files.getLastModifiedTime` between the calls: the returned id must equal `expectedObjectId` both times (content addressing), the object file must exist, and the timestamp must be unchanged so a duplicate write is a no-op. It then reads the object back, compares bytes, decodes it to `"minecraft:stone"`, and asserts the resolved path contains `"/objects/sha256/"`, documenting the sha256 fan-out layout.

---

## 11. `semanticHashIndexCodecStoresFullAndTrackedHashes()`

```java
private static void semanticHashIndexCodecStoresFullAndTrackedHashes() throws Exception
```

Encodes two disjoint maps keyed by chunk coordinates (`"0,0,0"` and `"3,-2,1"`)  -  one of full hashes and one of tracked hashes with deliberately different digests  -  through `LvcHashIndexCodec.encode`, and asserts `LvcHashIndexCodec.decode(...)` returns a `HashRefs` whose `fullHashes()` and `trackedHashes()` are equal to the inputs. It then resolves `LvcHashIndexCodec.defaultIndexPath("main")` under a temp repository, calls `LvcHashIndexCodec.write`, asserts the file is a regular file, and checks `read(...).fullHashes()`. The test deliberately keeps the two maps distinguishable so a codec that silently reuses one map for both roles fails.

---

## 12. `minecraftBlockStateStringsAreCanonical()`

```java
private static void minecraftBlockStateStringsAreCanonical()
```

Calls `bootstrapMinecraft()` because block-state properties and registry ids only resolve after `Bootstrap.bootStrap()`. It builds a repeater with `DELAY = 3`, `FACING = Direction.NORTH` and `LOCKED = true` and expects `"minecraft:repeater[delay=3,facing=north,locked=true,powered=false]"`, which proves both alphabetical property ordering and that unset properties such as `powered` are still emitted. `Blocks.STONE` must serialize as `"minecraft:stone"` with no bracket section, and `Blocks.CAVE_AIR`/`Blocks.VOID_AIR` must both serialize as `"minecraft:air"` so stored air variants do not create separate tracked state.

---

## 13. `canonicalBlockEntityNbtSortsKeysAndIgnoresPosition()`

```java
private static void canonicalBlockEntityNbtSortsKeysAndIgnoresPosition() throws Exception
```

Builds two `minecraft:chest` tags with the same semantic content but inserted in opposite order: `first` writes `z`, `id`, `x`, `y`, `Items`, then a nested `Custom` tag whose keys are `b` then `a`; `second` writes the nested tag (`a` then `b`), `Items`, `y`, `x`, `id`, `z`. The `x`/`y`/`z` values differ wildly (`123`, `64`, `999` versus `-20`, `-10`, `-30`) to prove absolute position is dropped, and both tags encode to identical bytes through `LvcCanonicalNbt.encodeBlockEntity`. It then mutates `Items[0].id` from `"minecraft:stone"` to `"minecraft:dirt"` and asserts the bytes differ, so canonicalization removes only ordering and position, never semantic content.

---

## 14. `semanticEntityNbtStripsRuntimeEntityIds()`

```java
private static void semanticEntityNbtStripsRuntimeEntityIds() throws Exception
```

Assembles a `minecraft:boat` tag with `LastEntityID` `42`, `entityId` `43`, a `Pos` vector and a `Passengers` list holding an armour stand with `LastEntityID` `99`. After `LvcCanonicalNbt.encodeUnnamed`, the payload is materialized twice  -  `LvcEntityNbt.materializeForWorld(bytes, new LvcIntPosition(10, 64, 10))` and `materializeForRegion(bytes, new LvcIntPosition(1, 2, 3))`  -  and both results are asserted to lack `LastEntityID` and `entityId` on the root tag and on the passenger. This keeps server-assigned runtime ids out of versioned content and out of schematic output, where they would be meaningless or actively wrong.

---

## 15. `servuxBulkEntityNbtBecomesProjectRelative()`

```java
private static void servuxBulkEntityNbtBecomesProjectRelative() throws Exception
```

Builds a boat whose `Pos` is chunk-relative `(2.5, 4.0, 6.5)` and a passenger whose `Pos` is absolute world `(34.5, 70.0, 54.5)`, both carrying `LastEntityID` and (for the passenger) `entityId`. `LvcEntityNbt.captureServuxBulkProjectRelative(entity, new ChunkPos(2, 3), 64, new LvcIntPosition(30, 60, 45))` must rebase the root by adding the chunk origin and subtracting the project origin, giving `(4.5, 8.0, 9.5)`, while the passenger  -  already absolute  -  only subtracts the project origin, giving `(4.5, 10.0, 9.5)`. The stored form must also drop `LastEntityID` and `entityId` from the root and the passenger, confirming the two coordinate conventions are handled distinctly rather than with one shared offset.

---

## 16. `trackedChunkHashIncludesVerifierVisibleBlockEntityInventory()`

```java
private static void trackedChunkHashIncludesVerifierVisibleBlockEntityInventory() throws Exception
```

Uses `singleBlockEntityChunk` to build furnace chunks whose only variation is the block-entity NBT, and compares `encodeHashContent` (full content) against `encodeTrackedContent` (verifier projection). A changed item id (`stone` versus `dirt`) must change both byte arrays; a changed item `count` (`1` versus `2`) and a changed `Slot` (`0` versus `1`) must change tracked bytes, because the verifier reports slot, item and count. Conversely an added item key `custom_data`, the non-inventory keys `CookTime`/`BurnTime`, and a changed `CustomName` must leave tracked bytes identical while full bytes still record them. The last case builds a `minecraft:furnace` tag with a `components` → `minecraft:container` list holding `{slot: 0, item: {id: "minecraft:dirt", count: 1}}` and asserts its tracked bytes equal the legacy `Items` bytes, proving the projection normalizes component-backed containers.

---

## 17. `trackedChunkHashNormalizesStoredAirVariants()`

```java
private static void trackedChunkHashNormalizesStoredAirVariants() throws Exception
```

Creates three single-position chunks with `LvcChunk.fromTrackedBlockStates` using `"minecraft:air"`, `"minecraft:cave_air"` and `"minecraft:void_air"` and compares `LvcChunkCodec.encodeTrackedContent`. All three arrays must be equal, so worlds that store cave or void air in place of plain air do not report tracked changes; the canonicalization that makes this true lives in the tracked-content path, not in the chunk model.
