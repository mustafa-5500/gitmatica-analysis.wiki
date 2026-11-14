# MixinWidgetSchematicPlacement

> **Software Detailed Documentation:** [MixinWidgetSchematicPlacement_SDD.md](./MixinWidgetSchematicPlacement_SDD.md)  
> **Source File:** [MixinWidgetSchematicPlacement.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/gui/widget/MixinWidgetSchematicPlacement.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [MixinWidgetSchematicPlacement (Constructor)](#mixinwidgetschematicplacement-constructor)
- [gitmatica$replaceTrackingOverlayActions](#gitmaticareplacetrackingoverlayactions)
- [gitmatica$renderTrackingOverlayIcon](#gitmaticarendertrackingoverlayicon)
- [gitmatica$addButton](#gitmaticaaddbutton)
- [See Also](#see-also)


## Usage

`MixinWidgetSchematicPlacement` rebuilds the button row of Litematica's schematic-placement list entry for LVC tracking overlays: it keeps an enabled/disabled toggle and adds project-editor and project-manager buttons, replacing the stock placement buttons, and it draws a file-type icon in front of the name. Mixin applies it to `fi.dy.masa.litematica.gui.widgets.WidgetSchematicPlacement` at class load, so the hooks run whenever Litematica constructs or renders such a row on the GUI thread. Every Gitmatica action is gated on [`LvcSchematicPlacementRowActions`](../../../gui/LvcSchematicPlacementRowActions.md)`.isLvcTrackingOverlay(placement)`; rows for ordinary placements are left untouched.

---

## Decomposition Diagram

Function-level call decomposition for `MixinWidgetSchematicPlacement.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `GITMATICA_BUTTON_GAP` (`int`)  -  `private static final`, value `2`; horizontal gap in pixels kept between adjacent Gitmatica buttons and between the toggle and the button to its left.

---

## MixinWidgetSchematicPlacement (Constructor)

### Signature
```java
protected MixinWidgetSchematicPlacement(
        int x,
        int y,
        int width,
        int height,
        SchematicPlacement entry,
        int listIndex)
```

### Description
Delegates to `WidgetListEntryBase`. It exists only because the mixin extends the target's superclass to reach the protected `subWidgets`, `x`, `y`, `zLevel`, and `addButton` members; the target's constructor is not replaced and this constructor is never executed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Row x coordinate, forwarded to the superclass. |
| `y` | `int` | Row y coordinate, forwarded to the superclass. |
| `width` | `int` | Row width, forwarded to the superclass; the buttons are laid out from `x + width - 2`. |
| `height` | `int` | Row height, forwarded to the superclass. |
| `entry` | `SchematicPlacement` | Row entry, forwarded to the superclass. |
| `listIndex` | `int` | Index of the row in its list, forwarded to the superclass. |

### Returns
`MixinWidgetSchematicPlacement` instance.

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
        SchematicPlacement placement,
        int listIndex,
        WidgetListSchematicPlacements parent,
        CallbackInfo callbackInfo)
```

### Description
Injects at the end of the target constructor and returns immediately unless `LvcSchematicPlacementRowActions.isLvcTrackingOverlay(placement)` is true. It clears `subWidgets`, then places a `ButtonOnOff` at `x + width - 2` using the translation key `litematica.gui.button.schematic_placements.placement_enabled` and `placement.isEnabled()`; pressing it calls `placement.toggleEnabled()` and `parent.refreshEntries()`. Two Gitmatica buttons follow to its left  -  `gitmatica.gui.button.schematic_placements.lvc_edit` and `gitmatica.gui.button.schematic_placements.lvc_manage`  -  and the final left edge is written to the target's `buttonsStartX`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Row x coordinate from the target constructor. |
| `y` | `int` | Row y coordinate; buttons are placed at `y + 1`. |
| `width` | `int` | Row width; the toggle starts at `x + width - 2`. |
| `height` | `int` | Row height; not used. |
| `odd` | `boolean` | Alternating-row flag from the target constructor; not used. |
| `placement` | `SchematicPlacement` | Placement the row represents; drives the tracking check, the toggle state, and both actions. |
| `listIndex` | `int` | Row index from the target constructor; not used. |
| `parent` | `WidgetListSchematicPlacements` | Owning list; refreshed after the toggle flips. |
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
Reads the target's `placement` field through a cast and, when it is an LVC tracking overlay, draws `GitmaticaIcons.SCHEMATIC_TYPE_FILE` at `x + 2, y + 5` using the row's `zLevel`. Mouse coordinates and the selection flag are unused.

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
Creates a `ButtonGeneric` at `right` with automatic width (`-1`) and a translated label, registers it through the inherited `addButton(button, (pressed, mouseButton) -> action.run())`, and returns `button.getX() - GITMATICA_BUTTON_GAP`  -  the left edge to pass for the next button.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `right` | `int` | Left edge to place the button at. |
| `y` | `int` | Button y coordinate (row `y + 1`). |
| `translationKey` | `String` | Translation key resolved through `StringUtils.translate`. |
| `action` | `Runnable` | Action invoked on button press. |

### Returns
`int`  -  the created button's x coordinate minus `GITMATICA_BUTTON_GAP`.

---

## See Also

- **Software Detailed Design:** [MixinWidgetSchematicPlacement_SDD.md](./MixinWidgetSchematicPlacement_SDD.md)
