# LvcChangeEntry

> **Software Detailed Documentation:** [LvcChangeEntry_SDD.md](./LvcChangeEntry_SDD.md)  
> **Source File:** [LvcChangeEntry.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/LvcChangeEntry.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [group](#group)
- [kind](#kind)
- [data](#data)
- [empty](#empty)
- [header](#header)
- [kindDisplayName](#kinddisplayname)
- [kindTextColor](#kindtextcolor)
- [mismatchCount](#mismatchcount)
- [mismatch](#mismatch)
- [inventoryPreview](#inventorypreview)
- [Type (Enum)](#type-enum)
- [See Also](#see-also)


## Usage

`LvcChangeEntry` is the immutable row model of the change viewer. [`GuiLvcChangeViewer`](../GuiLvcChangeViewer.md) and [`WidgetListLvcChangeViewerEntries`](WidgetListLvcChangeViewerEntries.md) build one entry per visible row — a column header, a spatial group, a kind subgroup, one aggregated verifier row, or a placeholder message — and [`WidgetLvcChangeViewerEntry`](WidgetLvcChangeViewerEntry.md) renders and hit-tests it. Rows are normally created through the static factories `group`, `kind`, `data`, `header`, and `empty`, which fill in the components appropriate to the row's `Type`; the public canonical constructor exists for direct construction and performs no validation. Callers read the components through the generated record accessors and call `mismatch()` or `inventoryPreview()` to obtain verifier data for a `DATA` row.

---

## Decomposition Diagram

Function-level call decomposition for `LvcChangeEntry.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `type` (`Type`)  -  Row discriminator that tells the renderer which components are meaningful. Non-null for every row the factories produce.
- `groupAnchor` (`@Nullable BlockPos`)  -  Anchor of the spatial group the row belongs to, copied from `Group.anchor()`. Set for `GROUP`, `KIND`, and `DATA` rows; `null` for `HEADER` and `EMPTY` rows, which do not belong to a group.
- `groupNumber` (`int`)  -  1-based display number of the group, taken from the caller's traversal order. Meaningful only with a group; the factories set `0` for rows that have no group.
- `kind` (`@Nullable Kind`)  -  Diff category of a `KIND` or `DATA` row; `null` for `GROUP`, `HEADER`, and `EMPTY` rows.
- `data` (`@Nullable Entry`)  -  Aggregated verifier row carried by a `DATA` row; `null` for every other row type. The row's `count` is this entry's `mismatch().count()`.
- `label` (`@Nullable String`)  -  Pre-translated display text, used by `GROUP` rows (the `gitmatica.gui.label.lvc_change_viewer.group` label with the group number) and `EMPTY` rows. `KIND` rows keep it `null` and translate from `kind` on demand; `DATA` and `HEADER` rows have no label.
- `count` (`int`)  -  Block count shown next to the row: the summed mismatch count of a `KIND` row, the single entry's count for a `DATA` row, and `0` for rows that carry no count.

---

## group

### Signature
```java
public static LvcChangeEntry group(Group<Entry> group, int groupNumber)
```

### Description
Builds the expandable header row for one spatial group: `Type.GROUP`, `group.anchor()` as `groupAnchor`, the given `groupNumber`, `null` `kind` and `data`, and `StringUtils.translate("gitmatica.gui.label.lvc_change_viewer.group", groupNumber)` as `label`. The count is `0`, because the group's totals are shown on its kind rows.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `group` | `Group<Entry>` | Spatial group whose anchor identifies the row; must be non-null. |
| `groupNumber` | `int` | 1-based number assigned by the list while walking the visible groups. |

### Returns
`LvcChangeEntry`  -  a `Type.GROUP` row anchored at the group.

---

## kind

### Signature
```java
public static LvcChangeEntry kind(Group<Entry> group, int groupNumber, Kind kind)
```

### Description
Builds a subgroup header: `Type.KIND`, the group's anchor and number, the given `kind`, `null` `data` and `label`, and `mismatchCount(group, kind)` as `count`. The label is left null on purpose; the renderer calls `kindDisplayName(kind)` so the translation is resolved at draw time.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `group` | `Group<Entry>` | Owning spatial group; must be non-null. |
| `groupNumber` | `int` | 1-based number of the owning group. |
| `kind` | `Kind` | Diff category of the subgroup; must be non-null. |

### Returns
`LvcChangeEntry`  -  a `Type.KIND` row for that group and category.

---

## data

### Signature
```java
public static LvcChangeEntry data(Group<Entry> group, int groupNumber, Kind kind, Entry data)
```

### Description
Builds the leaf row for one aggregated verifier entry: `Type.DATA`, the group's anchor and number, the given `kind` and `data`, a `null` label, and `data.mismatch().count()` as `count`. Dereferencing the entry means a null `data` fails with `NullPointerException` here rather than later during rendering.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `group` | `Group<Entry>` | Owning spatial group; used only for its anchor. |
| `groupNumber` | `int` | 1-based number of the owning group. |
| `kind` | `Kind` | Diff category the entry was grouped under. |
| `data` | `Entry` | Aggregated verifier row; must be non-null and carry a mismatch. |

### Returns
`LvcChangeEntry`  -  a `Type.DATA` row carrying the verifier entry.

---

## empty

### Signature
```java
public static LvcChangeEntry empty(String label)
```

### Description
Builds a placeholder row shown when the viewer has nothing to list: `Type.EMPTY`, no anchor, `groupNumber` `0`, `null` `kind` and `data`, the supplied label, and count `0`. `WidgetListLvcChangeViewerEntries` passes the already-translated `gitmatica.gui.label.lvc_change_viewer.empty_category` text.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `label` | `String` | Message drawn in place of the list contents; stored as given. |

### Returns
`LvcChangeEntry`  -  a `Type.EMPTY` placeholder row.

---

## header

### Signature
```java
public static LvcChangeEntry header()
```

### Description
Builds the column-header row used by `WidgetListLvcChangeViewerEntries.createHeaderWidget`: `Type.HEADER` with every other component null or `0`. The renderer draws the column titles for this row instead of data, and it is only created when the remaining list height still fits one row.

### Parameters
None.

### Returns
`LvcChangeEntry`  -  a `Type.HEADER` row with no payload.

---

## kindDisplayName

### Signature
```java
public static String kindDisplayName(Kind kind)
```

### Description
Maps each `Kind` to its translation key and resolves it with `StringUtils.translate`:

| Kind | Translation key |
|------|-----------------|
| `INVENTORIES_CHANGED` | `gitmatica.gui.label.lvc_change_viewer.inventories` |
| `BLOCKS_ADDED` | `gitmatica.gui.label.lvc_change_viewer.added` |
| `BLOCKS_REMOVED` | `gitmatica.gui.label.lvc_change_viewer.removed` |
| `BLOCKS_CHANGED` | `gitmatica.gui.label.lvc_change_viewer.changed_blocks` |
| `BLOCKSTATE_CHANGED` | `gitmatica.gui.label.lvc_change_viewer.changed_states` |

The `switch` expression covers every constant and has no `default`, so adding a `Kind` breaks compilation here instead of producing a blank label.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `kind` | `Kind` | Category to translate; must be non-null. |

### Returns
`String`  -  the translated subgroup title.

---

## kindTextColor

### Signature
```java
public static int kindTextColor(Kind kind)
```

### Description
Maps each `Kind` to the verifier mismatch type it represents — `INVENTORIES_CHANGED` and `BLOCKSTATE_CHANGED` to `WRONG_STATE`, `BLOCKS_ADDED` to `EXTRA`, `BLOCKS_REMOVED` to `MISSING`, `BLOCKS_CHANGED` to `WRONG_BLOCK` — reads that type's colour from `LvcTrackingOverlayService.semanticTrackingMismatchColor`, and returns it as an ARGB `int` with the alpha channel forced opaque by `| 0xFF000000`. This ties the change viewer's text colours to the overlay colours used in the world.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `kind` | `Kind` | Category whose colour is requested; must be non-null. |

### Returns
`int`  -  opaque ARGB colour for the category.

---

## mismatchCount

### Signature
```java
public static int mismatchCount(Group<Entry> group, Kind kind)
```

### Description
Iterates `group.entries(kind)` and sums `entry.mismatch().count()`, so a kind row shows the total number of mismatched blocks or stacks in that group and category. An empty subgroup returns `0`; a null entry or a null mismatch inside the list fails with `NullPointerException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `group` | `Group<Entry>` | Group whose entries are summed; must be non-null. |
| `kind` | `Kind` | Category to sum. |

### Returns
`int`  -  summed mismatch count for the category.

---

## mismatch

### Signature
```java
@Nullable
public BlockMismatch mismatch()
```

### Description
Returns `data.mismatch()` when the row carries an `Entry`, and `null` for every other row type. This is the accessor the renderer uses to decide whether a row can show block states or an inventory preview, so it is safe to call on any row.

### Parameters
None.

### Returns
`BlockMismatch`  -  the row's verifier mismatch, or `null` when the row has no `data`.

---

## inventoryPreview

### Signature
```java
@Nullable
public VerifierInventoryPreview inventoryPreview()
```

### Description
Returns an inventory preview only for a `Type.DATA` row whose `kind` is `Kind.INVENTORIES_CHANGED` and whose `mismatch()` is non-null; for every other row it returns `null` without touching `VerifierMismatchMetadata`. The preview itself comes from `VerifierMismatchMetadata.inventoryPreview(mismatch)`, which is a synchronized registry lookup and returns `null` when no inventory details were recorded for that mismatch.

### Parameters
None.

### Returns
`VerifierInventoryPreview`  -  the recorded before/after preview, or `null` when the row is not an inventory change or no details were registered.

---

## Type (Enum)

### Signature
```java
public enum Type
```

### Description
Row discriminator read by [`WidgetLvcChangeViewerEntry`](WidgetLvcChangeViewerEntry.md) and by [`GuiLvcChangeViewer`](../GuiLvcChangeViewer.md) when it normalizes selection and expansion state. The constants have no fields or methods; the meaning of the other six record components depends on which one is set.

| Constant | Meaning |
|----------|---------|
| `HEADER` | Column-title row at the top of the list; no other component is set. |
| `GROUP` | Expandable row for one spatial group, labelled from `groupNumber`. |
| `KIND` | Expandable subgroup row under a group, labelled from `kind`. |
| `DATA` | Leaf row carrying one aggregated `Entry`. |
| `EMPTY` | Placeholder row whose `label` is shown when no groups are visible. |

### Parameters
None.

### Returns
`Type`  -  the enum type used as the row discriminator.

---

## See Also

- **Software Detailed Design:** [LvcChangeEntry_SDD.md](./LvcChangeEntry_SDD.md)
