# GuiLvcDeleteVersionDialog

> **Software Detailed Documentation:** [GuiLvcDeleteVersionDialog_SDD.md](./GuiLvcDeleteVersionDialog_SDD.md)  
> **Source File:** [GuiLvcDeleteVersionDialog.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcDeleteVersionDialog.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [GuiLvcDeleteVersionDialog (Constructor)](#guilvcdeleteversiondialog-constructor)
- [initGui](#initgui)
- [onKeyTyped](#onkeytyped)
- [drawPanelContents](#drawpanelcontents)
- [createButtons](#createbuttons)
- [chooseAndClose](#chooseandclose)
- [See Also](#see-also)


## Usage

`GuiLvcDeleteVersionDialog` is the modal three-way prompt used when the latest saved version is deleted, whether from the "Undo Last Save" hotkey or the commit row's delete-latest-version button. `LvcVersionDeleteWorkflow.prompt` opens it with `GuiBase.openGui`, using `LvcOperationCoordinator.confirmParent(controller)` as the parent screen and three `Runnable` callbacks (keep changes, delete changes, cancel), so the workflow keeps ownership of all repository work. The dialog only collects the choice; construct it on the client thread and expect exactly one callback to run per instance.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcDeleteVersionDialog.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/GuiLvcDeleteVersionDialog.java
skinparam packageStyle rectangle

rectangle "GuiLvcDeleteVersionDialog.java" <<FileLevel>> as file_GuiLvcDeleteVersionDialog {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GuiLvcDeleteVersionDialog {
    component "GuiLvcDeleteVersionDialog.java::<b>chooseAndClose()</b>" <<FunctionLevel>> as m_1
    component "GuiLvcDeleteVersionDialog.java::<b>createButtons()</b>" <<FunctionLevel>> as m_2
    component "GuiLvcDeleteVersionDialog.java::<b>drawPanelContents()</b>" <<FunctionLevel>> as m_3
    component "GuiLvcDeleteVersionDialog.java::<b>initGui()</b>" <<FunctionLevel>> as m_4
    component "GuiLvcDeleteVersionDialog.java::<b>onKeyTyped()</b>" <<FunctionLevel>> as m_5
  }
}

cloud "addButton()" as ext_2
cloud "key()" as ext_5
cloud "next()" as ext_3
cloud "run()" as ext_1
cloud "wrapTextToWidth()" as ext_4

m_1 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 --> m_1
m_4 --> ext_4
m_4 --> m_2
m_5 --> ext_5
m_5 --> m_1
m_5 <--> m_5
@enduml
```

PlantUML sources: [light theme](GuiLvcDeleteVersionDialog_decomposition_light.puml) · [dark theme](GuiLvcDeleteVersionDialog_decomposition_dark.puml)

---

## Fields

- `DIALOG_WIDTH` (`int`)  -  `340`; fixed panel width in GUI pixels.
- `MIN_DIALOG_HEIGHT` (`int`)  -  `92`; lower bound for the height `initGui` computes.
- `PADDING` (`int`)  -  `10`; panel inset used for text, buttons, and the title.
- `BUTTON_HEIGHT` (`int`)  -  `20`; height of each action button.
- `BUTTON_GAP` (`int`)  -  `4`; horizontal space between action buttons.
- `BUTTON_MIN_WIDTH` (`int`)  -  `48`; minimum button width before text width is considered.
- `BUTTON_TEXT_PADDING` (`int`)  -  `12`; horizontal padding added to the measured label width.
- `LINE_HEIGHT` (`int`)  -  `12`; vertical advance per wrapped message line.
- `MESSAGE_COLOR` (`int`)  -  `0xFFAAAAAA`; grey ARGB colour of the message text.
- `keepChangesAction` (`Runnable`)  -  Callback for the "Keep changes" button; stored as supplied, never null-checked.
- `deleteChangesAction` (`Runnable`)  -  Callback for the "Delete changes" button.
- `cancelAction` (`Runnable`)  -  Callback for the "Cancel" button and for Escape.
- `lines` (`List<String>`)  -  Wrapped note lines produced by `initGui`; starts as `List.of()` and is replaced on every rebuild.
- `handled` (`boolean`)  -  One-shot guard set by `chooseAndClose`; starts `false`.

---

## GuiLvcDeleteVersionDialog (Constructor)

### Signature
```java
GuiLvcDeleteVersionDialog(Screen parent, Runnable keepChangesAction, Runnable deleteChangesAction, Runnable cancelAction)
```

### Description
Passes `parent`, the title key `"gitmatica.gui.title.lvc_project.delete_version"`, `DIALOG_WIDTH`, `MIN_DIALOG_HEIGHT`, and `PADDING` to `GuiLvcPanelDialog`, then stores the three callbacks unchanged. The wrapped lines and `handled` keep their field defaults until `initGui` runs.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `parent` | `Screen` | Screen rendered behind the panel and reused as the backdrop; may be `null` for a parentless prompt. |
| `keepChangesAction` | `Runnable` | Invoked after the dialog closes when "Keep changes" is chosen. |
| `deleteChangesAction` | `Runnable` | Invoked after the dialog closes when "Delete changes" is chosen. |
| `cancelAction` | `Runnable` | Invoked after the dialog closes on "Cancel" or Escape. |

### Returns
`GuiLvcDeleteVersionDialog` instance.

---

## initGui

### Signature
```java
public void initGui()
```

### Description
Clears the panel's elements, translates `"gitmatica.gui.message.lvc_project.delete_version_note"`, and wraps it to `DIALOG_WIDTH - PADDING * 2` (320 px) with `LvcGuiText.wrapTextToWidth` using `this::getStringWidth`. It then computes `textHeight = lines.size() * LINE_HEIGHT`, grows the panel to `Math.max(MIN_DIALOG_HEIGHT, PADDING + 16 + textHeight + 14 + BUTTON_HEIGHT + PADDING)`, applies the size with `setWidthAndHeight`, centers the screen, and builds the button row.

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
Escape is treated as Cancel: it calls `chooseAndClose(cancelAction)` and reports the key as handled. Every other key is delegated to the superclass implementation (malilib's normal screen handling). The dialog has no text field, so no other key is consumed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `input` | `KeyEvent` | Key event delivered by malilib; only `input.key()` is inspected. |

### Returns
`boolean`  -  `true` when the event was consumed (Escape, or the base class handling it).

---

## drawPanelContents

### Signature
```java
protected void drawPanelContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

### Description
Draws the wrapped note lines left-aligned at `dialogLeft + PADDING`, starting at `dialogTop + 28` and advancing by `LINE_HEIGHT` per line. Each line goes through `drawStringWithShadow` with `MESSAGE_COLOR`. The title is drawn by the base class above this area; `mouseX`, `mouseY`, and `partialTicks` are unused.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context used for the text draw. |
| `mouseX` | `int` | Cursor X; unused. |
| `mouseY` | `int` | Cursor Y; unused. |
| `partialTicks` | `float` | Frame interpolation factor; unused. |

### Returns
`void`

---

## createButtons

### Signature
```java
private void createButtons()
```

### Description
Translates the keep/delete labels from `gitmatica.gui.button.lvc_project.keep_changes` and `...delete_changes`, and the cancel label from `malilib.gui.button.cancel`. Positions the row at `dialogLeft + PADDING` and `dialogTop + dialogHeight - PADDING - BUTTON_HEIGHT`, then uses `LvcButtonRowLayout` (height `BUTTON_HEIGHT`, gap `BUTTON_GAP`, minimum width `BUTTON_MIN_WIDTH`, text padding `BUTTON_TEXT_PADDING`) to create the three buttons in keep/delete/cancel order. Each is registered with an `addButton` lambda that routes to `chooseAndClose` with the corresponding callback.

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
Returns immediately when `handled` is already `true`, so double clicks or a button press after Escape cannot run two callbacks. Otherwise it sets `handled`, closes the screen with `closeGui(true)`, and runs the chosen `Runnable`. Closing happens before the callback, so the dialog is gone even if the callback opens another screen or shows a message.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `action` | `Runnable` | One of the three constructor callbacks; run exactly once. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [GuiLvcDeleteVersionDialog_SDD.md](./GuiLvcDeleteVersionDialog_SDD.md)
- **Related:** [`GuiLvcPanelDialog`](./GuiLvcPanelDialog.md), [`LvcVersionDeleteWorkflow`](./LvcVersionDeleteWorkflow.md), [`LvcGuiText`](./LvcGuiText.md), [`LvcGuiMessages`](./LvcGuiMessages.md)
