# MixinWidgetSchematicEntry — Software Detailed Design

> **API Documentation:** [MixinWidgetSchematicEntry.md](./MixinWidgetSchematicEntry.md)  
> **Source File:** [MixinWidgetSchematicEntry.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/gui/widget/MixinWidgetSchematicEntry.java)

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

The mixin is applied to `fi.dy.masa.litematica.gui.widgets.WidgetSchematicEntry` at class load and is never instantiated by Gitmatica code. Litematica's `WidgetListLoadedSchematics` creates one entry per loaded schematic on the client thread and re-creates them when the list is refreshed, so both hooks run on the GUI thread: the constructor hook rebuilds the button row, and the render hook decorates it. Nothing is cached between rows; the only persistent state is Litematica's per-row `buttonsStartX`.

---

## 1. Overview

Litematica's loaded-schematics list is the only place where a player can see which `.litematic` files are loaded and act on them. Gitmatica needs four project actions there and a visual marker that the row is a tracking overlay rather than a user schematic. Rather than adding a parallel list, the mixin reuses the existing row: it detects LVC rows through [`LvcSchematicPlacementRowActions`](../../../gui/LvcSchematicPlacementRowActions.md), clears Litematica's button sub-widgets, and installs Gitmatica's own set, then records the new layout edge in `buttonsStartX` so Litematica's text rendering stops before the buttons.

Collaborators: `LvcSchematicPlacementRowActions` (`isLvcTrackingOverlay`, `closeProject`, `exportLoadedOverlay`, `openProjectEditor`, `openProjectManager`), `ButtonGeneric`/`WidgetListEntryBase` for widget construction, `StringUtils.translate` for labels, and [`GitmaticaIcons`](../../../gui/GitmaticaIcons.md) for the row icon. `closeProject` returns `boolean`; the row refreshes the parent list only on `true`.

Invariants: no Gitmatica button is added to a non-LVC row (the early return precedes `subWidgets.clear()`), and `buttonsStartX` is always updated after the buttons are placed so the row label never overlaps them.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `MixinWidgetSchematicEntry.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/gui/widget/MixinWidgetSchematicEntry.java
skinparam packageStyle rectangle

rectangle "MixinWidgetSchematicEntry.java" <<FileLevel>> as file_MixinWidgetSchematicEntry {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinWidgetSchematicEntry {
    component "MixinWidgetSchematicEntry.java::<b>MixinWidgetSchematicEntry()</b>" <<FunctionLevel>> as m_1
    component "MixinWidgetSchematicEntry.java::<b>addButton()</b>" <<FunctionLevel>> as m_2
    component "MixinWidgetSchematicEntry.java::<b>renderTrackingOverlayIcon()</b>" <<FunctionLevel>> as m_3
    component "MixinWidgetSchematicEntry.java::<b>replaceTrackingOverlayActions()</b>" <<FunctionLevel>> as m_4
  }
}

cloud "clear()" as ext_5
cloud "closeProject()" as ext_6
cloud "exportLoadedOverlay()" as ext_7
cloud "getWidth()" as ext_2
cloud "isLvcTrackingOverlay()" as ext_3
cloud "openProjectEditor()" as ext_8
cloud "openProjectManager()" as ext_9
cloud "renderAt()" as ext_4
cloud "run()" as ext_1

m_2 <--> m_2
m_2 --> ext_1
m_2 --> ext_2
m_3 --> ext_3
m_3 --> ext_4
m_4 --> ext_3
m_4 --> ext_5
m_4 <--> m_2
m_4 --> ext_6
m_4 --> ext_7
m_4 --> ext_8
m_4 --> ext_9
@enduml
```

