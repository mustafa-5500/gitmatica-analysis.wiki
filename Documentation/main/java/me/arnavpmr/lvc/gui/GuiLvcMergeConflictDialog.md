# GuiLvcMergeConflictDialog

> **Software Detailed Documentation:** [GuiLvcMergeConflictDialog_SDD.md](./GuiLvcMergeConflictDialog_SDD.md)  
> **Source File:** [GuiLvcMergeConflictDialog.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcMergeConflictDialog.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [GuiLvcMergeConflictDialog (Constructor)](#guilvcmergeconflictdialog-constructor)
- [initGui](#initgui)
- [onKeyTyped](#onkeytyped)
- [drawPanelContents](#drawpanelcontents)
- [drawMessageLines](#drawmessagelines)
- [createButtons](#createbuttons)
- [chooseAndClose](#chooseandclose)
- [cancelAndClose](#cancelandclose)
- [See Also](#see-also)


## Usage

`GuiLvcMergeConflictDialog` is the branch-merge tie-breaker: `LvcMergeWorkflow` opens it after `LvcBranchMergeOps.mergeBranch` raises a `LvcMergeConflictException`, so the player can choose which side's semantic content wins. It offers four actions, `BASE`, `INCOMING`, `YOURS`, and cancel, and reports the choice through the `Consumer<LvcBranchMergeConflictResolution>` supplied at construction; the workflow then re-runs the merge with that resolution. Cancel and Escape run the supplied cleanup instead, which releases the operation handle and reports the conflict as unresolved.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcMergeConflictDialog.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/GuiLvcMergeConflictDialog.java
skinparam packageStyle rectangle

rectangle "GuiLvcMergeConflictDialog.java" <<FileLevel>> as file_GuiLvcMergeConflictDialog {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GuiLvcMergeConflictDialog {
    component "GuiLvcMergeConflictDialog.java::<b>cancelAndClose()</b>" <<FunctionLevel>> as m_1
    component "GuiLvcMergeConflictDialog.java::<b>chooseAndClose()</b>" <<FunctionLevel>> as m_2
    component "GuiLvcMergeConflictDialog.java::<b>createButtons()</b>" <<FunctionLevel>> as m_3
    component "GuiLvcMergeConflictDialog.java::<b>drawMessageLines()</b>" <<FunctionLevel>> as m_4
    component "GuiLvcMergeConflictDialog.java::<b>drawPanelContents()</b>" <<FunctionLevel>> as m_5
    component "GuiLvcMergeConflictDialog.java::<b>initGui()</b>" <<FunctionLevel>> as m_6
    component "GuiLvcMergeConflictDialog.java::<b>onKeyTyped()</b>" <<FunctionLevel>> as m_7
  }
}

cloud "accept()" as ext_2
cloud "addButton()" as ext_3
cloud "key()" as ext_6
cloud "next()" as ext_4
cloud "run()" as ext_1
cloud "wrapTextToWidth()" as ext_5

m_1 --> ext_1
m_2 --> ext_2
m_3 --> ext_3
m_3 --> ext_4
m_3 --> m_2
m_3 --> m_1
m_5 --> m_4
m_6 --> ext_5
m_6 --> m_3
m_7 --> ext_6
m_7 --> m_1
m_7 <--> m_7
@enduml
```

PlantUML sources: [light theme](GuiLvcMergeConflictDialog_decomposition_light.puml) · [dark theme](GuiLvcMergeConflictDialog_decomposition_dark.puml)

---

## Fields

- `TITLE_KEY` (`String`)  -  Translation key `"gitmatica.gui.title.lvc_project.merge_conflict"` used as the panel title.
- `MESSAGE_KEY` (`String`)  -  Translation key `"gitmatica.gui.message.lvc_project.merge_conflict_choose"` for the prompt body.
- `DIALOG_WIDTH` (`int`)  -  Panel width in pixels: `300`.
- `MIN_DIALOG_HEIGHT` (`int`)  -  Minimum panel height: `92`.
- `PADDING` (`int`)  -  Content inset: `10`.
- `MESSAGE_Y` (`int`)  -  Prompt block offset from the dialog top: `30`.
- `BUTTON_TOP_GAP` (`int`)  -  Vertical gap between the message block and the button row: `10`.
- `BUTTON_HEIGHT` (`int`)  -  Button row height: `20`.
- `BUTTON_GAP` (`int`)  -  Gap between adjacent buttons: `4`.
- `BUTTON_MIN_WIDTH` (`int`)  -  Minimum button width: `44`.
- `BUTTON_TEXT_PADDING` (`int`)  -  Extra width added to a measured label: `14`.
- `MESSAGE_COLOR` (`int`)  -  ARGB grey for the prompt lines: `0xFFAAAAAA`.
- `LINE_HEIGHT` (`int`)  -  Per-line vertical advance: `12`.
- `resolutionConsumer` (`Consumer<LvcBranchMergeConflictResolution>`)  -  Receives the accepted resolution; never `null`.
- `cancelAction` (`Runnable`)  -  Runs when the player cancels or presses Escape.
- `messageLines` (`List<String>`)  -  Wrapped prompt lines; starts as `List.of()` and is rebuilt in `initGui`.
- `handled` (`boolean`)  -  One-shot guard so only one of the four buttons can act.

---

## GuiLvcMergeConflictDialog (Constructor)

### Signature
```java
GuiLvcMergeConflictDialog(Screen parent, Consumer<LvcBranchMergeConflictResolution> resolutionConsumer, Runnable cancelAction)
```

### Description
Passes the parent, `TITLE_KEY`, `DIALOG_WIDTH`, `MIN_DIALOG_HEIGHT`, and `PADDING` to the panel base and stores the resolution consumer and cancel callback. The prompt text is not resolved here; `initGui` translates `MESSAGE_KEY` and wraps it, so the text is measured against the final label width.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `parent` | `Screen` | Screen rendered behind the dialog. |
| `resolutionConsumer` | `Consumer<LvcBranchMergeConflictResolution>` | Called with the chosen resolution after the dialog closes. |
| `cancelAction` | `Runnable` | Called after the dialog closes on cancel or Escape. |

### Returns
`GuiLvcMergeConflictDialog` instance.

---

## initGui

### Signature
```java
public void initGui()
```

### Description
Clears the elements, wraps `StringUtils.translate(MESSAGE_KEY)` with `LvcGuiText.wrapTextToWidth` at `DIALOG_WIDTH - PADDING * 2`, and sets the height to `max(MIN_DIALOG_HEIGHT, MESSAGE_Y + messageHeight + BUTTON_TOP_GAP + BUTTON_HEIGHT + PADDING)` where `messageHeight` is at least one `LINE_HEIGHT`. It centres the dialog and builds the four-button row.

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
Escape runs `cancelAndClose()` and is reported as handled; other keys are forwarded to the panel base.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `input` | `KeyEvent` | Key event delivered by malilib. |

### Returns
`boolean`  -  `true` when the key was consumed.

---

## drawPanelContents

### Signature
```java
protected void drawPanelContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

### Description
Draws the wrapped prompt by calling `drawMessageLines(ctx, dialogTop + MESSAGE_Y)`; cursor and partial-tick values are unused.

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

## drawMessageLines

### Signature
```java
private void drawMessageLines(GuiContext ctx, int y)
```

### Description
Draws every entry of `messageLines` from `dialogLeft + PADDING`, advancing `LINE_HEIGHT` per line, in `MESSAGE_COLOR`. The absolute starting y is supplied by the caller.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context supplied by malilib. |
| `y` | `int` | Absolute y coordinate of the first line. |

### Returns
`void`

---

## createButtons

### Signature
```java
private void createButtons()
```

### Description
Creates the four actions left-to-right with `LvcButtonRowLayout` at the dialog's bottom edge: Base maps to `LvcBranchMergeConflictResolution.BASE`, Incoming to `INCOMING`, Yours to `YOURS`, and the malilib Cancel label to `cancelAndClose`. The labels come from `gitmatica.gui.button.lvc_project.merge_accept_base`, `..._incoming`, `..._yours`, and `malilib.gui.button.cancel`.

### Parameters
None.

### Returns
`void`

---

## chooseAndClose

### Signature
```java
private void chooseAndClose(LvcBranchMergeConflictResolution resolution)
```

### Description
Returns immediately when `handled` is set; otherwise marks the dialog handled, closes the screen, and passes `resolution` to `resolutionConsumer`. The consumer is responsible for the follow-up merge attempt and its error handling.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `resolution` | `LvcBranchMergeConflictResolution` | The side whose semantic state should win. |

### Returns
`void`

---

## cancelAndClose

### Signature
```java
private void cancelAndClose()
```

### Description
Mirrors `chooseAndClose` but invokes `cancelAction` instead of the consumer, after the same one-shot guard and screen close. No resolution is reported.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [GuiLvcMergeConflictDialog_SDD.md](./GuiLvcMergeConflictDialog_SDD.md)
