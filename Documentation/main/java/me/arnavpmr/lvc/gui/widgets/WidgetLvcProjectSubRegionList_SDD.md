# WidgetLvcProjectSubRegionList — Software Detailed Design

> **API Documentation:** [WidgetLvcProjectSubRegionList.md](./WidgetLvcProjectSubRegionList.md)  
> **Source File:** [WidgetLvcProjectSubRegionList.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcProjectSubRegionList.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `getEditorGui()`](#6-geteditorgui)
- [7. `getAllEntries()`](#7-getallentries)
- [8. `getComparator()`](#8-getcomparator)
- [9. `getEntryStringsForFilter()`](#9-getentrystringsforfilter)
- [10. `createListEntryWidget()`](#10-createlistentrywidget)


## Usage

`GuiLvcProjectEditor.createListWidget` constructs the list on the client thread while `initGui` runs, feeding it `state.regions()` (or `List.of()` when the editor state failed to load) and passing the screen itself as both the editor reference and the selection listener. The editor is a `GuiListBase`, so it owns the widget, positions it with `setListPosition`, and rebuilds it whenever the screen is re-initialised. The list performs no I/O and no repository access: it renders an already-loaded manifest snapshot, and a state refresh that does not rebuild the screen leaves the previous snapshot on display.

---

## 1. Overview

`WidgetLvcProjectSubRegionList` adapts the project editor's manifest regions to malilib's `WidgetListBase`. The base class provides scrolling, selection, row hover handling, and the search bar wiring; this subclass supplies the three pieces of domain knowledge the base cannot know: which regions exist, how they are ordered, and which strings the search filter should match. It also creates `WidgetLvcProjectSubRegion` rows with the list's entry geometry and hands each row a back-reference so the row can ask the editor which region id is currently selected.

The list is intentionally a snapshot. The constructor stores `List.copyOf(regions)`, so neither the manifest nor the screen can mutate the displayed collection afterwards, and `getAllEntries` returns that same immutable instance on every refresh. Sorting is delegated to `AlphaNumStringComparator` over the display name, which gives users the numeric-aware order they expect for names such as "region 2" and "region 10", while filtering matches lowercased name and id substrings. Layout constants are set once in the constructor — 22-pixel rows and a search bar whose height plus three pixels becomes the entries offset — and are not recomputed on resize beyond what the base class does with `browserEntryWidth`/`browserEntryHeight`.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcProjectSubRegionList.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui.widgets;
```

```java
import java.util.Collection;
import java.util.Comparator;
import java.util.List;
import me.arnavpmr.lvc.gui.GuiLvcProjectEditor;
import me.arnavpmr.lvc.model.LvcManifest;
import fi.dy.masa.litematica.gui.Icons;
import fi.dy.masa.malilib.gui.LeftRight;
import fi.dy.masa.malilib.gui.interfaces.ISelectionListener;
import fi.dy.masa.malilib.gui.widgets.WidgetListBase;
import fi.dy.masa.malilib.gui.widgets.WidgetSearchBar;
import fi.dy.masa.malilib.util.AlphaNumComparator.AlphaNumStringComparator;
```

- `java.util.Collection`  -  return type of `getAllEntries`.
- `java.util.Comparator`  -  return type of `getComparator`.
- `java.util.List`  -  the immutable region snapshot and the filter strings.
- `GuiLvcProjectEditor`  -  the editor screen stored as `editorGui`.
- `LvcManifest`  -  supplies `LvcManifest.Region`, the row type.
- `Icons`  -  `FILE_ICON_SEARCH` for the search bar.
- `LeftRight`  -  places the search icon on the left.
- `ISelectionListener`  -  constructor parameter and the listener type of the base list.
- `WidgetListBase` / `WidgetSearchBar`  -  the list machinery and its search bar.
- `AlphaNumStringComparator`  -  natural numeric-aware string ordering by region name.

---

## 3. Class Declaration

```java
public class WidgetLvcProjectSubRegionList extends WidgetListBase<LvcManifest.Region, WidgetLvcProjectSubRegion>
{
```

A non-final subclass of malilib's generic list widget, parameterised with `LvcManifest.Region` as the entry type and `WidgetLvcProjectSubRegion` as the row widget. It overrides the four base hooks that supply entries, ordering, filter text, and row construction, and adds one accessor for the owning editor.

---

## 4. Instance Fields

```java
private final List<LvcManifest.Region> regions;
private final GuiLvcProjectEditor editorGui;
```

| Field | Type | Description |
|-------|------|-------------|
| `regions` | `List<LvcManifest.Region>` | Immutable copy of the constructor argument; the list's entire contents and the value returned by `getAllEntries`. |
| `editorGui` | `GuiLvcProjectEditor` | Owning screen, exposed to row widgets through `getEditorGui`; never reassigned. |

---

## 5. Constructor

```java
public WidgetLvcProjectSubRegionList(int x, int y, int width, int height,
                                     List<LvcManifest.Region> regions,
                                     GuiLvcProjectEditor editorGui,
                                     ISelectionListener<LvcManifest.Region> selectionListener)
```

Delegates geometry and the selection listener to the base class, then copies the regions with `List.copyOf(regions)` and stores the editor reference. The rest of the constructor configures the inherited list in a fixed order: `browserEntryHeight = 22`, a new `WidgetSearchBar(x, y + 4, width - 12, 14, 0, Icons.FILE_ICON_SEARCH, LeftRight.LEFT)` assigned to `widgetSearchBar`, `browserEntriesOffsetY = widgetSearchBar.getHeight() + 3`, and `shouldSortList = true`. The search bar is created before it is measured, so the offset always matches the actual bar height. A null region list or a null element fails in `List.copyOf` with `NullPointerException`, and a null editor is accepted until a row first queries it.

---

## 6. `getEditorGui()`

```java
public GuiLvcProjectEditor getEditorGui()
```

Returns the stored `editorGui`. It exists because row widgets are created by the base class and have no other route to the screen; `WidgetLvcProjectSubRegion.render` uses it to read `getSelectedRegionId` and highlight the selected row even when malilib's own selection state and the screen's region selection differ.

---

## 7. `getAllEntries()`

```java
protected Collection<LvcManifest.Region> getAllEntries()
```

Returns the immutable `regions` snapshot to the base class, which iterates it on every contents refresh and then applies the comparator and the filter. No copy is made and no filtering happens here: the method is a constant-time accessor, so refreshing a large project does not allocate a new collection.

---

## 8. `getComparator()`

```java
protected Comparator<LvcManifest.Region> getComparator()
```

Creates one `AlphaNumStringComparator` per call and returns a lambda comparing `left.name()` with `right.name()`. The alphanumeric comparator splits strings into digit and non-digit runs, so names containing numbers sort in human order rather than character order. Because `shouldSortList` is enabled, the base list applies this comparator to every refresh; a null region name would throw inside the comparator, but `LvcManifest.Site.validate` rejects blank region names before the editor state is built.

---

## 9. `getEntryStringsForFilter()`

```java
protected List<String> getEntryStringsForFilter(LvcManifest.Region entry)
```

Returns `List.of(entry.name().toLowerCase(), entry.id().toLowerCase())`, the two strings malilib matches the search-bar text against. Lowercasing uses the default locale and is recomputed per call rather than stored, so the method allocates a two-element list for each entry on every filter pass. Matching is substring-based in the base class; this method only supplies the haystack.

---

## 10. `createListEntryWidget()`

```java
protected WidgetLvcProjectSubRegion createListEntryWidget(int x, int y, int listIndex, boolean isOdd, LvcManifest.Region entry)
```

Builds `new WidgetLvcProjectSubRegion(x, y, this.browserEntryWidth, this.browserEntryHeight, isOdd, entry, listIndex, this)`. The base class calls it while laying out visible rows, so the geometry it passes already reflects the current list width and the scroll position; passing `this` as the last argument lets the row reach `getEditorGui()` for its selection highlight and tooltips. The row registers its own buttons during construction, which is why the widget must be created on the client thread during rendering/input handling.
