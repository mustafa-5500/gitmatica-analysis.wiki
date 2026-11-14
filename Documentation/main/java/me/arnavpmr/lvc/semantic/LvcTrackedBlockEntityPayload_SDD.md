# LvcTrackedBlockEntityPayload — Software Detailed Design

> **API Documentation:** [LvcTrackedBlockEntityPayload.md](./LvcTrackedBlockEntityPayload.md)  
> **Source File:** [LvcTrackedBlockEntityPayload.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcTrackedBlockEntityPayload.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `matches()`](#5-matches)
- [6. `describeWorld()`](#6-describeworld)
- [7. `describeStored()`](#7-describestored)
- [8. `trackedContent()` (byte[])](#8-trackedcontent-byte)
- [9. `trackedContent()` (Level, BlockEntity)](#9-trackedcontent-level-blockentity)
- [10. `describeTracked()`](#10-describetracked)


## Usage

The restore engine and the semantic checkout task call these methods while walking a chunk's `StoredBlock`s: `matches` decides whether a block-entity difference is limited to inventory content, and `describeStored`/`describeWorld` produce the expected and actual strings for the resulting change record. Because the methods read `Level` state (`getBlockEntity`, `saveWithFullMetadata`), the call site must run them on that world's thread  -  restore does so inside the server-authoritative action, checkout from its own task step. The class is stateless and creates no files, so repeated calls are independent.

---

## 1. Overview

An LVC chunk stores a block entity as canonical NBT with the position tags removed, while a live world returns a full `BlockEntity`. A naive byte comparison would flag differences that Gitmatica does not track (custom names, locks, position) or miss that a container's inventory is the only meaningful state. This class defines the comparison level: it projects both the stored NBT and the live block entity to a canonical compound containing only an `Items` list (`LvcChunkCodec.encodeTrackedBlockEntityContent`), then compares or describes that projection.

Collaborators are `LvcChunkCodec` (the shared inventory projection), `LvcCanonicalNbt` (canonical unnamed-tag encoding, which strips `x`/`y`/`z` for block entities), and `LvcChunkStore.objectId` (SHA-256 object ids used as the display form). The invariants are symmetrical by construction: the stored side is decoded from canonical NBT and re-encoded, the world side is serialized and canonicalized before the same projection, so equal inventories produce equal bytes; an empty projection is represented as `null`, distinguishing `<no tracked inventory>` from `<missing block entity>`; and the display strings are stable hashes rather than raw NBT.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTrackedBlockEntityPayload.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/semantic/LvcTrackedBlockEntityPayload.java
skinparam packageStyle rectangle

rectangle "LvcTrackedBlockEntityPayload.java" <<FileLevel>> as file_LvcTrackedBlockEntityPayload {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTrackedBlockEntityPayload {
    component "LvcTrackedBlockEntityPayload.java::<b>LvcTrackedBlockEntityPayload()</b>" <<FunctionLevel>> as m_1
    component "LvcTrackedBlockEntityPayload.java::<b>describeStored()</b>" <<FunctionLevel>> as m_2
    component "LvcTrackedBlockEntityPayload.java::<b>describeTracked()</b>" <<FunctionLevel>> as m_3
    component "LvcTrackedBlockEntityPayload.java::<b>describeWorld()</b>" <<FunctionLevel>> as m_4
    component "LvcTrackedBlockEntityPayload.java::<b>matches()</b>" <<FunctionLevel>> as m_5
    component "LvcTrackedBlockEntityPayload.java::<b>trackedContent()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "encodeBlockEntity()" as ext_2
cloud "objectId()" as ext_1

m_2 <--> m_3
m_2 <--> m_6
m_3 --> ext_1
m_4 <--> m_3
m_4 <--> m_6
m_5 <--> m_6
m_6 --> ext_2
m_6 <--> m_6
@enduml
```

PlantUML sources: [light theme](LvcTrackedBlockEntityPayload_decomposition_light.puml) · [dark theme](LvcTrackedBlockEntityPayload_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.semantic;
```

```java
import java.io.IOException;
import java.util.Arrays;
import javax.annotation.Nullable;
import net.minecraft.core.BlockPos;
import net.minecraft.world.level.Level;
import net.minecraft.world.level.block.entity.BlockEntity;
import me.arnavpmr.lvc.storage.LvcCanonicalNbt;
import me.arnavpmr.lvc.storage.LvcChunkCodec;
import me.arnavpmr.lvc.storage.LvcChunkStore;
```

- `java.io.IOException`  -  NBT decode/encode failures are propagated to callers.
- `java.util.Arrays`  -  `Arrays.equals` on the projected byte arrays (handles nulls).
- `javax.annotation.Nullable`  -  documents the optional stored payload and the null-returning projection.
- `net.minecraft.core.BlockPos`, `Level`, `BlockEntity`  -  live-world query and serialization.
- `LvcCanonicalNbt`  -  canonical nameless-tag encoding and block-entity position stripping.
- `LvcChunkCodec`  -  the tracked-inventory projection shared with chunk hashing.
- `LvcChunkStore`  -  `objectId` formatting for display strings.

---

## 3. Class Declaration

```java
public final class LvcTrackedBlockEntityPayload
{
```

`final` utility class with only static methods and a private constructor; there is no state, no cache and no lifecycle.

---

## 4. Constructor

```java
private LvcTrackedBlockEntityPayload()
```

Empty private constructor that prevents instantiation.

---

## 5. `matches()`

```java
public static boolean matches(Level world, BlockPos blockPos, @Nullable byte[] expectedNbt) throws IOException
```

The stored side is projected first via `trackedContent(expectedNbt)`, so a malformed stored payload fails before the world is queried. It then reads `world.getBlockEntity(blockPos)`: if absent, the method returns whether the expected projection is `null`, treating "no block entity" as equal only to "nothing tracked"; otherwise it projects the live block entity and compares the two arrays with `Arrays.equals`, which also handles a null expected side. Because both sides go through the same `encodeTrackedBlockEntityContent` projection, a block entity whose only difference is untracked NBT compares equal, while an empty inventory and a missing block entity are intentionally distinguished. Any NBT decoding or serialization failure propagates as `IOException`.

---

## 6. `describeWorld()`

```java
public static String describeWorld(Level world, BlockPos blockPos) throws IOException
```

Reads `world.getBlockEntity(blockPos)` and returns the literal `<missing block entity>` when there is none. Otherwise it serializes the block entity with `saveWithFullMetadata(world.registryAccess())`, canonicalizes it (removing `x`, `y`, `z`), projects to tracked content and formats the result with `describeTracked`. The method does not write to the world and does not mutate the block entity.

---

## 7. `describeStored()`

```java
public static String describeStored(@Nullable byte[] canonicalNbt) throws IOException
```

Projects the stored canonical NBT with `trackedContent(canonicalNbt)` and formats it with `describeTracked`, yielding `<no tracked inventory>` for null or an empty inventory and the object id otherwise. It never touches a `Level`, so it is safe to call from comparison code that only has the chunk payload.

---

## 8. `trackedContent()` (byte[])

```java
@Nullable
private static byte[] trackedContent(@Nullable byte[] canonicalNbt) throws IOException
```

The null-in/null-out projection used by both the stored side of `matches` and `describeStored`. For non-null input it calls `LvcChunkCodec.encodeTrackedBlockEntityContent`, which decodes the unnamed compound, normalizes either the legacy `Items` list or the component-based container contents into `{slot, id, count}` entries and returns `null` when no entries remain. The returned bytes are a new array, never the caller's input.

---

## 9. `trackedContent()` (Level, BlockEntity)

```java
@Nullable
private static byte[] trackedContent(Level world, BlockEntity blockEntity) throws IOException
```

The live-world projection: calls `blockEntity.saveWithFullMetadata(world.registryAccess())`, canonicalizes the resulting tag with `LvcCanonicalNbt.encodeBlockEntity` (which copies the tag and removes `x`, `y`, `z`), and then delegates to `trackedContent(byte[])`. Serialization reads registry-backed data, so the world must be the one that owns the block entity; encoding exceptions propagate as `IOException`.

---

## 10. `describeTracked()`

```java
private static String describeTracked(@Nullable byte[] trackedNbt)
```

Shared formatter: returns the literal `<no tracked inventory>` for null and `LvcChunkStore.objectId(trackedNbt)` otherwise, i.e. `sha256:` followed by the lowercase hex digest. Both public describe methods end here, which guarantees the stored and world strings are directly comparable when shown side by side in a mismatch message.
