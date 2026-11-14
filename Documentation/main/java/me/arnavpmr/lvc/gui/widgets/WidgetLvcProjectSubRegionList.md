# WidgetLvcProjectSubRegionList

> **Software Detailed Documentation:** [WidgetLvcProjectSubRegionList_SDD.md](./WidgetLvcProjectSubRegionList_SDD.md)  
> **Source File:** [WidgetLvcProjectSubRegionList.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcProjectSubRegionList.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [WidgetLvcProjectSubRegionList (Constructor)](#widgetlvcprojectsubregionlist-constructor)
- [getEditorGui](#geteditorgui)
- [getAllEntries](#getallentries)
- [getComparator](#getcomparator)
- [getEntryStringsForFilter](#getentrystringsforfilter)
- [createListEntryWidget](#createlistentrywidget)
- [See Also](#see-also)


## Usage

`WidgetLvcProjectSubRegionList` is the searchable sub-region list of the LVC project editor. `GuiLvcProjectEditor.createListWidget` constructs it with the manifest regions of the current editor state (or an empty list when the state failed to load) and passes the editor screen as both the editor reference and the selection listener, so choosing a row reports the region back to the screen. The list copies the regions it is given, sorts them naturally by name, and filters rows by name and id through its search bar. Because the copy is taken at construction, a manifest reload is only visible after the editor recreates the list during `initGui`.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcProjectSubRegionList.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcProjectSubRegionList.java
skinparam packageStyle rectangle

rectangle "WidgetLvcProjectSubRegionList.java" <<FileLevel>> as file_WidgetLvcProjectSubRegionList {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_WidgetLvcProjectSubRegionList {
    component "WidgetLvcProjectSubRegionList.java::<b>WidgetLvcProjectSubRegionList()</b>" <<FunctionLevel>> as m_1
    component "WidgetLvcProjectSubRegionList.java::<b>createListEntryWidget()</b>" <<FunctionLevel>> as m_2
    component "WidgetLvcProjectSubRegionList.java::<b>getAllEntries()</b>" <<FunctionLevel>> as m_3
    component "WidgetLvcProjectSubRegionList.java::<b>getComparator()</b>" <<FunctionLevel>> as m_4
    component "WidgetLvcProjectSubRegionList.java::<b>getEditorGui()</b>" <<FunctionLevel>> as m_5
    component "WidgetLvcProjectSubRegionList.java::<b>getEntryStringsForFilter()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "WidgetLvcProjectSubRegion()" as ext_2
cloud "compare()" as ext_3
cloud "getHeight()" as ext_1
cloud "id()" as ext_5
cloud "of()" as ext_4

m_1 --> ext_1
m_2 --> ext_2
m_4 --> ext_3
m_6 --> ext_4
m_6 --> ext_5
@enduml
```

PlantUML sources: [light theme](WidgetLvcProjectSubRegionList_decomposition_light.puml) · [dark theme](WidgetLvcProjectSubRegionList_decomposition_dark.puml)

---

## Fields

- `regions` (`List<LvcManifest.Region>`)  -  Immutable snapshot produced by `List.copyOf(regions)` in the constructor; returned unchanged by `getAllEntries` on every refresh. Never reassigned.
- `editorGui` (`GuiLvcProjectEditor`)  -  The editor screen that owns the list. Exposed through `getEditorGui` so row widgets can read the currently selected region id.

---

## WidgetLvcProjectSubRegionList (Constructor)

### Signature
```java
public WidgetLvcProjectSubRegionList(int x, int y, int width, int height,
                                     List<LvcManifest.Region> regions,
                                     GuiLvcProjectEditor editorGui,
                                     ISelectionListener<LvcManifest.Region> selectionListener)
```

### Description
Calls `super(x, y, width, height, selectionListener)`, then copies the regions with `List.copyOf` (which rejects a null list or null elements), stores the editor reference, and configures the inherited list: `browserEntryHeight` becomes `22`, a `WidgetSearchBar` is created at `x`, `y + 4` with width `width - 12` and height `14`, using `Icons.FILE_ICON_SEARCH` and `LeftRight.LEFT`, the entries offset is set to the search bar's height plus `3`, and `shouldSortList` is enabled so `getComparator` is applied.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | List left edge in GUI-scaled coordinates. |
| `y` | `int` | List top edge; the search bar starts 4 pixels below it. |
| `width` | `int` | List width; the search bar is 12 pixels narrower. |
| `height` | `int` | List height, used by the base class to compute the visible entry count. |
| `regions` | `List<LvcManifest.Region>` | Regions to display; must be non-null and contain no nulls. Copied, not retained. |
| `editorGui` | `GuiLvcProjectEditor` | Owning editor screen, exposed to row widgets. |
| `selectionListener` | `ISelectionListener<LvcManifest.Region>` | Receives selection changes; the editor passes itself. |

### Returns
`WidgetLvcProjectSubRegionList` instance.

---

## getEditorGui

### Signature
```java
public GuiLvcProjectEditor getEditorGui()
```

### Description
Returns the editor screen stored by the constructor. `WidgetLvcProjectSubRegion` calls it to compare each row's region id with `GuiLvcProjectEditor.getSelectedRegionId`, so the list must hold the same screen instance that manages the selection.

### Parameters
None.

### Returns
`GuiLvcProjectEditor`  -  the owning editor screen; never null for lists built by the editor.

---

## getAllEntries

### Signature
```java
protected Collection<LvcManifest.Region> getAllEntries()
```

### Description
Returns the immutable `regions` snapshot. The base list calls this whenever it refreshes its contents, so the method is a simple accessor rather than a query; the returned collection is the same instance on every call and cannot be modified by the list machinery.

### Parameters
None.

### Returns
`Collection<LvcManifest.Region>`  -  the constructor's region snapshot.

---

## getComparator

### Signature
```java
protected Comparator<LvcManifest.Region> getComparator()
```

### Description
Builds an `AlphaNumStringComparator` and returns a lambda comparing `left.name()` with `right.name()`, so rows are ordered by display name with embedded numbers compared numerically (`region2` before `region10`) rather than lexicographically. The comparator only reads names; ids are not part of the ordering.

### Parameters
None.

### Returns
`Comparator<LvcManifest.Region>`  -  natural alphanumeric ordering by region name.

---

## getEntryStringsForFilter

### Signature
```java
protected List<String> getEntryStringsForFilter(LvcManifest.Region entry)
```

### Description
Returns the two strings the base list matches the search-bar filter against: `entry.name().toLowerCase()` and `entry.id().toLowerCase()`. Lowercasing uses the JVM default locale, so a region whose name contains locale-sensitive characters is filtered by that locale's rules. Both strings are computed on each call; nothing is cached.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `entry` | `LvcManifest.Region` | Region whose searchable text is requested; must be non-null. |

### Returns
`List<String>`  -  lowercased name and id of the region.

---

## createListEntryWidget

### Signature
```java
protected WidgetLvcProjectSubRegion createListEntryWidget(int x, int y, int listIndex, boolean isOdd, LvcManifest.Region entry)
```

### Description
Creates one row widget with the list's current entry geometry: `new WidgetLvcProjectSubRegion(x, y, browserEntryWidth, browserEntryHeight, isOdd, entry, listIndex, this)`. Passing `this` gives the row access to `getEditorGui` for its selected-region highlighting; the base class supplies `x`, `y`, the index, and the parity when it lays out visible entries.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Row left edge computed by the base list. |
| `y` | `int` | Row top edge computed by the base list. |
| `listIndex` | `int` | Index of the region in the visible contents. |
| `isOdd` | `boolean` | Row parity for the zebra background. |
| `entry` | `LvcManifest.Region` | Region the row displays. |

### Returns
`WidgetLvcProjectSubRegion`  -  the row widget, constructed but not yet registered.

---

## See Also

- **Software Detailed Design:** [WidgetLvcProjectSubRegionList_SDD.md](./WidgetLvcProjectSubRegionList_SDD.md)
