# MixinBlockMismatchInfo — Software Detailed Design

> **API Documentation:** [MixinBlockMismatchInfo.md](./MixinBlockMismatchInfo.md)  
> **Source File:** [MixinBlockMismatchInfo.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/gui/widget/MixinBlockMismatchInfo.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `gitmatica$beforeHeader()`](#4-gitmaticabeforeheader)
- [5. `gitmatica$afterHeader()`](#5-gitmaticaafterheader)
- [6. `gitmatica$useChangeHeaders()`](#6-gitmaticausechangeheaders)


## Usage

Mixin applies this class to Litematica's `WidgetSchematicVerificationResult.BlockMismatchInfo` at class load, and the hooks run on the client thread while the verification-result widget renders its rows. The class is stateless: each header rewrite re-checks the currently selected placement, so switching from a tracking placement to an ordinary one restores Litematica's labels on the next render. Gitmatica code never constructs or calls it.

---

## 1. Overview

Gitmatica's change viewer presents a comparison as "Before" and "After", using the translation keys `gitmatica.gui.label.lvc_change_viewer.before` and `gitmatica.gui.label.lvc_change_viewer.after`. Litematica's verification-result widget renders the same two sides of a block mismatch with its own header keys. When the rows belong to one of Gitmatica's tracking overlays, both screens describe the same comparison, so the widget adopts Gitmatica's terminology through two `@ModifyArg` hooks on `BlockMismatchInfo.render`.

Each hook targets one `StringUtils.translate(String, Object[])` invocation inside `render`, selected by `ordinal` (0 for the before column, 1 for the after column) with `index = 0` so only the translation key is replaced. The format arguments passed to the translate call are preserved because only argument 0 is rewritten. Both hooks consult the shared predicate `gitmatica$useChangeHeaders()`, which reads the selected placement from `DataManager` and delegates to [`LvcTrackingOverlayService.isSemanticTrackingPlacement`](../../../overlay/LvcTrackingOverlayService.md).

That predicate accepts a placement only when its schematic file sits in the generated tracking cache under the repository's `.git` directory, so a normal schematic loaded from disk keeps Litematica's headers even if it happens to be the selected placement. A null selection is rejected inside the predicate, which is why the hooks need no explicit null check. The class declares no fields and no constructor. Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `MixinBlockMismatchInfo.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/gui/widget/MixinBlockMismatchInfo.java
skinparam packageStyle rectangle

rectangle "MixinBlockMismatchInfo.java" <<FileLevel>> as file_MixinBlockMismatchInfo {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinBlockMismatchInfo {
    component "MixinBlockMismatchInfo.java::<b>afterHeader()</b>" <<FunctionLevel>> as m_1
    component "MixinBlockMismatchInfo.java::<b>beforeHeader()</b>" <<FunctionLevel>> as m_2
    component "MixinBlockMismatchInfo.java::<b>useChangeHeaders()</b>" <<FunctionLevel>> as m_3
  }
}

cloud "isSemanticTrackingPlacement()" as ext_1

m_1 <--> m_3
m_2 <--> m_3
m_3 --> ext_1
@enduml
```

PlantUML sources: [light theme](MixinBlockMismatchInfo_decomposition_light.puml) · [dark theme](MixinBlockMismatchInfo_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.mixin.gui.widget;
```

```java
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.ModifyArg;

import fi.dy.masa.litematica.data.DataManager;
import fi.dy.masa.litematica.gui.widgets.WidgetSchematicVerificationResult.BlockMismatchInfo;
import fi.dy.masa.litematica.schematic.placement.SchematicPlacement;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayService;
```

- Mixin runtime (`Mixin`, `At`, `ModifyArg`)  -  target declaration and the argument-rewriting hooks.
- Litematica (`DataManager`, `BlockMismatchInfo`, `SchematicPlacement`)  -  the target nested widget type, the selected-placement lookup and its type.
- Gitmatica [`LvcTrackingOverlayService`](../../../overlay/LvcTrackingOverlayService.md)  -  decides whether the selected placement is a semantic tracking placement.

The nested Litematica type is imported directly (`WidgetSchematicVerificationResult.BlockMismatchInfo`), so the `@Mixin(BlockMismatchInfo.class)` annotation names the exact class being transformed.

---

## 3. Class Declaration

```java
@Mixin(BlockMismatchInfo.class)
abstract class MixinBlockMismatchInfo
{
```

`BlockMismatchInfo` is the per-row widget nested in Litematica's `WidgetSchematicVerificationResult`; the mixin adds no state and only rewrites arguments, so the class is package-private and `abstract`. Mixin merges the handlers into the widget instance, and no Gitmatica code refers to the mixin type.

---

## 4. `gitmatica$beforeHeader()`

```java
@ModifyArg(
        method = "render",
        at = @At(
                value = "INVOKE",
                target = "Lfi/dy/masa/malilib/util/StringUtils;translate(Ljava/lang/String;[Ljava/lang/Object;)Ljava/lang/String;",
                ordinal = 0),
        index = 0)
private String gitmatica$beforeHeader(String original)
```

The injection rewrites argument 0 of the first matching `translate` call in `render`. `ordinal = 0` counts matching invocations from the start of the method, and the before column is the first header the widget draws; `index = 0` selects the translation key rather than a format argument, so the rendered label changes without disturbing the formatting values.

The handler returns `"gitmatica.gui.label.lvc_change_viewer.before"` when `gitmatica$useChangeHeaders()` is true and `original` otherwise. It never throws and performs no allocation beyond returning an existing string constant.

---

## 5. `gitmatica$afterHeader()`

```java
@ModifyArg(
        method = "render",
        at = @At(
                value = "INVOKE",
                target = "Lfi/dy/masa/malilib/util/StringUtils;translate(Ljava/lang/String;[Ljava/lang/Object;)Ljava/lang/String;",
                ordinal = 1),
        index = 0)
private String gitmatica$afterHeader(String original)
```

The after column uses the same rewrite with `ordinal = 1`, the second matching `translate` call in `render`. The two ordinals are the only thing keeping the hooks apart; if Litematica's `render` gained or lost an earlier `translate(String, Object[])` call, the ordinals would have to be re-checked against the new method body. The handler returns `"gitmatica.gui.label.lvc_change_viewer.after"` when `gitmatica$useChangeHeaders()` is true and `original` otherwise.

---

## 6. `gitmatica$useChangeHeaders()`

```java
private boolean gitmatica$useChangeHeaders()
```

The predicate reads the selected placement with `DataManager.getSchematicPlacementManager().getSelectedSchematicPlacement()` and returns `LvcTrackingOverlayService.isSemanticTrackingPlacement(placement)`. That method is null-safe by contract — a null placement yields `false` — and otherwise inspects `placement.getSchematicFile()`: the file name must be a generated `tracking-overlay…` cache name, its directory must be `lvc-cache`, and that directory's parent must be named `.git`.

The check is deliberately path-based rather than identity-based, so it keeps working after a placement is reloaded and a new `SchematicPlacement` object points at the same generated cache file. Because both hooks call the predicate on every render, the labels follow the selection without any cached decision.
