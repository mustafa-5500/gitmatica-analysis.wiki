# GuiLvcTextInputDialog

> **Software Detailed Documentation:** [GuiLvcTextInputDialog_SDD.md](./GuiLvcTextInputDialog_SDD.md)  
> **Source File:** [GuiLvcTextInputDialog.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcTextInputDialog.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [GuiLvcTextInputDialog (Constructor, Consumer)](#guilvctextinputdialog-constructor-consumer)
- [GuiLvcTextInputDialog (Constructor, Consumer, int)](#guilvctextinputdialog-constructor-consumer-int)
- [GuiLvcTextInputDialog (Constructor, IStringConsumerFeedback)](#guilvctextinputdialog-constructor-istringconsumerfeedback)
- [initGui](#initgui)
- [createButton](#createbutton)
- [drawContents](#drawcontents)
- [drawTitle](#drawtitle)
- [applyValue](#applyvalue)
- [layoutDialog](#layoutdialog)
- [getDialogHeight](#getdialogheight)
- [getButtonY](#getbuttony)
- [getErrorTopY](#geterrortopy)
- [showErrorSpace](#showerrorspace)
- [Validator](#validator)
- [See Also](#see-also)


## Usage

`GuiLvcTextInputDialog` is Gitmatica's single-field text prompt with inline validation, used for creating branches, creating projects and editing the remote URL. Callers in the `me.arnavpmr.lvc.gui` package construct it and open it with `GuiBase.openGui`: `GuiLvcProjectController.promptCreateBranch` (with the seven-argument form and `buttonRowXOffset = -1`), `GuiLvcProjectController.promptRemoteEdit` (the `IStringConsumerFeedback` form), and `LvcCreateProjectAction`/`GuiLvcProjectBrowser` (the `Consumer<String>` form). The supplied `Validator` decides whether OK is accepted and returns already-translated error text; the dialog re-enables editing and offers no static helper, so each caller owns its own validation messages.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcTextInputDialog.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/GuiLvcTextInputDialog.java
skinparam packageStyle rectangle

rectangle "GuiLvcTextInputDialog.java" <<FileLevel>> as file_GuiLvcTextInputDialog {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GuiLvcTextInputDialog {
    component "GuiLvcTextInputDialog.java::<b>applyValue()</b>" <<FunctionLevel>> as m_1
    component "GuiLvcTextInputDialog.java::<b>createButton()</b>" <<FunctionLevel>> as m_2
    component "GuiLvcTextInputDialog.java::<b>drawContents()</b>" <<FunctionLevel>> as m_3
    component "GuiLvcTextInputDialog.java::<b>drawTitle()</b>" <<FunctionLevel>> as m_4
    component "GuiLvcTextInputDialog.java::<b>getButtonY()</b>" <<FunctionLevel>> as m_5
    component "GuiLvcTextInputDialog.java::<b>getDialogHeight()</b>" <<FunctionLevel>> as m_6
    component "GuiLvcTextInputDialog.java::<b>getErrorTopY()</b>" <<FunctionLevel>> as m_7
    component "GuiLvcTextInputDialog.java::<b>initGui()</b>" <<FunctionLevel>> as m_8
    component "GuiLvcTextInputDialog.java::<b>layoutDialog()</b>" <<FunctionLevel>> as m_9
    component "GuiLvcTextInputDialog.java::<b>showErrorSpace()</b>" <<FunctionLevel>> as m_10
  }
}

cloud "accept()" as ext_3
cloud "addButton()" as ext_6
cloud "getDisplayName()" as ext_4
cloud "getHeight()" as ext_7
cloud "getWidth()" as ext_5
cloud "setPosition()" as ext_8
cloud "setString()" as ext_2
cloud "validate()" as ext_1

m_1 --> ext_1
m_1 --> m_10
m_1 --> ext_2
m_1 --> ext_3
m_2 --> ext_4
m_2 --> ext_5
m_2 --> ext_6
m_3 --> m_3
m_3 <--> m_7
m_3 --> ext_5
m_7 --> ext_7
m_7 <--> m_5
m_8 --> m_9
m_8 <--> m_5
m_8 <--> m_2
m_9 <--> m_6
m_9 --> ext_8
m_10 --> m_8
@enduml
```

PlantUML sources: [light theme](GuiLvcTextInputDialog_decomposition_light.puml) · [dark theme](GuiLvcTextInputDialog_decomposition_dark.puml)

---

## Fields

- `ERROR_VERTICAL_SPACE` (`int`)  -  `14`; extra dialog height and button-row offset added once the error box becomes visible.
- `ERROR_BOX_HEIGHT` (`int`)  -  `12`; drawn height of the outlined error box.
- `ERROR_HORIZONTAL_INSET` (`int`)  -  `1`; inset of the error box from each side of the text field.
- `validator` (`Validator`)  -  Non-null validation callback invoked from `applyValue`; returns `null`/blank to accept, otherwise the message to display.
- `consumer` (`Consumer<String>`, `@Nullable`)  -  Result sink for the plain variants; `null` when the feedback variant is used.
- `feedbackConsumer` (`IStringConsumerFeedback`, `@Nullable`)  -  Result sink for the feedback variant; `null` when a plain `Consumer` is used.
- `buttonRowXOffset` (`int`)  -  Horizontal offset applied to the button row relative to `textField.getX()`; `0` for every constructor except the seven-argument one, which callers use to shift the row left.
- `errorMessage` (`String`, `@Nullable`)  -  Already-translated validation text; `null` while no error is shown.
- `errorSpaceVisible` (`boolean`)  -  Latched layout flag; becomes `true` on the first validation failure and is never reset.

---

## GuiLvcTextInputDialog (Constructor, Consumer)

### Signature
```java
GuiLvcTextInputDialog(int maxTextLength, String titleKey, String defaultText, @Nullable Screen parent,
                      Validator validator, Consumer<String> consumer)
```

### Description
Convenience constructor that delegates to the seven-argument variant with `buttonRowXOffset = 0`, i.e. the buttons start at the text field's left edge. Use it when the accepted value can be handled by a plain `Consumer<String>`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `maxTextLength` | `int` | Maximum characters accepted in the field. |
| `titleKey` | `String` | Translation key for the dialog title drawn by `GuiTextInput`. |
| `defaultText` | `String` | Initial field contents; may be empty but must be non-null. |
| `parent` | `Screen` | Screen returned to after OK; may be `null`. |
| `validator` | `Validator` | Validation callback; must be non-null. |
| `consumer` | `Consumer<String>` | Receives the accepted value after the parent screen has been restored. |

### Returns
`GuiLvcTextInputDialog` instance.

---

## GuiLvcTextInputDialog (Constructor, Consumer, int)

### Signature
```java
GuiLvcTextInputDialog(int maxTextLength, String titleKey, String defaultText, @Nullable Screen parent,
                      Validator validator, Consumer<String> consumer, int buttonRowXOffset)
```

### Description
The primary constructor: forwards to `GuiTextInput` with a no-op feedback consumer (so the superclass never delivers the value itself), stores the validator and consumer, leaves `feedbackConsumer` null, and records `buttonRowXOffset`. The controller passes `-1` here so the OK/RESET/CANCEL row starts one pixel left of the field edge.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `maxTextLength` | `int` | Maximum characters accepted in the field. |
| `titleKey` | `String` | Translation key for the dialog title. |
| `defaultText` | `String` | Initial field contents. |
| `parent` | `Screen` | Screen returned to after OK; may be `null`. |
| `validator` | `Validator` | Validation callback; must be non-null. |
| `consumer` | `Consumer<String>` | Receives the accepted value. |
| `buttonRowXOffset` | `int` | Pixel offset added to `textField.getX()` when laying out the button row; negative moves it left. |

### Returns
`GuiLvcTextInputDialog` instance.

---

## GuiLvcTextInputDialog (Constructor, IStringConsumerFeedback)

### Signature
```java
GuiLvcTextInputDialog(int maxTextLength, String titleKey, String defaultText, @Nullable Screen parent,
                      Validator validator, IStringConsumerFeedback feedbackConsumer)
```

### Description
Variant that reports the result through malilib's `IStringConsumerFeedback`, whose `setString` returns a boolean. It also passes a no-op feedback consumer to `GuiTextInput`, stores `feedbackConsumer`, leaves `consumer` null, and uses `buttonRowXOffset = 0`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `maxTextLength` | `int` | Maximum characters accepted in the field. |
| `titleKey` | `String` | Translation key for the dialog title. |
| `defaultText` | `String` | Initial field contents. |
| `parent` | `Screen` | Screen returned to after OK; may be `null`. |
| `validator` | `Validator` | Validation callback; must be non-null. |
| `feedbackConsumer` | `IStringConsumerFeedback` | Receives `setString(value)`; `true` closes the dialog, `false` keeps it open with focus back in the field. |

### Returns
`GuiLvcTextInputDialog` instance.

---

## initGui

### Signature
```java
public void initGui()
```

### Description
Rebuilds the dialog: clears elements, re-runs `layoutDialog()` (resize, centre, field position), then creates OK, RESET and CANCEL at `textField.getX() + buttonRowXOffset` and `getButtonY()`, separated by two pixels. It runs on first display and again from `showErrorSpace` when the error row is first revealed.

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
Creates a `ButtonGeneric` labelled with `type.getDisplayName()` at the given position, raises its width to at least 40 pixels, registers it with the superclass action listener through `addButton`, and returns the final width so `initGui` can advance the row. Unlike `GuiLvcCommitMessageDialog`, no button gets a custom label.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Left edge in screen coordinates. |
| `y` | `int` | Top edge in screen coordinates; always `getButtonY()`. |
| `type` | `ButtonType` | Superclass button role (`OK`, `RESET`, `CANCEL`). |

### Returns
`int`  -  final button width in pixels.

---

## drawContents

### Signature
```java
public void drawContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

### Description
Draws the superclass contents, then, when `errorMessage` is non-null, an outlined box (`0x80300000` fill, `0xFFFF5555` border) spanning `textField.getWidth() - ERROR_HORIZONTAL_INSET * 2` at `getErrorTopY()` and height `ERROR_BOX_HEIGHT`, with the message drawn at `+4/+2` in `0xFFFF5555`. The box is placed in the free space between the field and the button row.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Malilib render context providing font renderer and drawing helpers. |
| `mouseX` | `int` | Current mouse X; forwarded to the superclass. |
| `mouseY` | `int` | Current mouse Y; forwarded to the superclass. |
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
Deliberately empty because `GuiTextInput` already draws the title inside the dialog box; drawing it again would duplicate the text. All parameters are unused.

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

## applyValue

### Signature
```java
protected boolean applyValue(String string)
```

### Description
The OK handler. It calls `validator.validate(string)`; a non-null, non-blank result is shown as the error box without closing (with `showErrorSpace()`, focus restored to the field, and `false` returned). When validation passes it clears `errorMessage` and dispatches by variant: with `feedbackConsumer` set, it calls `setString(string)` and, if that returns `true`, reopens the parent with `GuiBase.openGui(getParent())`; if it returns `false`, the dialog stays open with focus back in the field. With a plain `consumer`, it reopens the parent first and then calls `consumer.accept(string)`. The method always returns `false`, so the superclass never closes the dialog on its own; closing happens only through the explicit `openGui(parent)` call.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `string` | `String` | Raw field contents as typed; validation and trimming are the validator's responsibility. |

### Returns
`boolean`  -  always `false`; the dialog manages its own close and never lets the superclass do it.

---

## layoutDialog

### Signature
```java
private void layoutDialog()
```

### Description
Resizes the dialog to `totalWidth + 20` by `getDialogHeight()`, centres it, and places the single field at `dialogLeft + 12`, `dialogTop + buttonHeight` through `LvcGuiTextFields.setPosition`, which also refreshes the vanilla text/caret caches after the move.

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
Returns `totalHeight + buttonHeight + 40`, plus `ERROR_VERTICAL_SPACE` when `errorSpaceVisible` is set. The constant mirrors the gap that `getButtonY` adds below the field, keeping the dialog and button row consistent.

### Parameters
None.

### Returns
`int`  -  total dialog height in pixels.

---

## getButtonY

### Signature
```java
private int getButtonY()
```

### Description
Returns `dialogTop + totalHeight + buttonHeight + 10`, plus `ERROR_VERTICAL_SPACE` once the error row is visible. It is used by `initGui` for the button row and by `getErrorTopY` as the lower bound of the error box space.

### Parameters
None.

### Returns
`int`  -  Y coordinate of the button row.

---

## getErrorTopY

### Signature
```java
private int getErrorTopY()
```

### Description
Centres the error box between the field and the buttons: takes `textBottom = textField.getY() + textField.getHeight()`, computes `max(0, getButtonY() - textBottom - ERROR_BOX_HEIGHT)` as the free space, and returns `textBottom + availableSpace / 2`. The clamp to zero keeps the box directly under the field if the layout is ever too tight.

### Parameters
None.

### Returns
`int`  -  Y coordinate of the error box top edge.

---

## showErrorSpace

### Signature
```java
private void showErrorSpace()
```

### Description
Idempotently enables the error row: returns when `errorSpaceVisible` is already set, otherwise sets the flag and calls `initGui()` so the dialog height, field and button row are recomputed. The flag never resets, so a corrected value keeps the enlarged dialog until it closes.

### Parameters
None.

### Returns
`void`

---

## Validator

### Signature
```java
@FunctionalInterface
interface Validator
{
    @Nullable
    String validate(String value);
}
```

### Description
Package-private functional interface that decouples the dialog from concrete validation rules. It returns `null` (or a blank string) to accept the value, or already-translated text to display in the error box; implementors may perform I/O (the project-name validators check the target directory) and are always called on the client thread from `applyValue`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `value` | `String` | Raw, possibly empty field contents. |

### Returns
`String`  -  `null`/blank when valid, otherwise the error message to show.

---

## See Also

- **Software Detailed Design:** [GuiLvcTextInputDialog_SDD.md](./GuiLvcTextInputDialog_SDD.md)
- **Related:** [`GuiLvcCommitMessageDialog`](./GuiLvcCommitMessageDialog.md), [`GuiLvcProjectController`](./GuiLvcProjectController.md), [`LvcCreateProjectAction`](./LvcCreateProjectAction.md)
