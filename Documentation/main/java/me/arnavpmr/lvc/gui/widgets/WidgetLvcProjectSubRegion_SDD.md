# WidgetLvcProjectSubRegion — Software Detailed Design

> **API Documentation:** [WidgetLvcProjectSubRegion.md](./WidgetLvcProjectSubRegion.md)  
> **Source File:** [WidgetLvcProjectSubRegion.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcProjectSubRegion.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `createButton()`](#6-createbutton)
- [7. `canSelectAt()`](#7-canselectat)
- [8. `render()`](#8-render)
- [9. `postRenderHovered()`](#9-postrenderhovered)
- [10. `vectorText()`](#10-vectortext)


## Usage

`WidgetLvcProjectSubRegionList.createListEntryWidget` instantiates this row for every `LvcManifest.Region` the project editor currently holds, so a new instance is created whenever the list rebuilds and dies with the list. The row only renders and hit-tests: the authoritative selection lives in `GuiLvcProjectEditor.selectedRegionId`, which the row reads through its parent on every paint. Nothing here touches the repository, the manifest file or the task scheduler; the row is pure client-side GUI state.

---

## 1. Overview

The class adapts `LvcManifest.Region` to malilib's single-entry row protocol for the sub-region list of the project editor. It contributes three things beyond the base entry widget: a right-aligned cluster of action buttons, name ellipsizing that stops before that cluster, and two-line hover text showing the region's minimum corner and size.

The key layout invariant is `buttonsStartX`: it is the boundary one pixel left of the leftmost button, and the label drawing, selection hit test and hover-text hit test all measure from it, so the buttons never overlap text and clicking a button never changes selection. Selection is not stored on the row; `render` derives it from the parent editor GUI each frame, which keeps rows consistent after a refresh replaces the widget instances.

Nested types:

- `ButtonType`  -  private enum supplying each button's label; constants `RENAME` (`"litematica.gui.button.rename"`), `CONFIGURE` (`"litematica.gui.button.configure"`) and `REMOVE` (`GuiBase.TXT_RED + "-"`), each translated by its `getDisplayName()`.
- `ButtonListener`  -  private static `IButtonActionListener` whose `actionPerformedWithButton` body is empty; combined with `setEnabled(false)` it makes the three buttons inert display-only controls.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcProjectSubRegion.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcProjectSubRegion.java
skinparam packageStyle rectangle

rectangle "WidgetLvcProjectSubRegion.java" <<FileLevel>> as file_WidgetLvcProjectSubRegion {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_WidgetLvcProjectSubRegion {
    component "WidgetLvcProjectSubRegion.java::<b>WidgetLvcProjectSubRegion()</b>" <<FunctionLevel>> as m_1
    component "WidgetLvcProjectSubRegion.java::<b>actionPerformedWithButton()</b>" <<FunctionLevel>> as m_2
    component "WidgetLvcProjectSubRegion.java::<b>canSelectAt()</b>" <<FunctionLevel>> as m_3
    component "WidgetLvcProjectSubRegion.java::<b>createButton()</b>" <<FunctionLevel>> as m_4
    component "WidgetLvcProjectSubRegion.java::<b>getDisplayName()</b>" <<FunctionLevel>> as m_5
    component "WidgetLvcProjectSubRegion.java::<b>postRenderHovered()</b>" <<FunctionLevel>> as m_6
    component "WidgetLvcProjectSubRegion.java::<b>render()</b>" <<FunctionLevel>> as m_7
    component "WidgetLvcProjectSubRegion.java::<b>vectorText()</b>" <<FunctionLevel>> as m_8
  }
}

cloud "addButton()" as ext_1
cloud "ellipsizeToWidth()" as ext_6
cloud "getEditorGui()" as ext_4
cloud "getSelectedRegionId()" as ext_5
cloud "id()" as ext_3
cloud "isMouseOver()" as ext_2

m_1 <--> m_4
m_3 <--> m_3
m_4 <--> m_5
m_4 --> ext_1
m_6 --> ext_2
m_6 <--> m_8
m_6 --> m_6
m_7 --> ext_3
m_7 --> ext_4
m_7 --> ext_5
m_7 --> ext_2
m_7 --> ext_6
m_7 --> m_7
@enduml
```

PlantUML sources: [light theme](WidgetLvcProjectSubRegion_decomposition_light.puml) · [dark theme](WidgetLvcProjectSubRegion_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui.widgets;
```

```java
import java.util.ArrayList;
import java.util.List;
import net.minecraft.client.input.MouseButtonEvent;
import me.arnavpmr.lvc.gui.LvcGuiText;
import me.arnavpmr.lvc.model.LvcManifest;

import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.gui.button.ButtonBase;
import fi.dy.masa.malilib.gui.button.ButtonGeneric;
import fi.dy.masa.malilib.gui.button.IButtonActionListener;
import fi.dy.masa.malilib.gui.widgets.WidgetListEntryBase;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.render.RenderUtils;
import fi.dy.masa.malilib.util.StringUtils;
```

- `ArrayList` / `List`  -  hover-text lines and manifest vector types.
- `MouseButtonEvent`  -  click data for `canSelectAt`.
- `LvcGuiText`  -  `ellipsizeToWidth` for the region name.
- `LvcManifest`  -  the `Region` record displayed by the row.
- `GuiBase`  -  `TXT_RED` used in the remove-button label and `isMouseOver` for the hover area.
- `ButtonBase`, `ButtonGeneric`, `IButtonActionListener`  -  button construction, placement and the no-op listener.
- `WidgetListEntryBase`  -  base row widget providing the entry, index, child-button list and render delegation.
- `GuiContext`, `RenderUtils`, `StringUtils`  -  drawing, colours and translation.

---

## 3. Class Declaration

```java
public class WidgetLvcProjectSubRegion extends WidgetListEntryBase<LvcManifest.Region>
{
```

A concrete malilib list-entry widget parameterised over `LvcManifest.Region`. It is public because the list's factory returns it, but it is not designed for extension: it adds private helpers, a private enum and a private static listener class.

---

## 4. Instance Fields

```java
private final WidgetLvcProjectSubRegionList parent;
private final boolean isOdd;
private final int buttonsStartX;
```

| Field | Type | Description |
|-------|------|-------------|
| `parent` | `WidgetLvcProjectSubRegionList` | Owning list; used only to fetch the editor GUI's selected region id in `render`. |
| `isOdd` | `boolean` | Alternate-row flag used by `render` when the row is not selected or hovered. |
| `buttonsStartX` | `int` | Left boundary of the button cluster (leftmost button x minus one); used for selection, label width and hover area. |

---

## 5. Constructor

```java
public WidgetLvcProjectSubRegion(int x, int y, int width, int height, boolean isOdd,
                                 LvcManifest.Region entry, int listIndex,
                                 WidgetLvcProjectSubRegionList parent)
```

Calls `super(x, y, width, height, entry, listIndex)` to initialise the base entry and child-button list, then stores `isOdd` and `parent`. Button layout starts at `(x + width - 2, y + 1)` and proceeds right-to-left by calling `createButton` for `REMOVE`, then `RENAME`, then `CONFIGURE`; each call returns the next right edge, and the final returned x is saved as `buttonsStartX`. The constructor performs no validity check on `entry`: `render` and `postRenderHovered` both guard for `null`.

---

## 6. `createButton()`

```java
private int createButton(int x, int y, ButtonType type)
```

Builds a `ButtonGeneric(x, y, -1, true, type.getDisplayName())`; the width `-1` lets the button size itself to its label, and the `true` enables the button's own tooltip/feedback handling. The button is then disabled with `setEnabled(false)` and attached through `addButton(button, new ButtonListener())`, which makes the row own it for rendering and input. The method returns `button.getX() - 1`, so consecutive buttons are separated by exactly one pixel and the returned value doubles as the next placement coordinate.

---

## 7. `canSelectAt()`

```java
public boolean canSelectAt(MouseButtonEvent click)
```

Returns `click.x() < buttonsStartX && super.canSelectAt(click)`. The first term reserves the whole button cluster for the buttons, so a press there is never interpreted as a row selection; the second keeps whatever restrictions the base entry imposes. Both conditions are evaluated with short-circuiting, so the base is only consulted for label-area clicks.

---

## 8. `render()`

```java
public void render(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

Overwrites the `selected` argument with `entry != null && entry.id().equals(parent.getEditorGui().getSelectedRegionId())`, making the editor GUI's state authoritative rather than the list's cached selection. The background is `0xA0707070` when selected or hovered, `0xA0101010` for odd rows and `0xA0303030` otherwise; a selected row also gets a `0xFFE0E0E0` outline. For a non-null entry it ellipsizes the name to `max(24, buttonsStartX - x - 8)` pixels in white and draws it at `(x + 2, y + 7)`. The final `super.render` paints the child buttons and any base decoration on top.

---

## 9. `postRenderHovered()`

```java
public void postRenderHovered(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

When the entry is non-null and `GuiBase.isMouseOver` confirms the cursor is in the label strip (`x`, `y`, `buttonsStartX - x - 10` wide, full height), it builds a two-line tooltip: the translated `gitmatica.gui.label.lvc_project_editor.region_min` plus `vectorText(entry.min())`, then the translated `...region_size` plus `vectorText(entry.size())`, and passes it to `RenderUtils.drawHoverText`. It then calls `super.postRenderHovered` so the buttons can draw their own hover state; the two tooltips cannot overlap because the strips are mutually exclusive.

---

## 10. `vectorText()`

```java
private String vectorText(List<Integer> vector)
```

Concatenates `vector.get(0)`, `get(1)` and `get(2)` with `", "` separators. There is no length check, so a malformed vector would throw `IndexOutOfBoundsException`; `LvcManifest.Region` validates its three-component vectors before the row ever sees them. The result is display-only and is not parsed back.
