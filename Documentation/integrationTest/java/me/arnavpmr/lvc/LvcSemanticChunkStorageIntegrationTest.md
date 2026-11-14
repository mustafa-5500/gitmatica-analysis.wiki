# LvcSemanticChunkStorageIntegrationTest

> **Software Detailed Documentation:** [LvcSemanticChunkStorageIntegrationTest_SDD.md](./LvcSemanticChunkStorageIntegrationTest_SDD.md)  
> **Source File:** [LvcSemanticChunkStorageIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcSemanticChunkStorageIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcSemanticChunkStorageIntegrationTest (Constructor)](#lvcsemanticchunkstorageintegrationtest-constructor)
- [runAll](#runall)
- [semanticChunkEncodingIsDeterministicAndRoundTrips](#semanticchunkencodingisdeterministicandroundtrips)
- [semanticChunkStorageWritesRawPayloads](#semanticchunkstoragewritesrawpayloads)
- [semanticChunkRejectsDuplicateBlockEntityRecords](#semanticchunkrejectsduplicateblockentityrecords)
- [semanticChunkDecodeRejectsTruncatedPayloads](#semanticchunkdecoderejectstruncatedpayloads)
- [semanticChunkStoreWritesContentAddressedObjectsOnce](#semanticchunkstorewritescontentaddressedobjectsonce)
- [semanticHashIndexCodecStoresFullAndTrackedHashes](#semantichashindexcodecstoresfullandtrackedhashes)
- [minecraftBlockStateStringsAreCanonical](#minecraftblockstatestringsarecanonical)
- [canonicalBlockEntityNbtSortsKeysAndIgnoresPosition](#canonicalblockentitynbtsortskeysandignoresposition)
- [semanticEntityNbtStripsRuntimeEntityIds](#semanticentitynbtstripsruntimeentityids)
- [servuxBulkEntityNbtBecomesProjectRelative](#servuxbulkentitynbtbecomesprojectrelative)
- [trackedChunkHashIncludesVerifierVisibleBlockEntityInventory](#trackedchunkhashincludesverifiervisibleblockentityinventory)
- [trackedChunkHashNormalizesStoredAirVariants](#trackedchunkhashnormalizesstoredairvariants)
- [See Also](#see-also)


## Usage

`LvcSemanticChunkStorageIntegrationTest` is the byte-level regression suite for the semantic storage layer: chunk encoding, content-addressed object writes, hash-index files, canonical NBT, and entity NBT normalization. It is package-private, stateless, and never instantiated; the entry point is the static `runAll()`, reached from `LvcSemanticStorageIntegrationTest.runAll()` and therefore from the Gradle `integrationTest` task. Every check builds its fixtures in memory or in a fresh `Files.createTempDirectory` repository, and the block-state checks call `LvcIntegrationFixtures.bootstrapMinecraft()` first because they need the vanilla block registry. The suite asserts equivalence classes of bytes, so a change to `LvcChunkCodec`, `LvcCanonicalNbt`, or `LvcEntityNbt` that alters stored bytes fails here before it can silently rewrite repository history.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticChunkStorageIntegrationTest.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## LvcSemanticChunkStorageIntegrationTest (Constructor)

### Signature
```java
private LvcSemanticChunkStorageIntegrationTest()
```

### Description
Private no-op constructor; the class is a static test harness and is never instantiated.

### Parameters
None.

### Returns
`LvcSemanticChunkStorageIntegrationTest` instance.

---

## runAll

### Signature
```java
static void runAll() throws Exception
```

### Description
Runs the twelve checks in source order through `IntegrationTestSupport.run`, which prints `[PASS]` or `[FAIL]` per case and rethrows the first failure. A `[FAIL]` aborts the remaining cases because the exception propagates out of `runAll`.

### Parameters
None.

### Returns
`void`

---

## semanticChunkEncodingIsDeterministicAndRoundTrips

### Signature
```java
private static void semanticChunkEncodingIsDeterministicAndRoundTrips() throws Exception
```

### Description
Builds a `LvcChunk.DEFAULT_SIZE` cube whose tracked ordinals are `{0, 1, 1}` over the palette `["minecraft:air", "minecraft:stone"]`, plus one inventory block-entity record and one armour-stand entity payload. Encoding the same chunk twice must yield identical bytes, and decoding must preserve size, tracked count, palette, tracked block states and both NBT payloads. A second decode of the tracked-content view must project the furnace inventory into the `Items` shape (`slot` `0`, `id` `"minecraft:stone"`, `count` `1`) and expose no entity records.

### Parameters
None.

### Returns
`void`

---

## semanticChunkStorageWritesRawPayloads

### Signature
```java
private static void semanticChunkStorageWritesRawPayloads() throws Exception
```

### Description
Builds a fully tracked chunk of repeated `minecraft:redstone_wire[east=side,north=side,power=15,south=side,west=side]` and asserts the stored form is the canonical hash content plus exactly `LvcChunkCodec.STORAGE_HEADER_LENGTH` bytes. The stored wrapper still decodes to the original block state, and `LvcChunkStore.objectId` must differ between canonical and wrapper bytes so the storage header never affects addressing.

### Parameters
None.

### Returns
`void`

---

## semanticChunkRejectsDuplicateBlockEntityRecords

### Signature
```java
private static void semanticChunkRejectsDuplicateBlockEntityRecords()
```

### Description
Passes two `LvcChunk.BlockEntityRecord` instances with the same tracked index `0` to the `LvcChunk` constructor and expects `IllegalArgumentException` whose message contains `"duplicate block entity"`. Accepting the input throws `AssertionError`.

### Parameters
None.

### Returns
`void`

---

## semanticChunkDecodeRejectsTruncatedPayloads

### Signature
```java
private static void semanticChunkDecodeRejectsTruncatedPayloads() throws Exception
```

### Description
Encodes a chunk that carries one block-entity record, truncates the payload by one byte with `Arrays.copyOf`, and asserts `LvcChunkCodec.decode` rejects it. Any `IOException` is accepted as the failure mode; a successful decode throws `AssertionError`.

### Parameters
None.

### Returns
`void`

---

## semanticChunkStoreWritesContentAddressedObjectsOnce

### Signature
```java
private static void semanticChunkStoreWritesContentAddressedObjectsOnce() throws Exception
```

### Description
Writes the same chunk object twice into a temporary repository with `LvcChunkStore.writeObjectIfMissing` and asserts that the returned id equals `LvcChunkStore.objectId` of the canonical content, that both writes return that id, that the object file's last-modified time is unchanged (no rewrite), that `LvcChunkStore.readObject` returns the original bytes, and that the path lies under an `/objects/sha256/` fan-out directory.

### Parameters
None.

### Returns
`void`

---

## semanticHashIndexCodecStoresFullAndTrackedHashes

### Signature
```java
private static void semanticHashIndexCodecStoresFullAndTrackedHashes() throws Exception
```

### Description
Encodes separate `fullHashes` and `trackedHashes` maps with `LvcHashIndexCodec.encode` and asserts `LvcHashIndexCodec.decode` reproduces both maps exactly. It then writes the pair to `LvcHashIndexCodec.defaultIndexPath("main")` inside a temporary repository and asserts the file is a regular file whose `read(...).fullHashes()` matches.

### Parameters
None.

### Returns
`void`

---

## minecraftBlockStateStringsAreCanonical

### Signature
```java
private static void minecraftBlockStateStringsAreCanonical()
```

### Description
Bootstraps the Minecraft registries with `LvcIntegrationFixtures.bootstrapMinecraft()`, then checks `LvcMinecraftWorldReader.blockStateString`: repeater properties are emitted alphabetically (`[delay=3,facing=north,locked=true,powered=false]`), single-state blocks such as `Blocks.STONE` omit the property brackets, and `cave_air`/`void_air` both collapse to `"minecraft:air"`.

### Parameters
None.

### Returns
`void`

---

## canonicalBlockEntityNbtSortsKeysAndIgnoresPosition

### Signature
```java
private static void canonicalBlockEntityNbtSortsKeysAndIgnoresPosition() throws Exception
```

### Description
Encodes two furnace tags with different key insertion order, different nested key order, and different `x`/`y`/`z` values, and asserts `LvcCanonicalNbt.encodeBlockEntity` returns identical bytes, proving key sorting and position stripping. Mutating the contained item id must then change the bytes, so semantic content still participates in the hash.

### Parameters
None.

### Returns
`void`

---

## semanticEntityNbtStripsRuntimeEntityIds

### Signature
```java
private static void semanticEntityNbtStripsRuntimeEntityIds() throws Exception
```

### Description
Encodes a boat carrying `LastEntityID`, `entityId` and a passenger armour stand that carries its own `LastEntityID`, then materializes the payload with both `LvcEntityNbt.materializeForWorld` and `LvcEntityNbt.materializeForRegion`. Both results must omit the runtime ids on the root tag and on the nested passenger, so stale ids can never be replayed into a world or a schematic.

### Parameters
None.

### Returns
`void`

---

## servuxBulkEntityNbtBecomesProjectRelative

### Signature
```java
private static void servuxBulkEntityNbtBecomesProjectRelative() throws Exception
```

### Description
Captures a Servux bulk entity tag for chunk `ChunkPos(2, 3)` with `minY` `64` and project origin `(30, 60, 45)` via `LvcEntityNbt.captureServuxBulkProjectRelative`. The stored root `Pos` becomes the chunk-relative `(2.5, 4.0, 6.5)` rebased on the origin, the passenger's absolute `Pos` becomes `(4.5, 10.0, 9.5)`, and `LastEntityID`/`entityId` are stripped from both tags.

### Parameters
None.

### Returns
`void`

---

## trackedChunkHashIncludesVerifierVisibleBlockEntityInventory

### Signature
```java
private static void trackedChunkHashIncludesVerifierVisibleBlockEntityInventory() throws Exception
```

### Description
Compares `LvcChunkCodec.encodeHashContent` and `LvcChunkCodec.encodeTrackedContent` for furnace chunks that differ only in block-entity NBT. Item id, item count and `Slot` change the tracked bytes; item `custom_data`, the non-inventory keys `CookTime`/`BurnTime`, `CustomName` and a component-backed `minecraft:container` inventory either leave tracked bytes unchanged or normalize to the same bytes as the legacy `Items` form, while full-content bytes keep every one of those changes.

### Parameters
None.

### Returns
`void`

---

## trackedChunkHashNormalizesStoredAirVariants

### Signature
```java
private static void trackedChunkHashNormalizesStoredAirVariants() throws Exception
```

### Description
Encodes `minecraft:air`, `minecraft:cave_air` and `minecraft:void_air` variants of the same single-position chunk as tracked content and asserts all three byte arrays are equal, so a world that stores a different air variant does not register as a tracked change.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcSemanticChunkStorageIntegrationTest_SDD.md](./LvcSemanticChunkStorageIntegrationTest_SDD.md)
