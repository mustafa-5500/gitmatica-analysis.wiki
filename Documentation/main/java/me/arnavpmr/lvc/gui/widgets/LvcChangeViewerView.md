# LvcChangeViewerView

> **Software Detailed Documentation:** [LvcChangeViewerView_SDD.md](./LvcChangeViewerView_SDD.md)  
> **Source File:** [LvcChangeViewerView.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/LvcChangeViewerView.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [spatialGroups](#spatialgroups)
- [isGroupVisible](#isgroupvisible)
- [isGroupExpanded](#isgroupexpanded)
- [isKindExpanded](#iskindexpanded)
- [isKindVisible](#iskindvisible)
- [toggleExpanded](#toggleexpanded)
- [verifier](#verifier)
- [hideMismatch](#hidemismatch)
- [lockedInventoryPreview](#lockedinventorypreview)
- [See Also](#see-also)


## Usage

`LvcChangeViewerView` is the contract the change-viewer widgets use to read and act on their owning screen. [`GuiLvcChangeViewer`](../GuiLvcChangeViewer.md) implements it and passes `this` to `WidgetListLvcChangeViewerEntries`, which flattens `spatialGroups()` into group, kind and data rows and uses the visibility/expansion queries to decide what to render. `WidgetLvcChangeViewerEntry` calls `toggleExpanded` from the disclosure arrows and `hideMismatch` from its hide button. All methods are expected to be called on the client render thread, and the `Group` and `Entry` objects handed to them must come from the implementation's own `spatialGroups()` (or `LvcVerifierDiffGroups.build`) rather than being constructed by callers.

---

## Decomposition Diagram

Function-level call decomposition for `LvcChangeViewerView.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/widgets/LvcChangeViewerView.java
skinparam packageStyle rectangle

rectangle "LvcChangeViewerView.java" <<FileLevel>> as file_LvcChangeViewerView {
}

@enduml
```

PlantUML sources: [light theme](LvcChangeViewerView_decomposition_light.puml) · [dark theme](LvcChangeViewerView_decomposition_dark.puml)

---

## spatialGroups

### Signature
```java
List<Group<Entry>> spatialGroups();
```

### Description
Returns the current snapshot of spatially connected mismatch groups, built by [`LvcVerifierDiffGroups`](../../diff/LvcVerifierDiffGroups.md) and cached by the screen. The list is ordered as built; consumers must treat it and the per-group `Entry` lists as read-only.

### Parameters
None.

### Returns
Immutable `List<Group<Entry>>`; empty when no verifier results have been loaded yet or after the screen reset its state.

---

## isGroupVisible

### Signature
```java
boolean isGroupVisible(Group<Entry> group);
```

### Description
Reports whether any kind in `group` passes `isKindVisible` and has at least one entry. The list widget uses it to skip groups that the active category filter removed entirely.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `group` | `Group<Entry>` | A group from `spatialGroups()`; must not be null. |

### Returns
`true` if the group has at least one non-empty, visible kind; `false` otherwise.

---

## isGroupExpanded

### Signature
```java
boolean isGroupExpanded(BlockPos groupAnchor);
```

### Description
Reads the per-group disclosure state keyed by the group's anchor position. The implementation defaults to `true`, so a group without stored state renders expanded.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `groupAnchor` | `BlockPos` | Anchor of a group from `spatialGroups()`; must not be null. |

### Returns
`true` when the group's kind rows are shown, `false` when collapsed.

---

## isKindExpanded

### Signature
```java
boolean isKindExpanded(BlockPos groupAnchor, Kind kind);
```

### Description
Reads the disclosure state of one kind row inside a group. The implementation keeps this in a map keyed by group anchor plus kind and defaults to `false` for keys it has never seen; when a group is first built, each kind is pre-seeded with `mismatchCount(group, kind) > 0`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `groupAnchor` | `BlockPos` | Anchor of the owning group; must not be null. |
| `kind` | `Kind` | Kind row to query; must not be null. |

### Returns
`true` when the kind's data entries are shown, `false` when collapsed.

---

## isKindVisible

### Signature
```java
boolean isKindVisible(Kind kind);
```

### Description
Reports whether `kind` survives the active category filter. The list widget checks it before adding a kind row and `isGroupVisible` folds it into the group decision; filtering does not change the group data itself.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `kind` | `Kind` | Kind to test; must not be null. |

### Returns
`true` if the current filter includes the kind, `false` if it is filtered out.

---

## toggleExpanded

### Signature
```java
void toggleExpanded(LvcChangeEntry entry);
```

### Description
Flips the disclosure state of a `GROUP` or `KIND` row and refreshes the list; the implementation persists the new state and ignores `HEADER`, `DATA` and `EMPTY` entries as well as rows with a null anchor or kind.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `entry` | `LvcChangeEntry` | The row whose disclosure arrow was clicked; must not be null. |

### Returns
`void`

---

## verifier

### Signature
```java
SchematicVerifier verifier();
```

### Description
Returns the Litematica verifier backing the screen, which is also the source of the groups and mismatch records. Widgets use it for sort criteria and mismatch metadata lookups.

### Parameters
None.

### Returns
The current `SchematicVerifier`; never null while the screen is open.

---

## hideMismatch

### Signature
```java
void hideMismatch(BlockMismatch mismatch);
```

### Description
Asks the implementation to hide one mismatch through the Gitmatica verifier extension, after which the screen rebuilds its groups so the hidden entry disappears from the list.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mismatch` | `BlockMismatch` | A mismatch obtained from an entry's `mismatch()`; the caller is responsible for not passing null. |

### Returns
`void`

---

## lockedInventoryPreview

### Signature
```java
@Nullable
VerifierInventoryPreview lockedInventoryPreview();
```

### Description
Returns the inventory comparison pinned by the current selection, if any. While a preview is locked the list widget renders it instead of the hovered-entry tooltip and suppresses hover rendering; the implementation walks its recent selections and returns the newest non-null [`VerifierInventoryPreview`](../../integration/litematica/verifier/VerifierInventoryPreview.md), which only data rows under `INVENTORIES_CHANGED` can produce.

### Parameters
None.

### Returns
The locked `VerifierInventoryPreview`, or `null` when no selected entry has an inventory preview.

---

## See Also

- **Software Detailed Design:** [LvcChangeViewerView_SDD.md](./LvcChangeViewerView_SDD.md)
