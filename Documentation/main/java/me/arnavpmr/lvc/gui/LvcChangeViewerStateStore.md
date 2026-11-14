# LvcChangeViewerStateStore

> **Software Detailed Documentation:** [LvcChangeViewerStateStore_SDD.md](./LvcChangeViewerStateStore_SDD.md)  
> **Source File:** [LvcChangeViewerStateStore.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcChangeViewerStateStore.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [selections](#selections)
- [saveSelections](#saveselections)
- [expansion](#expansion)
- [saveExpansion](#saveexpansion)
- [filter](#filter)
- [saveFilter](#savefilter)
- [inventoryPreviewSelections](#inventorypreviewselections)
- [saveInventoryPreviewSelections](#saveinventorypreviewselections)
- [clearInventoryPreviewSelections](#clearinventorypreviewselections)
- [See Also](#see-also)


## Usage

`LvcChangeViewerStateStore` keeps the transient UI state of the Change Viewer tied to the `SchematicVerifier` that owns it: selected entries, expanded groups and kinds, the active filter, and the inventory-preview selection. `GuiLvcChangeViewer` holds the only instance (`SAVED_STATE`) and reads the getters when a screen is constructed and writes the setters whenever the user changes that state, so closing and reopening the viewer for the same placement restores the previous view. Every backing map is a `WeakHashMap`, so the saved state is released when the last screen closes and the verifier is no longer referenced; callers must therefore pass the same verifier instance they saved with. The nested `Expansion<G>` record is the immutable expansion snapshot: its compact constructor copies both maps with `Map.copyOf`.

---

## Decomposition Diagram

Function-level call decomposition for `LvcChangeViewerStateStore.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/LvcChangeViewerStateStore.java
skinparam packageStyle rectangle

rectangle "LvcChangeViewerStateStore.java" <<FileLevel>> as file_LvcChangeViewerStateStore {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcChangeViewerStateStore {
    component "LvcChangeViewerStateStore.java::<b>clearInventoryPreviewSelections()</b>" <<FunctionLevel>> as m_1
    component "LvcChangeViewerStateStore.java::<b>expansion()</b>" <<FunctionLevel>> as m_2
    component "LvcChangeViewerStateStore.java::<b>filter()</b>" <<FunctionLevel>> as m_3
    component "LvcChangeViewerStateStore.java::<b>inventoryPreviewSelections()</b>" <<FunctionLevel>> as m_4
    component "LvcChangeViewerStateStore.java::<b>saveExpansion()</b>" <<FunctionLevel>> as m_5
    component "LvcChangeViewerStateStore.java::<b>saveFilter()</b>" <<FunctionLevel>> as m_6
    component "LvcChangeViewerStateStore.java::<b>saveInventoryPreviewSelections()</b>" <<FunctionLevel>> as m_7
    component "LvcChangeViewerStateStore.java::<b>saveSelections()</b>" <<FunctionLevel>> as m_8
    component "LvcChangeViewerStateStore.java::<b>selections()</b>" <<FunctionLevel>> as m_9
  }
}

cloud "of()" as ext_2
cloud "put()" as ext_3
cloud "remove()" as ext_1

m_1 --> ext_1
m_4 --> ext_2
m_5 --> ext_3
m_6 --> ext_3
m_7 --> ext_1
m_7 --> ext_3
m_8 --> ext_3
@enduml
```

PlantUML sources: [light theme](LvcChangeViewerStateStore_decomposition_light.puml) · [dark theme](LvcChangeViewerStateStore_decomposition_dark.puml)

---

## Fields

- `selections` (`Map<K, Set<E>>`)  -  Weak-keyed map from owner to the immutable selection snapshot written by `saveSelections`; never cleared explicitly.
- `expansions` (`Map<K, Expansion<G>>`)  -  Weak-keyed map from owner to the immutable group/kind expansion snapshot written by `saveExpansion`.
- `filters` (`Map<K, F>`)  -  Weak-keyed map from owner to the last filter written by `saveFilter`.
- `inventoryPreviewSelections` (`Map<K, List<E>>`)  -  Weak-keyed map from owner to the immutable inventory-preview list; the entry is removed when the list is saved empty or dropped by `clearInventoryPreviewSelections`.

---

## selections

### Signature
```java
Set<E> selections(K owner)
```

### Description
Reads the saved selection snapshot for `owner`. Returns `null` when nothing has been saved for that owner, which is how `GuiLvcChangeViewer.restoreSelections` decides that there is nothing to restore.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `owner` | `K` | Verifier that owns the saved state; the same instance previously passed to `saveSelections`. |

### Returns
`Set<E>`  -  immutable selection snapshot, or `null` when none exists.

---

## saveSelections

### Signature
```java
void saveSelections(K owner, Set<E> selectedEntries)
```

### Description
Stores `Set.copyOf(selectedEntries)` for `owner`, replacing any previous snapshot. The defensive copy means later mutation of the viewer's live selection set cannot alter the saved state; a `null` set fails in `Set.copyOf` with `NullPointerException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `owner` | `K` | Verifier the state belongs to; used as the weak key. |
| `selectedEntries` | `Set<E>` | Current selection; must be non-null and free of null elements. |

### Returns
`void`

---

## expansion

### Signature
```java
Expansion<G> expansion(K owner)
```

### Description
Returns the saved `Expansion` for `owner`, or `null` if the viewer never saved expansion state for it. `GuiLvcChangeViewer.restoreExpansionState` iterates the returned maps and ignores group keys that are not `BlockPos` instances.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `owner` | `K` | Verifier whose expansion state is requested. |

### Returns
`Expansion<G>`  -  saved snapshot, or `null` when none exists.

---

## saveExpansion

### Signature
```java
void saveExpansion(K owner, Map<?, Boolean> groups, Map<G, Boolean> kinds)
```

### Description
Wraps the two maps in a new `Expansion`, whose compact constructor copies them with `Map.copyOf`, and stores it for `owner`. `GuiLvcChangeViewer` passes its mutable `groupExpanded` (keyed by `BlockPos`) and `kindExpanded` (keyed by `GroupKindKey`) maps, so the snapshot is isolated from later toggles.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `owner` | `K` | Verifier the state belongs to. |
| `groups` | `Map<?, Boolean>` | Group expansion flags keyed by group anchor; must be non-null. |
| `kinds` | `Map<G, Boolean>` | Kind expansion flags; must be non-null. |

### Returns
`void`

---

## filter

### Signature
```java
F filter(K owner, F defaultFilter)
```

### Description
Returns the saved filter for `owner`, or `defaultFilter` when no filter has been saved. `GuiLvcChangeViewer` passes `ChangeFilter.ALL`, so a fresh viewer starts unfiltered.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `owner` | `K` | Verifier whose filter is requested. |
| `defaultFilter` | `F` | Value returned when nothing is saved; may be `null` for this lookup. |

### Returns
`F`  -  saved filter or `defaultFilter`.

---

## saveFilter

### Signature
```java
void saveFilter(K owner, F filter)
```

### Description
Stores `filter` for `owner`, replacing any previous value. The value is only evicted when the weak key is collected, so the filter survives closing the Change Viewer.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `owner` | `K` | Verifier the filter belongs to. |
| `filter` | `F` | Filter to remember. |

### Returns
`void`

---

## inventoryPreviewSelections

### Signature
```java
List<E> inventoryPreviewSelections(K owner)
```

### Description
Returns the saved inventory-preview selection list for `owner`, or the immutable empty list `List.of()` when nothing is saved, so callers such as `GuiLvcChangeViewer` can copy it without a null check.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `owner` | `K` | Verifier whose preview selections are requested. |

### Returns
`List<E>`  -  saved list, or an empty immutable list.

---

## saveInventoryPreviewSelections

### Signature
```java
void saveInventoryPreviewSelections(K owner, List<E> selectedEntries)
```

### Description
Stores an immutable `List.copyOf` copy for `owner`, or removes the entry entirely when the list is empty so an empty preview is indistinguishable from no saved preview. `GuiLvcChangeViewer.pruneInventoryPreviewSelections` calls this after it prunes the live list.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `owner` | `K` | Verifier the preview selections belong to. |
| `selectedEntries` | `List<E>` | Current preview selection; must be non-null and free of null elements. |

### Returns
`void`

---

## clearInventoryPreviewSelections

### Signature
```java
void clearInventoryPreviewSelections(K owner)
```

### Description
Drops any saved inventory-preview list for `owner`. `GuiLvcChangeViewer.finishOverlaySwitch` calls it for the outgoing verifier so preview selections never carry over to a different overlay placement.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `owner` | `K` | Verifier whose preview selections are discarded. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcChangeViewerStateStore_SDD.md](./LvcChangeViewerStateStore_SDD.md)
