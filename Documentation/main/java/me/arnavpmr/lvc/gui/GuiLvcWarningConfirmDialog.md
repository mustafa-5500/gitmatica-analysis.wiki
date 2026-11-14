# GuiLvcWarningConfirmDialog

> **Software Detailed Documentation:** [GuiLvcWarningConfirmDialog_SDD.md](./GuiLvcWarningConfirmDialog_SDD.md)  
> **Source File:** [GuiLvcWarningConfirmDialog.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcWarningConfirmDialog.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [GuiLvcWarningConfirmDialog (Constructor)](#guilvcwarningconfirmdialog-constructor)
- [initGui](#initgui)
- [onKeyTyped](#onkeytyped)
- [drawPanelContents](#drawpanelcontents)
- [drawWarningText](#drawwarningtext)
- [createCheckbox](#createcheckbox)
- [createButtons](#createbuttons)
- [confirmAndClose](#confirmandclose)
- [chooseAndClose](#chooseandclose)
- [See Also](#see-also)


## Usage

`GuiLvcWarningConfirmDialog` is the warning prompt used before a destructive or state-replacing LVC action: checkout, discard changes, and clear area. A workflow opens it with `GuiBase.openGui` after the relevant `LvcConfigs.Generic` `SHOW_*_WARNING` flag has been checked, passing the translation keys for title and message, the `ConfigBoolean` that backs the flag, the operation name used for diagnostics, and the confirm/cancel callbacks. The dialog runs those callbacks exactly once, after closing itself; on confirm it also persists the flag as `false` when the user ticks "don't show again".

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcWarningConfirmDialog.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/GuiLvcWarningConfirmDialog.java
skinparam packageStyle rectangle

rectangle "GuiLvcWarningConfirmDialog.java" <<FileLevel>> as file_GuiLvcWarningConfirmDialog {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GuiLvcWarningConfirmDialog {
    component "GuiLvcWarningConfirmDialog.java::<b>chooseAndClose()</b>" <<FunctionLevel>> as m_1
    component "GuiLvcWarningConfirmDialog.java::<b>confirmAndClose()</b>" <<FunctionLevel>> as m_2
    component "GuiLvcWarningConfirmDialog.java::<b>createButtons()</b>" <<FunctionLevel>> as m_3
    component "GuiLvcWarningConfirmDialog.java::<b>createCheckbox()</b>" <<FunctionLevel>> as m_4
    component "GuiLvcWarningConfirmDialog.java::<b>drawPanelContents()</b>" <<FunctionLevel>> as m_5
    component "GuiLvcWarningConfirmDialog.java::<b>drawWarningText()</b>" <<FunctionLevel>> as m_6
    component "GuiLvcWarningConfirmDialog.java::<b>initGui()</b>" <<FunctionLevel>> as m_7
    component "GuiLvcWarningConfirmDialog.java::<b>onKeyTyped()</b>" <<FunctionLevel>> as m_8
  }
}

cloud "addButton()" as ext_4
cloud "info()" as ext_3
cloud "key()" as ext_7
cloud "next()" as ext_5
cloud "run()" as ext_1
cloud "saveToFile()" as ext_2
cloud "wrapTextToWidths()" as ext_6

m_1 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 --> m_1
m_3 --> ext_4
m_3 --> ext_5
m_3 --> m_2
m_3 --> m_1
m_5 --> m_6
m_7 --> ext_6
m_7 --> m_4
m_7 --> m_3
m_8 --> ext_7
m_8 --> m_1
m_8 <--> m_8
@enduml
```

PlantUML sources: [light theme](GuiLvcWarningConfirmDialog_decomposition_light.puml) · [dark theme](GuiLvcWarningConfirmDialog_decomposition_dark.puml)

---

## Fields

- `DIALOG_WIDTH` (`int`)  -  Panel width in pixels: `330`.
- `MIN_DIALOG_HEIGHT` (`int`)  -  Minimum panel height before the wrapped message is measured: `126`.
- `PADDING` (`int`)  -  Content inset from the panel edges: `10`.
- `MESSAGE_Y` (`int`)  -  Offset of the message block from the dialog top: `27`.
- `LINE_HEIGHT` (`int`)  -  Vertical advance per wrapped message line: `12`.
- `CHECKBOX_GAP` (`int`)  -  Gap above and below the "don't show again" checkbox: `7`.
- `BUTTON_HEIGHT` (`int`)  -  Height of the OK/Cancel buttons: `20`.
- `BUTTON_GAP` (`int`)  -  Horizontal gap between adjacent buttons: `4`.
- `BUTTON_MIN_WIDTH` (`int`)  -  Minimum button width: `44`.
- `BUTTON_TEXT_PADDING` (`int`)  -  Horizontal text padding added to the measured label width: `14`.
- `WARNING_COLOR` (`int`)  -  ARGB red used for the warning prefix: `0xFFFF5555`.
- `MESSAGE_COLOR` (`int`)  -  ARGB grey used for the wrapped message text: `0xFFAAAAAA`.
- `showAgainConfig` (`ConfigBoolean`)  -  The global warning flag; set to `false` and saved when the checkbox is ticked.
- `confirmedAction` (`Runnable`)  -  Callback run after a successful OK; owns the actual operation.
- `cancelAction` (`Runnable`)  -  Callback run on Cancel or Escape; typically releases a task handle or closes prepared state.
- `operationName` (`String`)  -  Human-readable operation label used only in the diagnostic log entry.
- `warningPrefix` (`String`)  -  Translated `"gitmatica.gui.label.lvc_project.warning_prefix"` shown inline before the first message line.
- `message` (`String`)  -  The translated message text, wrapped into `lines` during `initGui`.
- `lines` (`List<String>`)  -  Wrapped message lines; starts as `List.of()` and is replaced on every `initGui`.
- `dontShowAgainCheckbox` (`WidgetCheckBox`)  -  The checkbox widget, or `null` before the first `initGui`.
- `handled` (`boolean`)  -  One-shot guard that prevents both callbacks from running.

---

## GuiLvcWarningConfirmDialog (Constructor)

### Signature
```java
GuiLvcWarningConfirmDialog(Screen parent, String titleKey, String messageKey, ConfigBoolean showAgainConfig, String operationName, Runnable confirmedAction, Runnable cancelAction)
```

### Description
Passes the parent, title key, `DIALOG_WIDTH`, `MIN_DIALOG_HEIGHT`, and `PADDING` to the panel base and stores the two callbacks and the operation name. It resolves `warningPrefix` from the fixed label key and `message` from `messageKey` immediately, so the dialog text is fixed at construction time and later language changes do not affect the open screen.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `parent` | `Screen` | Screen rendered behind the dialog. |
| `titleKey` | `String` | Translation key for the panel title. |
| `messageKey` | `String` | Translation key for the warning body; translated without format arguments. |
| `showAgainConfig` | `ConfigBoolean` | Flag cleared and saved when "don't show again" is ticked; must belong to `LvcConfigs.Generic`. |
| `operationName` | `String` | Diagnostic label such as `"LVC Clear Area"`. |
| `confirmedAction` | `Runnable` | Executed after the dialog closes on OK. |
| `cancelAction` | `Runnable` | Executed after the dialog closes on Cancel or Escape. |

### Returns
`GuiLvcWarningConfirmDialog` instance.

---

## initGui

### Signature
```java
public void initGui()
```

### Description
Rebuilds the dialog layout on each screen init: clears the element list, wraps the message with `LvcGuiText.wrapTextToWidths` using a first-line budget reduced by the warning prefix width and a full-width budget afterwards, then grows the panel to `max(MIN_DIALOG_HEIGHT, MESSAGE_Y + messageHeight + CHECKBOX_GAP + 12 + CHECKBOX_GAP + BUTTON_HEIGHT + PADDING)`. It centres the dialog and creates the checkbox and the OK/Cancel row against the new height.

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
Escape triggers `chooseAndClose(cancelAction)` and returns `true`; every other key is forwarded to the base implementation. Escape therefore behaves exactly like the Cancel button and still runs the caller's cleanup.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `input` | `KeyEvent` | Key event delivered by malilib; only `input.key()` is inspected. |

### Returns
`boolean`  -  `true` when the key was consumed.

---

## drawPanelContents

### Signature
```java
protected void drawPanelContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

### Description
Delegates to `drawWarningText`; the mouse coordinates and partial-tick value are unused because the message is static.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context supplied by malilib. |
| `mouseX` | `int` | Cursor X in screen space (unused). |
| `mouseY` | `int` | Cursor Y in screen space (unused). |
| `partialTicks` | `float` | Frame interpolation factor (unused). |

### Returns
`void`

---

## drawWarningText

### Signature
```java
private void drawWarningText(GuiContext ctx)
```

### Description
Draws `warningPrefix` in `WARNING_COLOR` at `dialogLeft + PADDING`, `dialogTop + MESSAGE_Y`, then draws each wrapped line starting at the x position just after the prefix, in `MESSAGE_COLOR`, advancing `LINE_HEIGHT` per line. The second line (`i == 1`) resets x to the left padding so continuation lines start at the content edge rather than under the prefix.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context supplied by malilib. |

### Returns
`void`

---

## createCheckbox

### Signature
```java
private void createCheckbox(int yOffset)
```

### Description
Creates the "don't show again" `WidgetCheckBox` at `dialogLeft + PADDING`, `dialogTop + yOffset` using the Litematica `CHECKBOX_UNSELECTED`/`CHECKBOX_SELECTED` icons and the translated label `"gitmatica.gui.label.lvc_project.dont_show_warning_again"`. The widget is stored in `dontShowAgainCheckbox` and registered with `addWidget` so malilib drives its clicks.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `yOffset` | `int` | Vertical offset from `dialogTop`, computed as `MESSAGE_Y + messageHeight + CHECKBOX_GAP`. |

### Returns
`void`

---

## createButtons

### Signature
```java
private void createButtons()
```

### Description
Builds the OK/Cancel row at the dialog's bottom edge using a `LvcButtonRowLayout` anchored at `dialogLeft + PADDING`, `dialogTop + dialogHeight - PADDING - BUTTON_HEIGHT` with the dialog's height, gap, minimum width, and text padding. OK runs `confirmAndClose`; Cancel runs `chooseAndClose(cancelAction)`.

### Parameters
None.

### Returns
`void`

---

## confirmAndClose

### Signature
```java
private void confirmAndClose()
```

### Description
When the checkbox exists and is ticked, sets `showAgainConfig` to `false`, calls `Configs.saveToFile()` so the Litematica config file persists the change, and logs `"{} warning disabled by global config"` with `operationName` at info level. It then closes through `chooseAndClose(confirmedAction)`.

### Parameters
None.

### Returns
`void`

---

## chooseAndClose

### Signature
```java
private void chooseAndClose(Runnable action)
```

### Description
Guards against double dispatch with the `handled` flag, then marks the dialog handled, closes the screen, and runs `action`. Because the flag is set before the callback, a second click or a key press arriving in the same frame cannot run the other callback.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `action` | `Runnable` | Callback to run after closing. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [GuiLvcWarningConfirmDialog_SDD.md](./GuiLvcWarningConfirmDialog_SDD.md)
