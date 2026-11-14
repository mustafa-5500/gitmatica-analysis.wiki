# MixinWidgetSchematicEntry

> **Software Detailed Documentation:** [MixinWidgetSchematicEntry_SDD.md](./MixinWidgetSchematicEntry_SDD.md)  
> **Source File:** [MixinWidgetSchematicEntry.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/gui/widget/MixinWidgetSchematicEntry.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [MixinWidgetSchematicEntry (Constructor)](#mixinwidgetschematicentry-constructor)
- [gitmatica$replaceTrackingOverlayActions](#gitmaticareplacetrackingoverlayactions)
- [gitmatica$renderTrackingOverlayIcon](#gitmaticarendertrackingoverlayicon)
- [gitmatica$addButton](#gitmaticaaddbutton)
- [See Also](#see-also)


## Usage

`MixinWidgetSchematicEntry` repurposes the row of Litematica's "loaded schematics" list for LVC tracking overlays: instead of the stock buttons it installs a project-manager, project-editor, export, and close action, and it draws a file-type icon in front of the name. Mixin applies it to `fi.dy.masa.litematica.gui.widgets.WidgetSchematicEntry` at class load, so the hooks run whenever Litematica constructs or renders such a row; no Gitmatica code calls the class. All state comes from the row's own `schematic` field, and every action is gated on [`LvcSchematicPlacementRowActions`](../../../gui/LvcSchematicPlacementRowActions.md)`.isLvcTrackingOverlay(schematic)`, so rows for plain Litematica schematics keep their original buttons.

---

## Decomposition Diagram

Function-level call decomposition for `MixinWidgetSchematicEntry.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `parent` (`WidgetListLoadedSchematics`)  -  `@Shadow @Final` accessor to the owning list widget; `gitmatica$replaceTrackingOverlayActions` calls `parent.refreshEntries()` after a successful close so the removed overlay disappears from the list.
- `schematic` (`LitematicaSchematic`)  -  `@Shadow @Final` accessor to the row's schematic; every Gitmatica action and both visibility checks read it.
- `buttonsStartX` (`int`)  -  `@Shadow @Final @Mutable` accessor to the x coordinate where Litematica starts laying out the row's own buttons; `@Mutable` because the injected handler overwrites it with the left edge left over after the Gitmatica buttons are placed.

---

## MixinWidgetSchematicEntry (Constructor)

### Signature
```java
protected MixinWidgetSchematicEntry(
        int x,
        int y,
        int width,
        int height,
        LitematicaSchematic entry,
        int listIndex)
```

### Description
Delegates to `WidgetListEntryBase`. It exists only because the mixin extends the target's superclass to reach the protected `subWidgets`, `x`, `y`, `zLevel`, and `addButton` members; the target's constructor is not replaced, and this constructor is never executed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Row x coordinate, forwarded to the superclass. |
| `y` | `int` | Row y coordinate, forwarded to the superclass. |
| `width` | `int` | Row width, forwarded to the superclass. |
| `height` | `int` | Row height, forwarded to the superclass. |
| `entry` | `LitematicaSchematic` | Row entry, forwarded to the superclass. |
| `listIndex` | `int` | Index of the row in its list, forwarded to the superclass. |

### Returns
`MixinWidgetSchematicEntry` instance.

---

## gitmatica$replaceTrackingOverlayActions

### Signature
```java
@Inject(method = "<init>", at = @At("TAIL"))
private void gitmatica$replaceTrackingOverlayActions(
        int x,
        int y,
        int width,
        int height,
        boolean odd,
        LitematicaSchematic schematic,
        int listIndex,
        WidgetListLoadedSchematics parent,
        CallbackInfo callbackInfo)
```

### Description
Injects at the end of the target constructor. It returns immediately unless `LvcSchematicPlacementRowActions.isLvcTrackingOverlay(schematic)` is true; otherwise it clears `subWidgets` to discard Litematica's buttons and adds four new ones right-to-left from `x + width`: `gitmatica.gui.button.loaded_schematics.lvc_close` (calls `closeProject` and refreshes `parent` on success), `gitmatica.gui.button.lvc_project.export` (`exportLoadedOverlay`), `gitmatica.gui.button.schematic_placements.lvc_edit` (`openProjectEditor`), and `gitmatica.gui.button.schematic_placements.lvc_manage` (`openProjectManager`). The remaining left edge is written to `buttonsStartX`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Row x coordinate from the target constructor. |
| `y` | `int` | Row y coordinate from the target constructor. |
| `width` | `int` | Row width; the buttons are laid out from `x + width`. |
| `height` | `int` | Row height; not used. |
| `odd` | `boolean` | Alternating-row flag from the target constructor; not used. |
| `schematic` | `LitematicaSchematic` | Schematic the row represents; drives the tracking-overlay check and all actions. |
| `listIndex` | `int` | Row index from the target constructor; not used. |
| `parent` | `WidgetListLoadedSchematics` | Owning list; refreshed after a successful close. |
| `callbackInfo` | `CallbackInfo` | Injection callback; never cancelled. |

### Returns
`void`

---

## gitmatica$renderTrackingOverlayIcon

### Signature
```java
@Inject(method = "render", at = @At("TAIL"))
private void gitmatica$renderTrackingOverlayIcon(
        GuiContext context,
        int mouseX,
        int mouseY,
        boolean selected,
        CallbackInfo callbackInfo)
```

### Description
After the row has rendered, draws `GitmaticaIcons.SCHEMATIC_TYPE_FILE` at `x + 2, y + 5` with the row's `zLevel` when the entry is an LVC tracking overlay, marking the row as a Gitmatica-managed file. Mouse coordinates and the selection flag are unused.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `context` | `GuiContext` | GUI render context passed through to the icon renderer. |
| `mouseX` | `int` | Cursor x; not used. |
| `mouseY` | `int` | Cursor y; not used. |
| `selected` | `boolean` | Row selection state; not used. |
| `callbackInfo` | `CallbackInfo` | Injection callback; never cancelled. |

### Returns
`void`

---

## gitmatica$addButton

### Signature
```java
private int gitmatica$addButton(int right, int y, String translationKey, Runnable action)
```

### Description
Builds a `ButtonGeneric` anchored at `right` with automatic width (`-1`), translated label, and the inherited `addButton` listener wrapper, then returns `button.getWidth() + 1`  -  the number of pixels the caller must subtract to place the next button to its left, including a one-pixel gap.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `right` | `int` | Left edge to place the button at; the caller passes the running right-to-left position. |
| `y` | `int` | Button y coordinate (row `y + 1`). |
| `translationKey` | `String` | Translation key resolved through `StringUtils.translate`. |
| `action` | `Runnable` | Action invoked on button press; may be any of the four row actions. |

### Returns
`int`  -  the width of the created button plus one.

---

## See Also

- **Software Detailed Design:** [MixinWidgetSchematicEntry_SDD.md](./MixinWidgetSchematicEntry_SDD.md)
