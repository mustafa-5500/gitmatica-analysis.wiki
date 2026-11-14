# LvcLootTablePreview — Software Detailed Design

> **API Documentation:** [LvcLootTablePreview.md](./LvcLootTablePreview.md)  
> **Source File:** [LvcLootTablePreview.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/util/LvcLootTablePreview.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `materializeContainerLoot()`](#5-materializecontainerloot)
- [6. `containerSize()`](#6-containersize)
- [7. `lootReference()`](#7-lootreference)
- [8. `containerLootComponent()`](#8-containerlootcomponent)
- [9. `stringValue()`](#9-stringvalue)
- [10. `removeLootReference()`](#10-removelootreference)
- [11. `Result` (enum)](#11-result-enum)
- [12. `LootReference` (record)](#12-lootreference-record)


## Usage

`LvcLootTablePreview` runs during schematic export, inside `LvcSemanticSchematicBuilder`'s per-block-entity loop, and only when the builder was given a `ServerLevel`. It rewrites one freshly decoded block-entity tag at a time; the builder keeps the mutated tag in its schematic map immediately afterwards, and the result only affects the statistics it logs. The class has no lifecycle and no shared state, but it does require that the server's loot-table registries are loaded, because it resolves the table through `world.getServer().reloadableRegistries()`.

---

## 1. Overview

An LVC chunk stores a container block entity exactly as it was captured. A container that was generated from a loot table  -  a chest in a structure, for example  -  therefore stores `LootTable`/`LootTableSeed` (or the `container_loot` entry inside `components`) and no `Items`, so a Litematica schematic built from it would preview and place an empty container. `LvcLootTablePreview` closes that gap at export time: it resolves the referenced table on the server, rolls it with the recorded seed, and writes the resulting stacks into `Items`, which is the form Litematica understands.

The method is deliberately conservative. It never touches a tag that already has `Items`, never invents a loot table when the reference is missing or blank, and removes the loot reference only after the items were serialized successfully, so the exported file does not re-roll loot when placed. All failures inside the registry lookup, the fill, or the serialization are collapsed into `Result.FAILED`; the caller `LvcSemanticSchematicBuilder` counts `MATERIALIZED` and `FAILED` separately and still exports the container either way. The seed reuse is what keeps exports deterministic across runs of the same commit.

Nested types:

- `Result`  -  public enum of the three outcomes: `UNCHANGED`, `MATERIALIZED`, and `FAILED`; no fields and no methods.
- `LootReference`  -  private record `(String lootTableId, long seed)` that carries the raw reference while it is being resolved; no validation of its own.

---

## Decomposition Diagram

Function-level call decomposition for `LvcLootTablePreview.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/util/LvcLootTablePreview.java
skinparam packageStyle rectangle

rectangle "LvcLootTablePreview.java" <<FileLevel>> as file_LvcLootTablePreview {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcLootTablePreview {
    component "LvcLootTablePreview.java::<b>LootReference()</b>" <<FunctionLevel>> as m_1
    component "LvcLootTablePreview.java::<b>LvcLootTablePreview()</b>" <<FunctionLevel>> as m_2
    component "LvcLootTablePreview.java::<b>containerLootComponent()</b>" <<FunctionLevel>> as m_3
    component "LvcLootTablePreview.java::<b>containerSize()</b>" <<FunctionLevel>> as m_4
    component "LvcLootTablePreview.java::<b>lootReference()</b>" <<FunctionLevel>> as m_5
    component "LvcLootTablePreview.java::<b>materializeContainerLoot()</b>" <<FunctionLevel>> as m_6
    component "LvcLootTablePreview.java::<b>removeLootReference()</b>" <<FunctionLevel>> as m_7
    component "LvcLootTablePreview.java::<b>stringValue()</b>" <<FunctionLevel>> as m_8
  }
}

cloud "contains()" as ext_1
cloud "create()" as ext_2
cloud "put()" as ext_3
cloud "remove()" as ext_4

m_5 <--> m_8
m_5 --> m_1
m_5 --> ext_1
m_5 <--> m_3
m_6 --> ext_1
m_6 <--> m_5
m_6 --> ext_2
m_6 <--> m_4
m_6 --> ext_3
m_6 --> m_7
m_7 --> ext_4
m_7 --> ext_1
@enduml
```

PlantUML sources: [light theme](LvcLootTablePreview_decomposition_light.puml) · [dark theme](LvcLootTablePreview_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.util;
```

```java
import java.util.Objects;
import javax.annotation.Nullable;
import net.minecraft.core.BlockPos;
import net.minecraft.core.registries.Registries;
import net.minecraft.nbt.CompoundTag;
import net.minecraft.nbt.ListTag;
import net.minecraft.nbt.Tag;
import net.minecraft.resources.Identifier;
import net.minecraft.resources.ResourceKey;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.util.ProblemReporter;
import net.minecraft.world.ContainerHelper;
import net.minecraft.world.SimpleContainer;
import net.minecraft.world.level.storage.TagValueOutput;
import net.minecraft.world.level.storage.loot.LootParams;
import net.minecraft.world.level.storage.loot.LootTable;
import net.minecraft.world.level.storage.loot.parameters.LootContextParamSets;
import net.minecraft.world.level.storage.loot.parameters.LootContextParams;
import net.minecraft.world.phys.Vec3;
```

- `java.util.Objects` and `javax.annotation.Nullable`  -  argument null checks and the nullable returns of the lookup helpers.
- NBT (`CompoundTag`, `ListTag`, `Tag`)  -  reading the loot reference out of the block entity and writing `Items` back into it.
- Registry and resource types (`Identifier`, `ResourceKey`, `Registries`)  -  turning the stored string id into the loot-table key that `reloadableRegistries()` accepts.
- Loot and container types (`ServerLevel`, `LootTable`, `LootParams`, `LootContextParams`, `LootContextParamSets`, `SimpleContainer`)  -  building the `CHEST` loot context and rolling the table into a temporary container.
- Output types (`ContainerHelper`, `TagValueOutput`, `ProblemReporter`)  -  re-serializing the container's items into an `Items` list with a discarding problem reporter.
- `BlockPos` and `Vec3`  -  the world position whose block center becomes the loot origin.

---

## 3. Class Declaration

```java
public final class LvcLootTablePreview
{
```

`final` plus a private constructor: a stateless utility with no inheritance or instance state.

---

## 4. Constructor

```java
private LvcLootTablePreview()
```

Empty private constructor that blocks instantiation; it has no side effects.

---

## 5. `materializeContainerLoot()`

```java
public static Result materializeContainerLoot(CompoundTag blockEntity, ServerLevel world, BlockPos worldPos)
```

The method starts with `Objects.requireNonNull` on all three arguments, returns `UNCHANGED` immediately when `Items` is already present, and resolves the loot reference with `lootReference` (a `null` reference also returns `UNCHANGED`). `Identifier.tryParse` converts the stored id; an unparseable id returns `FAILED` before any mutation. On the success path it creates the registry key with `ResourceKey.create(Registries.LOOT_TABLE, ...)`, obtains the table from `world.getServer().reloadableRegistries().getLootTable(...)`, sizes a `SimpleContainer` with `containerSize`, and builds `LootParams` whose `ORIGIN` is `Vec3.atCenterOf(worldPos)` under the `CHEST` parameter set. It then calls `lootTable.fill(container, params, seed)`, serializes the items with `ContainerHelper.saveAllItems` into a `TagValueOutput` built with `ProblemReporter.DISCARDING`, copies the resulting `Items` list into the tag, removes the loot reference, and returns `MATERIALIZED`. Any `RuntimeException` from the registry lookup, the fill, or the serialization is caught and reported as `FAILED`, which is why the caller can treat a failed preview as non-fatal.

---

## 6. `containerSize()`

```java
private static int containerSize(String blockEntityId)
```

A single switch over the block-entity id supplies the slot count needed by the temporary container: hopper 5; dispenser, dropper, and crafter 9; furnace, blast furnace, and smoker 3; brewing stand 5; chiseled bookshelf 6; decorated pot and jukebox 1; and 27 for anything else, including chests, barrels, and shulker boxes. The id comes from `blockEntity.getStringOr("id", "")`, so a tag without an id falls into the 27-slot default. The mapping mirrors each container's real capacity so a full roll fits the temporary container, which is created only for the duration of the call and never stored.

---

## 7. `lootReference()`

```java
@Nullable
private static LootReference lootReference(CompoundTag blockEntity)
```

Reads the root `LootTable` string first and, when it is non-blank, pairs it with `LootTableSeed` (default `0L`)  -  this is the root-level form. Only when that key is blank does it look at `components`, obtain the container-loot compound with `containerLootComponent`, and read its `loot_table` and `seed` keys. A blank table id at either level returns `null`, and the seeds are never validated, because `LootTable.fill` accepts any `long`.

---

## 8. `containerLootComponent()`

```java
@Nullable
private static CompoundTag containerLootComponent(CompoundTag components)
```

Fetches the component that holds a container's loot reference, trying `minecraft:container_loot` first and the plain `container_loot` key as a fallback. It accepts only a `CompoundTag` value; a missing key or a value of another tag type returns `null`, which makes `lootReference` treat the tag as unreferenced.

---

## 9. `stringValue()`

```java
private static String stringValue(@Nullable Tag tag)
```

Normalizes optional string tags for the callers: `null` becomes `""` and a tag that is not a string also becomes `""` through `Tag.asString().orElse("")`. Callers only test the result with `isBlank`, so a wrong tag type is indistinguishable from a missing value by design.

---

## 10. `removeLootReference()`

```java
private static void removeLootReference(CompoundTag blockEntity)
```

Removes the root `LootTable` and `LootTableSeed` keys and, when the tag has `components`, removes both `minecraft:container_loot` and `container_loot` from that compound. It runs only after `Items` has been written, so a materialized tag never keeps a loot reference alongside its items. Mutating the nested `components` compound is enough because `getCompoundOrEmpty` returns the stored tag when it exists.

---

## 11. `Result` (enum)

```java
public enum Result
```

The public outcome type of the preview, with three constants and no members of its own. `UNCHANGED` means the caller should keep the tag as captured, either because it already had items or because no usable loot reference existed; `MATERIALIZED` means the tag now contains rolled `Items` and no loot reference; `FAILED` means the reference was present but could not be parsed, resolved, or filled, and the tag was left in its original state. `LvcSemanticSchematicBuilder` uses `MATERIALIZED` and `FAILED` to increment its materialized and failed counters.

---

## 12. `LootReference` (record)

```java
private record LootReference(String lootTableId, long seed)
```

A private two-component carrier used only between `lootReference` and `materializeContainerLoot`; it exists to keep the "read a table id and a seed" step separate from the registry and container work. It does no validation, stores the id exactly as it appeared in the tag, and relies on the implicit accessors `lootTableId()` and `seed()`.
