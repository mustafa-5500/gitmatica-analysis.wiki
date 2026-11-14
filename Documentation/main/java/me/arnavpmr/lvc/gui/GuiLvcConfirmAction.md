# GuiLvcConfirmAction

> **Software Detailed Documentation:** [GuiLvcConfirmAction_SDD.md](./GuiLvcConfirmAction_SDD.md)  
> **Source File:** [GuiLvcConfirmAction.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcConfirmAction.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [GuiLvcConfirmAction (Constructor)](#guilvcconfirmaction-constructor)
- [initGui](#initgui)
- [onKeyTyped](#onkeytyped)
- [drawTitle](#drawtitle)
- [See Also](#see-also)


## Usage

`GuiLvcConfirmAction` is the modal yes/no dialog Gitmatica uses before destructive or state-changing project actions. It is a thin, package-private subclass of malilib's `GuiConfirmAction`: the constructor forwards the width, title key, `IConfirmationListener`, parent screen, message key, and format arguments to the superclass, which lays out the message and the OK/CANCEL buttons and invokes the listener. Callers build it inline and hand it to `GuiBase.openGui`, for example `GuiLvcProjectController.updateAreas` (update-areas confirmation) and [`GuiLvcProjectBrowser`](./GuiLvcProjectBrowser.md).confirmDeleteSelectedProject (project deletion). The overrides only harden the screen lifecycle: rebuild without duplicate widgets, Escape as an explicit cancel, and no duplicate title.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcConfirmAction.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/GuiLvcConfirmAction.java
skinparam packageStyle rectangle

rectangle "GuiLvcConfirmAction.java" <<FileLevel>> as file_GuiLvcConfirmAction {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GuiLvcConfirmAction {
    component "GuiLvcConfirmAction.java::<b>drawTitle()</b>" <<FunctionLevel>> as m_1
    component "GuiLvcConfirmAction.java::<b>initGui()</b>" <<FunctionLevel>> as m_2
    component "GuiLvcConfirmAction.java::<b>onKeyTyped()</b>" <<FunctionLevel>> as m_3
  }
}

cloud "debug()" as ext_2
cloud "key()" as ext_1
cloud "onActionCancelled()" as ext_3

m_2 --> m_2
m_3 --> ext_1
m_3 --> ext_2
m_3 --> ext_3
m_3 <--> m_3
@enduml
```

PlantUML sources: [light theme](GuiLvcConfirmAction_decomposition_light.puml) · [dark theme](GuiLvcConfirmAction_decomposition_dark.puml)

---

## GuiLvcConfirmAction (Constructor)

### Signature
```java
GuiLvcConfirmAction(int width, String titleKey, IConfirmationListener listener, @Nullable Screen parent,
                    String messageKey, Object... args)
```

### Description
Passes every argument unchanged to `super(...)`; the superclass owns the message text, the OK/CANCEL buttons, and the confirm/cancel callbacks. No validation, defaulting, or side effect happens in this constructor, so the listener and keys must already be valid. The two in-tree callers both use a width of `420`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `width` | `int` | Dialog width in GUI pixels; `420` in both current call sites. |
| `titleKey` | `String` | Translation key for the dialog title. |
| `listener` | `IConfirmationListener` | Callback invoked on confirm or cancel; must be non-null. |
| `parent` | `Screen` | Screen restored after closing; may be `null` when there is no parent. |
| `messageKey` | `String` | Translation key for the dialog body text. |
| `args` | `Object...` | Format arguments substituted into the translated message. |

### Returns
`GuiLvcConfirmAction` instance.

---

## initGui

### Signature
```java
public void initGui()
```

### Description
Rebuilds the dialog in three steps: `clearElements()` drops any widgets from a previous initialization, `centerOnScreen()` re-centres the dialog for the current screen size, then `super.initGui()` recreates the message lines and the OK/CANCEL buttons. The clear-first ordering keeps a resize or a second initialization from stacking duplicate widgets.

### Parameters
None.

### Returns
`void`

---

## onKeyTyped

### Signature
```java
public boolean onKeyTyped(KeyEvent input)
```

### Description
Handles Escape locally: it logs `GuiLvcConfirmAction: cancelling via Escape title='...'` through `LvcDiagnostics.debug`, calls `listener.onActionCancelled()`, closes the GUI with `closeGui(input.hasShiftDown() == false)` (the parent is restored unless Shift is held) and returns `true` to consume the key. Every other key is forwarded to `super.onKeyTyped`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `input` | `KeyEvent` | Key event supplied by the screen; only its key code and Shift state are read. |

### Returns
`boolean`  -  `true` when the event was Escape and was consumed, otherwise the superclass result.

---

## drawTitle

### Signature
```java
protected void drawTitle(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

### Description
Empty override whose only content is a comment: `GuiConfirmAction` already draws the title inside the dialog box, so calling through would render the title a second time. It draws nothing and returns immediately; the parameters are unused.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context, unused. |
| `mouseX` | `int` | Cursor X, unused. |
| `mouseY` | `int` | Cursor Y, unused. |
| `partialTicks` | `float` | Frame interpolation factor, unused. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [GuiLvcConfirmAction_SDD.md](./GuiLvcConfirmAction_SDD.md)
