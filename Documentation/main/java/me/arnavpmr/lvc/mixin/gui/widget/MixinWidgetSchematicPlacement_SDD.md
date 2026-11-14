# MixinWidgetSchematicPlacement — Software Detailed Design

> **API Documentation:** [MixinWidgetSchematicPlacement.md](./MixinWidgetSchematicPlacement.md)  
> **Source File:** [MixinWidgetSchematicPlacement.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/gui/widget/MixinWidgetSchematicPlacement.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `gitmatica$replaceTrackingOverlayActions()`](#6-gitmaticareplacetrackingoverlayactions)
- [7. `gitmatica$renderTrackingOverlayIcon()`](#7-gitmaticarendertrackingoverlayicon)
- [8. `gitmatica$addButton()`](#8-gitmaticaaddbutton)


## Usage

The mixin is applied to `fi.dy.masa.litematica.gui.widgets.WidgetSchematicPlacement` at class load and is never instantiated by Gitmatica code. Litematica's `WidgetListSchematicPlacements` builds one row per placement on the GUI thread and recreates the rows whenever the placement list changes, so the constructor hook runs on every list refresh and the render hook runs every frame. Nothing is cached; the toggle's state is read from the placement at construction time and re-read by Litematica on the next refresh.

---

## 1. Overview

Litematica's placement list is where a player enables or disables a placement and opens Gitmatica's project screens. For an LVC tracking overlay the stock row only offers placement-level operations and none of the project operations the user needs, so the mixin keeps the enabled toggle  -  which Gitmatica does rely on, because a disabled placement stops contributing to the chunk rebuild  -  and replaces the remaining buttons with `gitmatica.gui.button.schematic_placements.lvc_edit` and `gitmatica.gui.button.schematic_placements.lvc_manage`.

Collaborators: [`LvcSchematicPlacementRowActions`](../../../gui/LvcSchematicPlacementRowActions.md) (`isLvcTrackingOverlay`, `openProjectEditor`, `openProjectManager`), `ButtonOnOff` for the toggle, `ButtonGeneric` for the project buttons, `StringUtils.translate`, and [`GitmaticaIcons`](../../../gui/GitmaticaIcons.md) for the row icon.

Invariants: the toggle rebuilds the list on press so `placement.isEnabled()` and the row state cannot disagree; `buttonsStartX` on the target is updated once, after all buttons exist, so the row label is laid out against the final button strip.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `MixinWidgetSchematicPlacement.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/gui/widget/MixinWidgetSchematicPlacement.java
skinparam packageStyle rectangle

rectangle "MixinWidgetSchematicPlacement.java" <<FileLevel>> as file_MixinWidgetSchematicPlacement {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinWidgetSchematicPlacement {
    component "MixinWidgetSchematicPlacement.java::<b>MixinWidgetSchematicPlacement()</b>" <<FunctionLevel>> as m_1
    component "MixinWidgetSchematicPlacement.java::<b>addButton()</b>" <<FunctionLevel>> as m_2
    component "MixinWidgetSchematicPlacement.java::<b>renderTrackingOverlayIcon()</b>" <<FunctionLevel>> as m_3
    component "MixinWidgetSchematicPlacement.java::<b>replaceTrackingOverlayActions()</b>" <<FunctionLevel>> as m_4
  }
}

cloud "clear()" as ext_4
cloud "isEnabled()" as ext_5
cloud "isLvcTrackingOverlay()" as ext_2
cloud "openProjectEditor()" as ext_6
cloud "openProjectManager()" as ext_7
cloud "renderAt()" as ext_3
cloud "run()" as ext_1

m_2 <--> m_2
m_2 --> ext_1
m_3 --> ext_2
m_3 --> ext_3
m_4 --> ext_2
m_4 --> ext_4
m_4 --> ext_5
m_4 <--> m_2
m_4 --> ext_6
m_4 --> ext_7
@enduml
```

PlantUML sources: [light theme](MixinWidgetSchematicPlacement_decomposition_light.puml) · [dark theme](MixinWidgetSchematicPlacement_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.mixin.gui.widget;
```

```java
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.Inject;
import org.spongepowered.asm.mixin.injection.callback.CallbackInfo;

import fi.dy.masa.litematica.gui.widgets.WidgetListSchematicPlacements;
import fi.dy.masa.litematica.gui.widgets.WidgetSchematicPlacement;
import fi.dy.masa.litematica.schematic.placement.SchematicPlacement;
import fi.dy.masa.malilib.gui.button.ButtonGeneric;
import fi.dy.masa.malilib.gui.button.ButtonOnOff;
import fi.dy.masa.malilib.gui.widgets.WidgetListEntryBase;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.util.StringUtils;
import me.arnavpmr.lvc.gui.GitmaticaIcons;
import me.arnavpmr.lvc.gui.LvcSchematicPlacementRowActions;
```

- Mixin annotations (`Mixin`, `At`, `Inject`, `CallbackInfo`)  -  class application and the two constructor/render hooks. No `@Shadow` is declared in this class; target members are reached through a cast.
- `fi.dy.masa.litematica.gui.widgets.*` and `fi.dy.masa.litematica.schematic.placement.SchematicPlacement`  -  the target row, its owning list, and the placement type.
- `fi.dy.masa.malilib.*`  -  `ButtonGeneric`, `ButtonOnOff` (the enabled toggle), `WidgetListEntryBase` as the mixin's superclass, plus `GuiContext` and `StringUtils`.
- `me.arnavpmr.lvc.gui.*`  -  `GitmaticaIcons` and `LvcSchematicPlacementRowActions`.

---

## 3. Class Declaration

```java
@Mixin(WidgetSchematicPlacement.class)
abstract class MixinWidgetSchematicPlacement extends WidgetListEntryBase<SchematicPlacement>
{
```

`@Mixin` targets Litematica's placement list row. Extending `WidgetListEntryBase<SchematicPlacement>` gives the injected code the inherited protected widget members; unlike the sibling entry mixin, this one declares no `@Shadow` fields and instead casts `(WidgetSchematicPlacement) (Object) this` where it needs the target's `placement` and `buttonsStartX`, which is valid at runtime because mixin merges the class into the target. The class is package-private and abstract; its constructor exists only to satisfy the superclass.

---

## 4. Instance Fields

```java
private static final int GITMATICA_BUTTON_GAP;
```

| Field | Type | Description |
|-------|------|-------------|
| `GITMATICA_BUTTON_GAP` | `int` | Compile-time constant with value `2`. Used twice: to step left from the toggle's x, and as the trailing gap subtracted in `gitmatica$addButton`. |

---

## 5. Constructor

```java
protected MixinWidgetSchematicPlacement(
        int x,
        int y,
        int width,
        int height,
        SchematicPlacement entry,
        int listIndex)
```

Passes all six arguments to `super(x, y, width, height, entry, listIndex)`. Mixin does not merge constructors into the target, so this signature only exists to satisfy `WidgetListEntryBase` and is never executed.

---

## 6. `gitmatica$replaceTrackingOverlayActions()`

```java
@Inject(method = "<init>", at = @At("TAIL"))
private void gitmatica$replaceTrackingOverlayActions(...)
```

Runs at the tail of the target constructor. Sequence:

1. Return if `LvcSchematicPlacementRowActions.isLvcTrackingOverlay(placement)` is `false`.
2. `this.subWidgets.clear()`  -  remove the stock placement buttons.
3. Create `ButtonOnOff(right = x + width - 2, buttonY = y + 1, -1, true, "litematica.gui.button.schematic_placements.placement_enabled", placement.isEnabled())` and register it with a handler that calls `placement.toggleEnabled()` followed by `parent.refreshEntries()`.
4. Set `right = enabled.getX() - GITMATICA_BUTTON_GAP`, then add `gitmatica.gui.button.schematic_placements.lvc_edit` (`openProjectEditor(placement)`) and `gitmatica.gui.button.schematic_placements.lvc_manage` (`openProjectManager(placement)`), each call returning the next `right`.
5. `((WidgetSchematicPlacement) (Object) this).buttonsStartX = right`.

The toggle is added first because it is the rightmost button and its actual x is known only after construction, so the following buttons are positioned relative to `enabled.getX()` rather than to the running variable. The refresh in the press handler is what makes the toggled state visible, since the placement's enabled flag is captured by the `ButtonOnOff` at construction time.

---

## 7. `gitmatica$renderTrackingOverlayIcon()`

```java
@Inject(method = "render", at = @At("TAIL"))
private void gitmatica$renderTrackingOverlayIcon(...)
```

Fetches the target's `placement` field with `((WidgetSchematicPlacement) (Object) this).placement`  -  there is no `@Shadow`, so the cast is also the field access  -  and, when `isLvcTrackingOverlay(placement)` holds, renders `GitmaticaIcons.SCHEMATIC_TYPE_FILE` at `x + 2, y + 5` with the row's `zLevel`. The remaining arguments of the target method are unused.

---

## 8. `gitmatica$addButton()`

```java
private int gitmatica$addButton(int right, int y, String translationKey, Runnable action)
```

Creates `new ButtonGeneric(right, y, -1, true, StringUtils.translate(translationKey))`, registers it through the inherited `addButton(button, (pressed, mouseButton) -> action.run())`, and returns `button.getX() - GITMATICA_BUTTON_GAP`. The button's x equals the `right` argument, so the result is the left edge the next button should use, with the two-pixel gap already applied. The gap is a named constant here because it is applied both when stepping left from the toggle and in the value returned for each project button.
