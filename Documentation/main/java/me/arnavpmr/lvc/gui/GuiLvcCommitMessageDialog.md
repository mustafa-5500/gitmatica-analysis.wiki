# GuiLvcCommitMessageDialog

> **Software Detailed Documentation:** [GuiLvcCommitMessageDialog_SDD.md](./GuiLvcCommitMessageDialog_SDD.md)  
> **Source File:** [GuiLvcCommitMessageDialog.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcCommitMessageDialog.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [GuiLvcCommitMessageDialog (Constructor)](#guilvccommitmessagedialog-constructor)
- [initGui](#initgui)
- [createButton](#createbutton)
- [drawContents](#drawcontents)
- [drawTitle](#drawtitle)
- [getButtonY](#getbuttony)
- [layoutDialog](#layoutdialog)
- [getDialogHeight](#getdialogheight)
- [getErrorTopY](#geterrortopy)
- [onMouseClicked](#onmouseclicked)
- [applyValues](#applyvalues)
- [showErrorSpace](#showerrorspace)
- [See Also](#see-also)


## Usage

`GuiLvcCommitMessageDialog` is the two-field commit dialog: a required title and an optional multi-line description. `GuiLvcProjectController.openCommitMessageDialog` constructs it with `maxTextLength = 256`, four visible description lines, at most eight description lines, the title key `gitmatica.gui.title.lvc_project.commit_message`, empty defaults, the confirm parent screen, and a `GuiLvcProjectCommandListeners.CommitMessageSetter` as the consumer, then opens it with `GuiBase.openGui`. The caller must not open it while a Gitmatica task is running; the dialog itself performs no operation scheduling. Pressing OK validates that the title is non-blank, and only then hands both values to the consumer.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcCommitMessageDialog.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/GuiLvcCommitMessageDialog.java
skinparam packageStyle rectangle

rectangle "GuiLvcCommitMessageDialog.java" <<FileLevel>> as file_GuiLvcCommitMessageDialog {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GuiLvcCommitMessageDialog {
    component "GuiLvcCommitMessageDialog.java::<b>applyValues()</b>" <<FunctionLevel>> as m_1
    component "GuiLvcCommitMessageDialog.java::<b>createButton()</b>" <<FunctionLevel>> as m_2
    component "GuiLvcCommitMessageDialog.java::<b>drawContents()</b>" <<FunctionLevel>> as m_3
    component "GuiLvcCommitMessageDialog.java::<b>drawTitle()</b>" <<FunctionLevel>> as m_4
    component "GuiLvcCommitMessageDialog.java::<b>getButtonY()</b>" <<FunctionLevel>> as m_5
    component "GuiLvcCommitMessageDialog.java::<b>getDialogHeight()</b>" <<FunctionLevel>> as m_6
    component "GuiLvcCommitMessageDialog.java::<b>getErrorTopY()</b>" <<FunctionLevel>> as m_7
    component "GuiLvcCommitMessageDialog.java::<b>initGui()</b>" <<FunctionLevel>> as m_8
    component "GuiLvcCommitMessageDialog.java::<b>layoutDialog()</b>" <<FunctionLevel>> as m_9
    component "GuiLvcCommitMessageDialog.java::<b>onMouseClicked()</b>" <<FunctionLevel>> as m_10
    component "GuiLvcCommitMessageDialog.java::<b>showErrorSpace()</b>" <<FunctionLevel>> as m_11
  }
}

cloud "addButton()" as ext_3
cloud "getDisplayName()" as ext_1
cloud "getHeight()" as ext_5
cloud "getValue()" as ext_4
cloud "getWidth()" as ext_2
cloud "setPosition()" as ext_6

m_1 --> m_11
m_1 <--> m_1
m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_3 --> m_3
m_3 --> ext_4
m_3 <--> m_7
m_3 --> ext_2
m_7 --> ext_5
m_7 <--> m_5
m_8 --> m_9
m_8 <--> m_5
m_8 <--> m_2
m_9 <--> m_6
m_9 --> ext_6
m_10 <--> m_10
m_11 --> m_8
@enduml
```

PlantUML sources: [light theme](GuiLvcCommitMessageDialog_decomposition_light.puml) · [dark theme](GuiLvcCommitMessageDialog_decomposition_dark.puml)

---

## Fields

- `DESCRIPTION_LABEL_VERTICAL_SPACE` (`int`)  -  `20`; vertical gap between the title field block and the description field, and the amount of extra space reserved for it in the dialog height and button row.
- `DESCRIPTION_LABEL_FIELD_OFFSET` (`int`)  -  `16`; distance above the description field at which its label is drawn.
- `ERROR_VERTICAL_SPACE` (`int`)  -  `14`; extra dialog height and button-row offset added once the validation error box becomes visible.
- `ERROR_BOX_HEIGHT` (`int`)  -  `12`; height of the outlined error box drawn below the description field.
- `ERROR_HORIZONTAL_INSET` (`int`)  -  `1`; horizontal inset of the error box relative to the description field, applied on both sides.
- `errorMessage` (`String`, `@Nullable`)  -  Already-translated validation text; `null` while no error is shown. Set by `applyValues`, cleared on a successful validation.
- `errorSpaceVisible` (`boolean`)  -  Latched flag that starts `false` and becomes `true` the first time an error is shown; it makes the extra error row part of the dialog layout from then on.

---

## GuiLvcCommitMessageDialog (Constructor)

### Signature
```java
GuiLvcCommitMessageDialog(int maxTextLength, int displayLines, int maxLines, String titleKey,
                          String defaultText1, String defaultText2, @Nullable Screen parent,
                          IStringDualConsumerFeedback consumer)
```

### Description
Forwards every argument to `GuiTextInputStackedMultiLine`, which supplies `textField1`/`textField2`, the title drawing and the OK/RESET/CANCEL action listeners; the constructor then calls `layoutDialog()` and focuses `textField1` while clearing focus on `textField2`, so the caret starts in the commit title. The initial layout reserves no error space (`errorSpaceVisible` is `false`).

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `maxTextLength` | `int` | Maximum characters accepted in either field. |
| `displayLines` | `int` | Visible line count of the description field. |
| `maxLines` | `int` | Hard cap on description lines; the superclass expands the field up to this. |
| `titleKey` | `String` | Translation key for the dialog title drawn by the superclass. |
| `defaultText1` | `String` | Initial title text; empty in the controller's call. |
| `defaultText2` | `String` | Initial description text; empty in the controller's call. |
| `parent` | `Screen` | Screen to return to on cancel/close; may be `null`. |
| `consumer` | `IStringDualConsumerFeedback` | Receives `setStrings(title, description)` on OK; a `false` return keeps the dialog open. |

### Returns
`GuiLvcCommitMessageDialog` instance.

---

## initGui

### Signature
```java
public void initGui()
```

### Description
Rebuilds the dialog widgets: clears elements, re-runs `layoutDialog()` (which resizes, re-centres, and repositions both text fields), then creates the OK, RESET and CANCEL buttons in a row starting at `dialogLeft + 11` with `getButtonY()` as the Y and two-pixel gaps between them. It is also called from `showErrorSpace` when the error row first appears, which reflows the enlarged dialog.

### Parameters
None.

### Returns
`void`

---

## createButton

### Signature
```java
protected int createButton(int x, int y, ButtonType type)
```

### Description
Overrides the superclass button factory so the confirm button reads "Save" (`gitmatica.gui.button.lvc_project.save`) and every other button keeps `type.getDisplayName()`. It builds a `ButtonGeneric` with automatic width, raises the width to at least 40 pixels, registers it with the superclass action listener via `addButton`, and returns the resulting width so `initGui` can advance the row.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Left edge in screen coordinates. |
| `y` | `int` | Top edge in screen coordinates; always `getButtonY()`. |
| `type` | `ButtonType` | Superclass button role (`OK`, `RESET`, `CANCEL`); only `OK` gets the custom label. |

### Returns
`int`  -  final button width in pixels, used to offset the next button.

---

## drawContents

### Signature
```java
public void drawContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

### Description
Draws the superclass contents first, then adds what the generic stacked-input dialog lacks: the description label above `textField2`, grey placeholder text inside either field while it is empty (`gitmatica.gui.label.lvc_project.commit_title_placeholder` at `+4/+6`, `gitmatica.gui.label.lvc_project.commit_description_optional` at `+4/+5`, colour `0xFF777777`), and, when `errorMessage` is set, an outlined box (`0x80300000` fill, `0xFFFF5555` border) spanning the description field width minus the inset, with the message drawn at `+4/+2` in `0xFFFF5555`. The box is vertically centred in the free space between the description field and the button row.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Malilib render context providing font renderer and drawing helpers. |
| `mouseX` | `int` | Current mouse X in screen coordinates; forwarded to the superclass. |
| `mouseY` | `int` | Current mouse Y in screen coordinates; forwarded to the superclass. |
| `partialTicks` | `float` | Frame interpolation factor; forwarded unchanged. |

### Returns
`void`

---

## drawTitle

### Signature
```java
protected void drawTitle(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

### Description
Deliberately empty: `GuiTextInputStackedMultiLine` already renders the dialog title inside the dialog box, so drawing it again here would paint it twice. All parameters are unused.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Unused. |
| `mouseX` | `int` | Unused. |
| `mouseY` | `int` | Unused. |
| `partialTicks` | `float` | Unused. |

### Returns
`void`

---

## getButtonY

### Signature
```java
private int getButtonY()
```

### Description
Computes the button row's top edge as `dialogTop + totalHeight + buttonHeight + 10 + DESCRIPTION_LABEL_VERTICAL_SPACE`, adding `ERROR_VERTICAL_SPACE` once `errorSpaceVisible` is set so the row moves down with the enlarged dialog. It is used by both `initGui` and `getErrorTopY`, which is why the error box always sits above the current button row.

### Parameters
None.

### Returns
`int`  -  Y coordinate of the button row, also used as the lower bound for the error box.

---

## layoutDialog

### Signature
```java
private void layoutDialog()
```

### Description
Sizes and positions the dialog and its fields. It calls `setWidthAndHeight(totalWidth + 20, getDialogHeight())` and `centerOnScreen()`, places `textField1` at `dialogLeft + 12` / `dialogTop + buttonHeight` through `LvcGuiTextFields.setPosition` (which also refreshes the vanilla text/caret caches), and puts `textField2` at `dialogLeft + 12`, below `text1Height` plus `buttonHeight + 2 + DESCRIPTION_LABEL_VERTICAL_SPACE`, with width `totalWidth`.

### Parameters
None.

### Returns
`void`

---

## getDialogHeight

### Signature
```java
private int getDialogHeight()
```

### Description
Returns `totalHeight + buttonHeight + 40 + DESCRIPTION_LABEL_VERTICAL_SPACE`, plus `ERROR_VERTICAL_SPACE` when the error row is visible. The constants mirror the gaps that `layoutDialog` and `getButtonY` assume, so the two must stay in sync.

### Parameters
None.

### Returns
`int`  -  total dialog height in pixels.

---

## getErrorTopY

### Signature
```java
private int getErrorTopY()
```

### Description
Places the error box in the gap between the description field and the buttons. It takes `descriptionBottom = textField2.getY() + textField2.getHeight()`, computes `max(0, getButtonY() - descriptionBottom - ERROR_BOX_HEIGHT)` as the free space, and returns `descriptionBottom + availableSpace / 2`, so the box is centred in whatever room remains and never overlaps the field.

### Parameters
None.

### Returns
`int`  -  Y coordinate of the error box top edge.

---

## onMouseClicked

### Signature
```java
public boolean onMouseClicked(MouseButtonEvent click, boolean doubleClick)
```

### Description
Routes clicks between the two fields. A click inside `textField1` focuses only it and sets `selectedBox = 1`; a click inside `textField2` focuses only it and sets `selectedBox = 2`; either path returns `true` and does not delegate. Any other click clears focus on both fields before calling `super.onMouseClicked`, which handles the buttons and the remaining dialog interactions. The `selectedBox` bookkeeping keeps the superclass's OK/RESET actions pointed at the field that was last active.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Vanilla mouse event carrying position and button. |
| `doubleClick` | `boolean` | Vanilla double-click flag, forwarded to the field hit tests. |

### Returns
`boolean`  -  `true` when a field consumed the click.

---

## applyValues

### Signature
```java
protected boolean applyValues(String title, String description)
```

### Description
Validation hook invoked by the superclass on OK. A null or blank title sets `errorMessage` to the translated `gitmatica.error.lvc_project.commit_title_required`, reveals the error row with `showErrorSpace()`, refocuses `textField1`, selects box 1 and returns `false` so the dialog stays open. Otherwise it clears `errorMessage` and defers to `super.applyValues(title, description)`, which is what closes the dialog and notifies the consumer.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `title` | `String` | Commit title as typed; may be `null` or blank when the field was cleared. |
| `description` | `String` | Commit description as typed; may be blank, which is valid. |

### Returns
`boolean`  -  `true` when the superclass accepted the values and should close, `false` to keep editing.

---

## showErrorSpace

### Signature
```java
private void showErrorSpace()
```

### Description
Idempotently makes room for the error box: it returns immediately if `errorSpaceVisible` is already `true`, otherwise sets the flag and calls `initGui()` so the dialog height, button row and fields are recomputed with `ERROR_VERTICAL_SPACE` included. The flag never resets, so a corrected title still leaves the taller dialog in place until it closes.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [GuiLvcCommitMessageDialog_SDD.md](./GuiLvcCommitMessageDialog_SDD.md)
- **Related:** [`GuiLvcProjectController`](./GuiLvcProjectController.md), [`LvcGuiMessages`](./LvcGuiMessages.md)
