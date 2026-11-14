# LvcLootTablePreview

> **Software Detailed Documentation:** [LvcLootTablePreview_SDD.md](./LvcLootTablePreview_SDD.md)  
> **Source File:** [LvcLootTablePreview.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/util/LvcLootTablePreview.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcLootTablePreview (Constructor)](#lvcloottablepreview-constructor)
- [materializeContainerLoot](#materializecontainerloot)
- [containerSize](#containersize)
- [lootReference](#lootreference)
- [containerLootComponent](#containerlootcomponent)
- [stringValue](#stringvalue)
- [removeLootReference](#removelootreference)
- [Result (enum)](#result-enum)
- [LootReference (record)](#lootreference-record)
- [See Also](#see-also)


## Usage

`LvcLootTablePreview` fills a captured container block entity's `Items` from its loot table so that an exported Litematica schematic previews actual loot instead of an empty container. `LvcSemanticSchematicBuilder` calls `materializeContainerLoot` while building an export, but only when it has a `ServerLevel` for loot-table registries and loot context; the method mutates the block-entity tag it is given and reports what happened through `Result`. The class is never instantiated and has no state, and the caller must re-check the result before counting the container as materialized.

---

## Decomposition Diagram

Function-level call decomposition for `LvcLootTablePreview.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## LvcLootTablePreview (Constructor)

### Signature
```java
private LvcLootTablePreview()
```

### Description
Private no-op constructor that keeps this static utility class non-instantiable.

### Parameters
None.

### Returns
`LvcLootTablePreview` instance.

---

## materializeContainerLoot

### Signature
```java
public static Result materializeContainerLoot(CompoundTag blockEntity, ServerLevel world, BlockPos worldPos)
```

### Description
Implements the loot preview in place. It returns `UNCHANGED` when the tag already has `Items` or carries no usable loot reference, `FAILED` when the loot table id cannot be parsed or any `RuntimeException` escapes the fill/serialize path, and `MATERIALIZED` after `LootTable.fill` has populated a correctly sized `SimpleContainer`, the items have been serialized back into `Items`, and the loot reference keys have been removed. The recorded `LootTableSeed` is reused as the fill seed, so repeated exports of the same commit produce the same contents.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `blockEntity` | `CompoundTag` | Mutable block-entity tag that still carries `LootTable`/`LootTableSeed` or a `container_loot` component and has no `Items`; non-null. |
| `world` | `ServerLevel` | Server level supplying `reloadableRegistries().getLootTable` and the loot context; non-null. |
| `worldPos` | `BlockPos` | World position of the container; the loot origin is its block center. |

### Returns
`Result`  -  `UNCHANGED` when nothing was done, `MATERIALIZED` when items were written and the reference cleared, `FAILED` when the table could not be resolved or filled.

---

## containerSize

### Signature
```java
private static int containerSize(String blockEntityId)
```

### Description
Maps the block-entity id to the slot count used for the temporary `SimpleContainer`: `minecraft:hopper` 5, dispensers/droppers/crafters 9, furnaces/blast furnaces/smokers 3, `minecraft:brewing_stand` 5, `minecraft:chiseled_bookshelf` 6, `minecraft:decorated_pot` and `minecraft:jukebox` 1, and 27 for everything else. The counts mirror the real capacity of each container type so a full roll fits, and the 27-slot default covers chests, barrels, shulker boxes, and tags with no `id`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `blockEntityId` | `String` | Value of the tag's `id` key, or `""` when absent, which takes the 27-slot default. |

### Returns
`int`  -  number of slots for the temporary container.

---

## lootReference

### Signature
```java
@Nullable
private static LootReference lootReference(CompoundTag blockEntity)
```

### Description
Reads the loot reference, preferring the root keys: a non-blank `LootTable` string is paired with `LootTableSeed` (default `0L`). Otherwise it looks inside `components` for the `container_loot` data, taking `loot_table` and `seed`; a blank table id or an absent component yields `null`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `blockEntity` | `CompoundTag` | Block-entity tag to inspect; non-null. |

### Returns
`LootReference`  -  the resolved id and seed, or `null` when the tag carries no usable reference.

---

## containerLootComponent

### Signature
```java
@Nullable
private static CompoundTag containerLootComponent(CompoundTag components)
```

### Description
Returns the component data for container loot, accepting the namespaced `minecraft:container_loot` key first and the plain `container_loot` key as a fallback. Only a `CompoundTag` value is accepted; anything else yields `null`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `components` | `CompoundTag` | The block entity's `components` compound; non-null. |

### Returns
`CompoundTag`  -  the loot component data, or `null` when absent or of another tag type.

---

## stringValue

### Signature
```java
private static String stringValue(@Nullable Tag tag)
```

### Description
Null-safe string extraction used for `LootTable` and `loot_table`: a `null` tag or a tag that is not a string becomes `""`, so callers can test for a blank id without separate null handling.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `tag` | `Tag` | Tag to read, or `null`. |

### Returns
`String`  -  the string payload, or `""` when unavailable.

---

## removeLootReference

### Signature
```java
private static void removeLootReference(CompoundTag blockEntity)
```

### Description
Deletes `LootTable` and `LootTableSeed` from the root and, when a `components` compound exists, removes both `minecraft:container_loot` and `container_loot` from it. Clearing the reference is what stops the exported schematic from rolling new loot when it is placed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `blockEntity` | `CompoundTag` | Tag to clear in place; non-null. |

### Returns
`void`

---

## Result (enum)

### Signature
```java
public enum Result
```

### Description
Outcome of one `materializeContainerLoot` call, used by `LvcSemanticSchematicBuilder` to count materialized and failed containers:

- `UNCHANGED`  -  the tag already had `Items`, or no loot reference could be found; nothing was written.
- `MATERIALIZED`  -  the loot table was filled, `Items` was written, and the loot reference was removed.
- `FAILED`  -  the table id did not parse, or a `RuntimeException` occurred while resolving, filling, or serializing the table; the tag was not modified.

### Parameters
None.

### Returns
`Result`  -  the nested enum type; instances are the three constants.

---

## LootReference (record)

### Signature
```java
private record LootReference(String lootTableId, long seed)
```

### Description
Private carrier for the two values read from a block entity's loot reference: the raw table id string and the seed. It performs no validation  -  `lootReference` decides whether the id is usable  -  and its implicit accessors are `lootTableId()` and `seed()`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `lootTableId` | `String` | Raw loot table id, not yet parsed into an `Identifier`. |
| `seed` | `long` | Seed recorded with the reference, `0L` when the key is absent. |

### Returns
`LootReference` instance.

---

## See Also

- **Software Detailed Design:** [LvcLootTablePreview_SDD.md](./LvcLootTablePreview_SDD.md)