PlantUML sources: [light theme](MixinWidgetSchematicEntry_decomposition_light.puml) · [dark theme](MixinWidgetSchematicEntry_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.mixin.gui.widget;
```

```java
import org.spongepowered.asm.mixin.Final;
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.Mutable;
import org.spongepowered.asm.mixin.Shadow;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.Inject;
import org.spongepowered.asm.mixin.injection.callback.CallbackInfo;

import fi.dy.masa.litematica.gui.widgets.WidgetListLoadedSchematics;
import fi.dy.masa.litematica.gui.widgets.WidgetSchematicEntry;
import fi.dy.masa.litematica.schematic.LitematicaSchematic;
import fi.dy.masa.malilib.gui.button.ButtonGeneric;
import fi.dy.masa.malilib.gui.widgets.WidgetListEntryBase;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.util.StringUtils;
import me.arnavpmr.lvc.gui.GitmaticaIcons;
import me.arnavpmr.lvc.gui.LvcSchematicPlacementRowActions;
```

- Mixin annotations (`Final`, `Mutable`, `Shadow`, `Mixin`, `At`, `Inject`, `CallbackInfo`)  -  declare the three shadowed fields and the two injection points.
- `fi.dy.masa.litematica.gui.widgets.*` and `fi.dy.masa.litematica.schematic.LitematicaSchematic`  -  the target row, its owning list, and the entry type.
- `fi.dy.masa.malilib.*`  -  `ButtonGeneric` for the replacement buttons, `WidgetListEntryBase` as the mixin's superclass, and `GuiContext`/`StringUtils` for rendering and labels.
- `me.arnavpmr.lvc.gui.*`  -  `GitmaticaIcons` (row icon) and `LvcSchematicPlacementRowActions` (gating and all four actions).

---

## 3. Class Declaration

```java
@Mixin(WidgetSchematicEntry.class)
abstract class MixinWidgetSchematicEntry extends WidgetListEntryBase<LitematicaSchematic>
{
```

`@Mixin` targets Litematica's list row. The class extends `WidgetListEntryBase<LitematicaSchematic>`  -  the same superclass as the target  -  purely so the injected code can use the inherited protected members `subWidgets`, `x`, `y`, `zLevel`, and `addButton` without shadow declarations. It is package-private and abstract because it is merged, never instantiated, and the single declared constructor exists only to satisfy `WidgetListEntryBase`.

---

## 4. Instance Fields

```java
@Shadow @Final private WidgetListLoadedSchematics parent;
@Shadow @Final private LitematicaSchematic schematic;
@Shadow @Final @Mutable private int buttonsStartX;
```

| Field | Type | Description |
|-------|------|-------------|
| `parent` | `WidgetListLoadedSchematics` | Shadowed owner list; only read in the close action to call `refreshEntries()`. |
| `schematic` | `LitematicaSchematic` | Shadowed row entry; read by both hooks and passed to every row action. |
| `buttonsStartX` | `int` | Shadowed, `@Mutable`; overwritten at the end of the constructor hook with the left edge left of the Gitmatica buttons. |

---

## 5. Constructor

```java
protected MixinWidgetSchematicEntry(
        int x,
        int y,
        int width,
        int height,
        LitematicaSchematic entry,
        int listIndex)
```

Passes all six arguments straight to `super(x, y, width, height, entry, listIndex)`. Mixin does not merge constructors, so the target keeps its own; this declaration only exists because a Java class extending `WidgetListEntryBase` must call one of its constructors, and the compiler needs the matching signature.

---

## 6. `gitmatica$replaceTrackingOverlayActions()`

```java
@Inject(method = "<init>", at = @At("TAIL"))
private void gitmatica$replaceTrackingOverlayActions(...)
```

Runs at the tail of the target constructor, after Litematica has created its own buttons. Sequence:

1. Return if `LvcSchematicPlacementRowActions.isLvcTrackingOverlay(schematic)` is `false`.
2. `this.subWidgets.clear()`  -  drop every stock button for this row.
3. Starting from `buttonY = y + 1` and `right = x + width`, add buttons right-to-left, subtracting each returned width from `right`:
   - `gitmatica.gui.button.loaded_schematics.lvc_close`  -  `closeProject(schematic)`, and on `true` call `parent.refreshEntries()`.
   - `gitmatica.gui.button.lvc_project.export`  -  `exportLoadedOverlay(schematic)`.
   - `gitmatica.gui.button.schematic_placements.lvc_edit`  -  `openProjectEditor(schematic)`.
   - `gitmatica.gui.button.schematic_placements.lvc_manage`  -  `openProjectManager(schematic)`.
4. Assign the remaining `right` to `buttonsStartX`.

The write to `buttonsStartX` happens once, at the end, because it is a single layout edge that Litematica uses when it draws the row label; the intermediate values produced between buttons correspond to no widget boundary.

---

## 7. `gitmatica$renderTrackingOverlayIcon()`

```java
@Inject(method = "render", at = @At("TAIL"))
private void gitmatica$renderTrackingOverlayIcon(...)
```

At the tail of `render`, re-checks `isLvcTrackingOverlay(this.schematic)` and calls `GitmaticaIcons.SCHEMATIC_TYPE_FILE.renderAt(context, x + 2, y + 5, zLevel, false, false)`, drawing the icon over the row's own content at a fixed offset. The mouse coordinates and the selection flag are ignored, and the two trailing `false` flags are passed through to the icon renderer unchanged.

---

## 8. `gitmatica$addButton()`

```java
private int gitmatica$addButton(int right, int y, String translationKey, Runnable action)
```

Creates `new ButtonGeneric(right, y, -1, true, StringUtils.translate(translationKey))`  -  automatic width, enabled, translated label  -  registers it through the inherited `addButton(button, (pressed, mouseButton) -> action.run())`, and returns `button.getWidth() + 1`. The `Runnable` action is invoked on any press, ignoring which mouse button was used. The `+ 1` is the gap that keeps consecutive buttons from touching when the caller subtracts the return value from `right`.
