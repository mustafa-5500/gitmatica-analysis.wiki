# GuiLvcNoticeDialog

> **Software Detailed Documentation:** [GuiLvcNoticeDialog_SDD.md](./GuiLvcNoticeDialog_SDD.md)  
> **Source File:** [GuiLvcNoticeDialog.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcNoticeDialog.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [GuiLvcNoticeDialog (Constructor)](#guilvcnoticedialog-constructor)
- [GuiLvcNoticeDialog (Constructor, width and padding)](#guilvcnoticedialog-constructor-width-and-padding)
- [initGui](#initgui)
- [onKeyTyped](#onkeytyped)
- [drawPanelContents](#drawpanelcontents)
- [See Also](#see-also)


## Usage

`GuiLvcNoticeDialog` is the generic modal notice used across the GUI package: [`LvcOperationCoordinator`](./LvcOperationCoordinator.md) opens it for the unsaved-changes block, `LvcInterruptedOperationPrompts` and `LvcProjectRecoveryWorkflow` use it for cancelled or unreadable-operation reports. It shows a translated title, a translated and word-wrapped message in a caller-chosen colour, and a single OK button (Escape also closes it); it has no confirm path and returns nothing. Callers construct it with translation keys plus optional format arguments and open it with `GuiBase.openGui`, normally passing [`GuiLvcProjectController`](./GuiLvcProjectController.md) `gui` (or a notice parent resolved by `LvcOperationCoordinator.confirmParent`) as the parent screen.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcNoticeDialog.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/GuiLvcNoticeDialog.java
skinparam packageStyle rectangle

rectangle "GuiLvcNoticeDialog.java" <<FileLevel>> as file_GuiLvcNoticeDialog {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GuiLvcNoticeDialog {
    component "GuiLvcNoticeDialog.java::<b>drawPanelContents()</b>" <<FunctionLevel>> as m_1
    component "GuiLvcNoticeDialog.java::<b>initGui()</b>" <<FunctionLevel>> as m_2
    component "GuiLvcNoticeDialog.java::<b>onKeyTyped()</b>" <<FunctionLevel>> as m_3
  }
}

cloud "addButton()" as ext_2
cloud "key()" as ext_4
cloud "next()" as ext_3
cloud "wrapTextToWidth()" as ext_1

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_3 --> ext_4
m_3 <--> m_3
@enduml
```

PlantUML sources: [light theme](GuiLvcNoticeDialog_decomposition_light.puml) · [dark theme](GuiLvcNoticeDialog_decomposition_dark.puml)

---

## Fields

- `DEFAULT_DIALOG_WIDTH` (`int`)  -  `360`; width used by the short constructor.
- `MIN_DIALOG_HEIGHT` (`int`)  -  `92`; floor for the computed height, applied both in the constructor and in `initGui`.
- `DEFAULT_PADDING` (`int`)  -  `10`; padding used by the short constructor.
- `BUTTON_HEIGHT` (`int`)  -  `20`; height of the OK button and one term of the height formula.
- `LINE_HEIGHT` (`int`)  -  `12`; vertical step between wrapped message lines.
- `message` (`String`)  -  The already-translated message text captured in the constructor; args are not retained.
- `textColor` (`int`)  -  ARGB colour applied to every message line.
- `configuredWidth` (`int`)  -  Requested width clamped to at least `180`; used both as the dialog width and as the wrap width basis.
- `padding` (`int`)  -  Requested padding clamped to at least `4`; used for text insets, the OK button position and the height formula.
- `lines` (`List<String>`)  -  Wrapped message lines produced by `initGui`; starts as `List.of()` and is replaced on every init, so it is never `null`.

---

## GuiLvcNoticeDialog (Constructor)

### Signature
```java
GuiLvcNoticeDialog(Screen parent, String titleKey, String messageKey, int textColor, Object... args)
```

### Description
Convenience constructor that delegates to the full constructor with `DEFAULT_DIALOG_WIDTH` (`360`) and `DEFAULT_PADDING` (`10`). It creates no state of its own; every value is passed through unchanged.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `parent` | `Screen` | Screen rendered behind the panel; may be null, in which case the base class skips the background render. |
| `titleKey` | `String` | Translation key for the dialog title, translated by `GuiLvcPanelDialog`. |
| `messageKey` | `String` | Translation key for the message, translated immediately in the constructor. |
| `textColor` | `int` | ARGB colour for the message lines. |
| `args` | `Object...` | Format arguments forwarded to `StringUtils.translate`. |

### Returns
`GuiLvcNoticeDialog` instance.

---

## GuiLvcNoticeDialog (Constructor, width and padding)

### Signature
```java
GuiLvcNoticeDialog(Screen parent, int configuredWidth, int padding, String titleKey, String messageKey, int textColor, Object... args)
```

### Description
Calls `super(parent, titleKey, Math.max(180, configuredWidth), MIN_DIALOG_HEIGHT, Math.max(4, padding))` so the base class stores the parent, translates the title and applies the clamped width/padding with the minimum height, then stores `message = StringUtils.translate(messageKey, args)`, the text colour and the clamped width and padding. Translation therefore happens once at construction, using the language active when the dialog is created. The final height is not decided here; `initGui` computes it from the wrapped line count.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `parent` | `Screen` | Screen rendered behind the panel; may be null. |
| `configuredWidth` | `int` | Requested dialog width; values below `180` are raised to `180`. |
| `padding` | `int` | Requested inner padding; values below `4` are raised to `4`. |
| `titleKey` | `String` | Translation key for the title. |
| `messageKey` | `String` | Translation key for the message body. |
| `textColor` | `int` | ARGB colour for the message lines. |
| `args` | `Object...` | Format arguments forwarded to `StringUtils.translate` and then discarded. |

### Returns
`GuiLvcNoticeDialog` instance.

---

## initGui

### Signature
```java
public void initGui()
```

### Description
Clears the old widgets, then wraps `message` with `LvcGuiText.wrapTextToWidth(message, configuredWidth - padding * 2, this::getStringWidth)`, stores the result in `lines`, and computes `dialogHeight = Math.max(MIN_DIALOG_HEIGHT, padding + 16 + lines.size() * LINE_HEIGHT + 14 + BUTTON_HEIGHT + padding)`. It applies that size with `setWidthAndHeight(configuredWidth, dialogHeight)` and calls `centerOnScreen()`. The OK button  -  label translated from `malilib.gui.button.ok`  -  is created from an `LvcButtonRowLayout` at `dialogLeft + padding`, `dialogTop + dialogHeight - padding - BUTTON_HEIGHT`, height `BUTTON_HEIGHT`, gap `0`, minimum width `50` and text padding `18`, and closes the dialog with `closeGui(true)`.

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
Closes the dialog with `closeGui(true)` and returns `true` when the pressed key is `KeyCodes.KEY_ESCAPE`; every other key is forwarded to `super.onKeyTyped`. The dialog therefore never traps the player and always has an immediate dismissal path in addition to the OK button.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `input` | `KeyEvent` | Key event; only `input.key()` is inspected. |

### Returns
`boolean`  -  `true` when Escape was handled, otherwise the base-class result.

---

## drawPanelContents

### Signature
```java
protected void drawPanelContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

### Description
Draws the wrapped lines with `drawStringWithShadow`, starting at `dialogLeft + padding`, `dialogTop + 28` (below the panel title) and advancing `LINE_HEIGHT` per line, all in `textColor`. Nothing else is drawn here; the border, background, title and OK button come from `GuiLvcPanelDialog`. If `lines` is empty nothing is rendered, which can only happen before the first `initGui`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context passed to `drawStringWithShadow`. |
| `mouseX` | `int` | Cursor x; unused. |
| `mouseY` | `int` | Cursor y; unused. |
| `partialTicks` | `float` | Frame interpolation factor; unused. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [GuiLvcNoticeDialog_SDD.md](./GuiLvcNoticeDialog_SDD.md)
