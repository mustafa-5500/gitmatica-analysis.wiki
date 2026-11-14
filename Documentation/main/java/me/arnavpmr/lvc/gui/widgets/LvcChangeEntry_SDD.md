# LvcChangeEntry — Software Detailed Design

> **API Documentation:** [LvcChangeEntry.md](./LvcChangeEntry.md)  
> **Source File:** [LvcChangeEntry.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/LvcChangeEntry.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. `group()`](#5-group)
- [6. `kind()`](#6-kind)
- [7. `data()`](#7-data)
- [8. `empty()`](#8-empty)
- [9. `header()`](#9-header)
- [10. `kindDisplayName()`](#10-kinddisplayname)
- [11. `kindTextColor()`](#11-kindtextcolor)
- [12. `mismatchCount()`](#12-mismatchcount)
- [13. `mismatch()`](#13-mismatch)
- [14. `inventoryPreview()`](#14-inventorypreview)
- [15. `Type` (enum)](#15-type-enum)


## Usage

Rows are produced on the client thread by [`WidgetListLvcChangeViewerEntries`](WidgetListLvcChangeViewerEntries.md) every time the change viewer rebuilds its entry list: `refreshBrowserEntries` walks the spatial groups returned by [`GuiLvcChangeViewer`](../GuiLvcChangeViewer.md), calls `group`, `kind`, and `data` while flattening the expanded tree, and falls back to `empty` when no group is visible. `header()` is used once by `createHeaderWidget`. The resulting rows are read by [`WidgetLvcChangeViewerEntry`](WidgetLvcChangeViewerEntry.md) for rendering and by `GuiLvcChangeViewer` for selection and expansion bookkeeping, where they are stored in `Set<LvcChangeEntry>` and `List<LvcChangeEntry>`. Instances are immutable value objects with no lifecycle, no thread affinity, and no reference to a repository, world, or task.

---

## 1. Overview

`LvcChangeEntry` is the view model that separates the change viewer's data layer from its rendering. The diff layer produces `Group<Entry>` objects (spatial clusters of aggregated verifier rows); the GUI needs a flat, uniform list of rows in which groups and categories can be expanded, selected, sorted, and drawn by one widget class. This record is that uniform row: seven components cover the three data-bearing row types plus the header and placeholder rows, and the static factories guarantee that each row type only fills the components that make sense for it.

The invariants are conventional rather than enforced. `GROUP`, `KIND`, and `DATA` rows always carry a `groupAnchor` and a 1-based `groupNumber`; `KIND` and `DATA` rows always carry a `kind`; only `DATA` rows carry `data`, and their `count` is that entry's `mismatch().count()`. `HEADER` and `EMPTY` rows carry no anchor, no group number, and no kind. The canonical constructor is public and validates nothing, so hand-built rows can violate these rules; the factories are the intended path.

Because the type is a record, `equals`/`hashCode` cover all seven components. The viewer's selection sets therefore treat structurally identical rows as the same row, which is what allows the list rebuild to reconstruct rows and keep prior selections valid. The type deliberately pulls in no GUI or rendering classes from Minecraft — only `BlockPos` — and no JGit types, so it can be constructed by tests as well as by the screen.

Nested types:

- `Type`  -  public enum discriminator with five constants: `HEADER`, `GROUP`, `KIND`, `DATA`, `EMPTY`.

---

## Decomposition Diagram

Function-level call decomposition for `LvcChangeEntry.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/widgets/LvcChangeEntry.java
skinparam packageStyle rectangle

rectangle "LvcChangeEntry.java" <<FileLevel>> as file_LvcChangeEntry {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcChangeEntry {
    component "LvcChangeEntry.java::<b>LvcChangeEntry()</b>" <<FunctionLevel>> as m_1
    component "LvcChangeEntry.java::<b>data()</b>" <<FunctionLevel>> as m_2
    component "LvcChangeEntry.java::<b>empty()</b>" <<FunctionLevel>> as m_3
    component "LvcChangeEntry.java::<b>group()</b>" <<FunctionLevel>> as m_4
    component "LvcChangeEntry.java::<b>header()</b>" <<FunctionLevel>> as m_5
    component "LvcChangeEntry.java::<b>inventoryPreview()</b>" <<FunctionLevel>> as m_6
    component "LvcChangeEntry.java::<b>kind()</b>" <<FunctionLevel>> as m_7
    component "LvcChangeEntry.java::<b>kindDisplayName()</b>" <<FunctionLevel>> as m_8
    component "LvcChangeEntry.java::<b>kindTextColor()</b>" <<FunctionLevel>> as m_9
    component "LvcChangeEntry.java::<b>mismatch()</b>" <<FunctionLevel>> as m_10
    component "LvcChangeEntry.java::<b>mismatchCount()</b>" <<FunctionLevel>> as m_11
  }
}

cloud "count()" as ext_1
cloud "entries()" as ext_3
cloud "semanticTrackingMismatchColor()" as ext_2

m_1 <--> m_4
m_1 <--> m_1
m_1 <--> m_7
m_1 <--> m_8
m_1 <--> m_11
m_1 <--> m_2
m_1 <--> m_10
m_1 --> ext_1
m_1 <--> m_3
m_1 <--> m_5
m_1 <--> m_9
m_1 --> ext_2
m_1 --> ext_3
m_1 <--> m_6
m_2 <--> m_1
m_2 <--> m_10
m_2 --> ext_1
m_3 <--> m_1
m_4 <--> m_1
m_5 <--> m_1
m_6 <--> m_10
m_6 <--> m_6
m_7 <--> m_1
m_7 <--> m_8
m_7 <--> m_11
m_9 --> ext_2
m_10 <--> m_10
m_11 --> ext_3
m_11 <--> m_10
m_11 --> ext_1
@enduml
```

PlantUML sources: [light theme](LvcChangeEntry_decomposition_light.puml) · [dark theme](LvcChangeEntry_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui.widgets;
```

```java
import javax.annotation.Nullable;
import net.minecraft.core.BlockPos;
import me.arnavpmr.lvc.diff.LvcSpatialDiffGroups.Group;
import me.arnavpmr.lvc.diff.LvcSpatialDiffGroups.Kind;
import me.arnavpmr.lvc.diff.LvcVerifierDiffGroups.Entry;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayService;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier.BlockMismatch;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier.MismatchType;
import fi.dy.masa.malilib.util.StringUtils;
import me.arnavpmr.lvc.integration.litematica.verifier.VerifierInventoryPreview;
import me.arnavpmr.lvc.integration.litematica.verifier.VerifierMismatchMetadata;
```

- `javax.annotation.Nullable`  -  documents the components and lookups that are absent on some row types.
- `BlockPos`  -  the group anchor coordinate.
- `Group` / `Kind`  -  the spatial grouping types the factories read and index.
- `Entry`  -  the aggregated verifier row carried by `DATA` rows.
- `LvcTrackingOverlayService`  -  supplies the semantic mismatch colour used by `kindTextColor`.
- `BlockMismatch` / `MismatchType`  -  the verifier row type carried by `DATA` rows, and the enum key used to look up its colour.
- `StringUtils`  -  translation of the group number and kind labels.
- `VerifierInventoryPreview` / `VerifierMismatchMetadata`  -  the inventory preview returned for inventory-change rows.

---

## 3. Class Declaration

```java
public record LvcChangeEntry(Type type, @Nullable BlockPos groupAnchor, int groupNumber,
                             @Nullable Kind kind, @Nullable Entry data,
                             @Nullable String label, int count)
{
```

A public record with seven components and no explicit constructor, so the compiler-generated canonical constructor stores every component verbatim and performs no validation or defensive copying. `BlockPos` is already immutable, `BlockPos`/`Kind`/`Entry` may be null by contract, and `type` is expected non-null but not checked. The class is final by virtue of being a record, implements no interfaces, and adds ten methods — five static factories, three static helpers, and two instance lookups — plus the nested `Type` enum.

---

## 4. Instance Fields

```java
Type type;
@Nullable BlockPos groupAnchor;
int groupNumber;
@Nullable Kind kind;
@Nullable Entry data;
@Nullable String label;
int count;
```

| Field | Type | Description |
|-------|------|-------------|
| `type` | `Type` | Row discriminator; read by the renderer and by the selection normalizer to branch on row behaviour. |
| `groupAnchor` | `BlockPos` | Anchor of the owning spatial group, copied from `Group.anchor()`; null for `HEADER` and `EMPTY`. Used as the expansion key for groups. |
| `groupNumber` | `int` | 1-based group number assigned during the flattening walk; `0` for rows without a group. |
| `kind` | `Kind` | Diff category of `KIND` and `DATA` rows; null otherwise. |
| `data` | `Entry` | Aggregated verifier row of a `DATA` row; null otherwise. |
| `label` | `String` | Pre-translated text for `GROUP` and `EMPTY` rows; null for `KIND`, `DATA`, and `HEADER`. |
| `count` | `int` | Displayed count: summed mismatches for `KIND`, one entry's count for `DATA`, `0` elsewhere. |

---

## 5. `group()`

```java
public static LvcChangeEntry group(Group<Entry> group, int groupNumber)
```

Creates a `Type.GROUP` row whose anchor is `group.anchor()`, whose `groupNumber` is the caller-supplied display number, and whose `kind` and `data` are null. The label is computed eagerly with `StringUtils.translate("gitmatica.gui.label.lvc_change_viewer.group", groupNumber)`, so the row carries the final "group N" text, and the count is `0` because totals belong to the kind rows beneath it. The group's entry map is not retained, only its anchor.

---

## 6. `kind()`

```java
public static LvcChangeEntry kind(Group<Entry> group, int groupNumber, Kind kind)
```

Creates a `Type.KIND` row for one category of one group: anchor and number are copied from the group, `kind` is stored, and `data` stays null. The count is computed immediately by `mismatchCount(group, kind)`, which sums the `count()` of every aggregated entry in that category, so the number reflects the group rather than the whole verifier. The label is left null because `kindDisplayName(kind)` resolves it at draw time.

---

## 7. `data()`

```java
public static LvcChangeEntry data(Group<Entry> group, int groupNumber, Kind kind, Entry data)
```

Creates a `Type.DATA` leaf row: anchor and number from the group, the given `kind` and `data`, no label, and `data.mismatch().count()` as the count. This is the only factory that can throw during construction for a reason other than a null group — a null `data` or an entry whose mismatch is null fails with `NullPointerException` while the count is evaluated. The row keeps the `Entry` so callers can reach `positions()` and the representative mismatch.

---

## 8. `empty()`

```java
public static LvcChangeEntry empty(String label)
```

Creates a `Type.EMPTY` placeholder with no anchor, `groupNumber` `0`, null `kind` and `data`, and the supplied label, which is stored as-is and not translated here. `WidgetListLvcChangeViewerEntries.refreshBrowserEntries` uses it with the translated `gitmatica.gui.label.lvc_change_viewer.empty_category` text when the current filters hide every group.

---

## 9. `header()`

```java
public static LvcChangeEntry header()
```

Creates the `Type.HEADER` column-title row with `null` for every nullable component and `0` for the number and count. It is built by `WidgetListLvcChangeViewerEntries.createHeaderWidget` and only when the remaining viewport height still fits one row, so the header disappears rather than overlapping entries in a very short list. Rendering of the titles is entirely the widget's responsibility.

---

## 10. `kindDisplayName()`

```java
public static String kindDisplayName(Kind kind)
```

Switches over the five `Kind` constants to pick a translation key and returns `StringUtils.translate(key)`: `INVENTORIES_CHANGED` → `gitmatica.gui.label.lvc_change_viewer.inventories`, `BLOCKS_ADDED` → `.added`, `BLOCKS_REMOVED` → `.removed`, `BLOCKS_CHANGED` → `.changed_blocks`, `BLOCKSTATE_CHANGED` → `.changed_states`. The `switch` expression has no `default`, so a new constant is a compile error rather than a silently unlabelled row. A null `kind` throws `NullPointerException` inside the switch.

---

## 11. `kindTextColor()`

```java
public static int kindTextColor(Kind kind)
```

Maps the category to the verifier mismatch type whose colour represents it — `INVENTORIES_CHANGED` and `BLOCKSTATE_CHANGED` to `MismatchType.WRONG_STATE`, `BLOCKS_ADDED` to `EXTRA`, `BLOCKS_REMOVED` to `MISSING`, `BLOCKS_CHANGED` to `WRONG_BLOCK` — and then calls `LvcTrackingOverlayService.semanticTrackingMismatchColor(mismatchType)`, a pure static lookup that follows the same enum with its own `default` fallback. The returned `Color4f` is converted with `.intValue` and forced opaque with `| 0xFF000000`, producing an ARGB `int` suitable for `drawString`. Alpha is intentionally discarded so category text stays readable against the row background.

---

## 12. `mismatchCount()`

```java
public static int mismatchCount(Group<Entry> group, Kind kind)
```

Iterates the immutable list returned by `group.entries(kind)` and accumulates `entry.mismatch().count()`. The sum is a block/stack total rather than a row count, matching the verifier's own `count` semantics, and an empty or absent category contributes `0`. Null elements in the list, or an entry with a null mismatch, throw `NullPointerException`; the caller is expected to pass a group built by the diff layer, which never produces either.

---

## 13. `mismatch()`

```java
@Nullable
public BlockMismatch mismatch()
```

Returns `this.data != null ? this.data.mismatch() : null`. It is the null-safe accessor for every row type: `GROUP`, `KIND`, `HEADER`, and `EMPTY` rows answer null, while a `DATA` row returns its representative verifier row. Rendering uses it to decide whether block-state or inventory details can be shown.

---

## 14. `inventoryPreview()`

```java
@Nullable
public VerifierInventoryPreview inventoryPreview()
```

Gates the inventory lookup on three conditions — `type == Type.DATA`, `kind == Kind.INVENTORIES_CHANGED`, and `mismatch() != null` — then returns `VerifierMismatchMetadata.inventoryPreview(mismatch)`. That registry method is `synchronized`, because inventory details are recorded during capture/verification on another code path, and it returns null when no details exist for the mismatch, so the method can legitimately return null even for an inventory row. No metadata is created or cached here; the row is a pure reader.

---

## 15. `Type` (enum)

```java
public enum Type
{
    HEADER,
    GROUP,
    KIND,
    DATA,
    EMPTY
}
```

Public nested enum used as the row discriminator. The constants carry no fields and no methods; `WidgetLvcChangeViewerEntry` and `GuiLvcChangeViewer` compare against them to decide indentation, expand/collapse behaviour, selection cascades, and header rendering. Declaration order is not used for sorting or iteration here, unlike `LvcSpatialDiffGroups.Kind`, so it carries no behavioural meaning.

| Constant | Meaning |
|----------|---------|
| `HEADER` | Column titles; no payload components. |
| `GROUP` | Expandable group row; uses `groupAnchor`, `groupNumber`, `label`. |
| `KIND` | Expandable category row; uses `groupAnchor`, `groupNumber`, `kind`, `count`. |
| `DATA` | Leaf verifier row; uses `groupAnchor`, `groupNumber`, `kind`, `data`, `count`. |
| `EMPTY` | Placeholder row; uses `label` only. |
