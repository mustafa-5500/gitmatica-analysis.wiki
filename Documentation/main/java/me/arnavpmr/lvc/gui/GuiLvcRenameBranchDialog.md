# GuiLvcRenameBranchDialog

> **Software Detailed Documentation:** [GuiLvcRenameBranchDialog_SDD.md](./GuiLvcRenameBranchDialog_SDD.md)  
> **Source File:** [GuiLvcRenameBranchDialog.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcRenameBranchDialog.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [GuiLvcRenameBranchDialog (Constructor)](#guilvcrenamebranchdialog-constructor)
- [initGui](#initgui)
- [onMouseClicked](#onmouseclicked)
- [onKeyTyped](#onkeytyped)
- [onCharTyped](#onchartyped)
- [drawPanelContents](#drawpanelcontents)
- [drawPanelWidgets](#drawpanelwidgets)
- [createButtons](#createbuttons)
- [getDropdownAlignedButtonX](#getdropdownalignedbuttonx)
- [renameSelectedBranch](#renameselectedbranch)
- [getNewBranchName](#getnewbranchname)
- [setNameFieldFocused](#setnamefieldfocused)
- [getDialogHeight](#getdialogheight)
- [getErrorTopY](#geterrortopy)
- [showErrorSpace](#showerrorspace)
- [See Also](#see-also)


## Usage

`GuiLvcRenameBranchDialog` is the panel dialog that renames an existing local branch. [`GuiLvcProjectController`](./GuiLvcProjectController.md) constructs it from `promptRenameBranch()` with the renameable branch names and the currently attached branch, and opens it through `GuiBase.openGui`. The dialog never touches Git itself: it collects a source branch from a [`WidgetLvcBranchDropdown`](./widgets/WidgetLvcBranchDropdown.md) and a target name from a vanilla `EditBox`, asks the controller to validate the pair, and only on success closes itself and calls `controller.renameBranch` — so validation and repository mutation stay in one place.

The constructor requires a non-null `controller` and a non-null branch list; the list is normalised (nulls, blanks and duplicates removed) so an empty list leaves `selectedBranch` null and the rename action will fail validation with the controller's "branch required" message. All interaction methods run on the client thread.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcRenameBranchDialog.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/GuiLvcRenameBranchDialog.java
skinparam packageStyle rectangle

rectangle "GuiLvcRenameBranchDialog.java" <<FileLevel>> as file_GuiLvcRenameBranchDialog {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GuiLvcRenameBranchDialog {
    component "GuiLvcRenameBranchDialog.java::<b>createButtons()</b>" <<FunctionLevel>> as m_1
    component "GuiLvcRenameBranchDialog.java::<b>drawPanelContents()</b>" <<FunctionLevel>> as m_2
    component "GuiLvcRenameBranchDialog.java::<b>drawPanelWidgets()</b>" <<FunctionLevel>> as m_3
    component "GuiLvcRenameBranchDialog.java::<b>getDialogHeight()</b>" <<FunctionLevel>> as m_4
    component "GuiLvcRenameBranchDialog.java::<b>getDropdownAlignedButtonX()</b>" <<FunctionLevel>> as m_5
    component "GuiLvcRenameBranchDialog.java::<b>getErrorTopY()</b>" <<FunctionLevel>> as m_6
    component "GuiLvcRenameBranchDialog.java::<b>getNewBranchName()</b>" <<FunctionLevel>> as m_7
    component "GuiLvcRenameBranchDialog.java::<b>initGui()</b>" <<FunctionLevel>> as m_8
    component "GuiLvcRenameBranchDialog.java::<b>onCharTyped()</b>" <<FunctionLevel>> as m_9
    component "GuiLvcRenameBranchDialog.java::<b>onKeyTyped()</b>" <<FunctionLevel>> as m_10
    component "GuiLvcRenameBranchDialog.java::<b>onMouseClicked()</b>" <<FunctionLevel>> as m_11
    component "GuiLvcRenameBranchDialog.java::<b>renameSelectedBranch()</b>" <<FunctionLevel>> as m_12
    component "GuiLvcRenameBranchDialog.java::<b>setNameFieldFocused()</b>" <<FunctionLevel>> as m_13
    component "GuiLvcRenameBranchDialog.java::<b>showErrorSpace()</b>" <<FunctionLevel>> as m_14
  }
}

cloud "WidgetLvcBranchDropdown()" as ext_6
cloud "addButton()" as ext_1
cloud "addPopup()" as ext_5
cloud "getHeight()" as ext_3
cloud "getValue()" as ext_4
cloud "getWidth()" as ext_2
cloud "handlePopupClick()" as ext_10
cloud "isMouseOver()" as ext_11
cloud "isPopupOpen()" as ext_8
cloud "key()" as ext_9
cloud "renameBranch()" as ext_13
cloud "setValue()" as ext_7
cloud "validateRenameBranchInputs()" as ext_12

m_1 <--> m_5
m_1 --> ext_1
m_1 --> m_12
m_3 <--> m_6
m_3 --> ext_2
m_6 --> ext_3
m_7 --> ext_4
m_8 <--> m_7
m_8 <--> m_4
m_8 --> ext_5
m_8 --> ext_6
m_8 --> ext_7
m_8 --> m_1
m_9 --> ext_8
m_9 <--> m_9
m_10 --> ext_8
m_10 <--> m_10
m_10 --> ext_9
m_10 --> m_12
m_11 --> ext_10
m_11 --> ext_11
m_11 --> m_13
m_11 <--> m_11
m_12 <--> m_7
m_12 --> ext_12
m_12 --> m_14
m_12 --> m_13
m_12 --> ext_13
m_14 --> m_8
@enduml
```

PlantUML sources: [light theme](GuiLvcRenameBranchDialog_decomposition_light.puml) · [dark theme](GuiLvcRenameBranchDialog_decomposition_dark.puml)

---

## Fields

- `DIALOG_WIDTH` (`int`)  -  `260`; fixed dialog width used when the panel is centred.
- `DIALOG_HEIGHT` (`int`)  -  `142`; base dialog height before the optional error strip is added.
- `PADDING` (`int`)  -  `10`; inner margin for labels, fields and buttons, and the panel padding handed to `GuiLvcPanelDialog`.
- `BUTTON_HEIGHT` (`int`)  -  `20`; height of the rename and cancel buttons.
- `BUTTON_GAP` (`int`)  -  `4`; horizontal gap between the two buttons.
- `BUTTON_TEXTURE_LEFT_INSET` (`int`)  -  `1`; offset applied so the rename button lines up with the dropdown's textured left edge.
- `DROPDOWN_HEIGHT` (`int`)  -  `20`; closed height of the branch dropdown.
- `DROPDOWN_VISIBLE_ROWS` (`int`)  -  `6`; number of branch rows the open popup shows before scrolling.
- `TEXT_FIELD_HEIGHT` (`int`)  -  `20`; height of the new-name `EditBox`.
- `ERROR_VERTICAL_SPACE` (`int`)  -  `14`; extra dialog height added once an error is shown.
- `ERROR_BOX_HEIGHT` (`int`)  -  `12`; height of the outlined error strip.
- `ERROR_HORIZONTAL_INSET` (`int`)  -  `1`; horizontal inset of the error strip relative to the name field, subtracted on both sides.
- `controller` (`GuiLvcProjectController`)  -  Final back-reference used for validation, the rename call and the parent screen; assigned in the constructor.
- `branches` (`List<String>`)  -  Immutable, normalised copy of the candidate branch names; assigned in the constructor and never reassigned.
- `headBranch` (`@Nullable String`)  -  Currently attached branch name, forwarded to the dropdown so it can mark the head row; `null` when the caller has no attached branch.
- `branchDropdown` (`@Nullable WidgetLvcBranchDropdown`)  -  Created in `initGui` through `addPopup`; `null` before the first `initGui` and recreated on every re-init.
- `nameField` (`@Nullable EditBox`)  -  New-branch-name input, created in `initGui`; `null` before the first `initGui`.
- `selectedBranch` (`@Nullable String`)  -  Currently chosen source branch, seeded with the first candidate and updated by the dropdown's selection consumer; `null` when there are no candidates.
- `errorMessage` (`@Nullable String`)  -  Last validation message returned by the controller; `null` while the input is valid.
- `errorSpaceVisible` (`boolean`)  -  `true` once the error strip has been requested; makes `getDialogHeight` add `ERROR_VERTICAL_SPACE` and is only ever set, never cleared.

---

## GuiLvcRenameBranchDialog (Constructor)

### Signature
```java
GuiLvcRenameBranchDialog(GuiLvcProjectController controller, List<String> branches, @Nullable String headBranch)
```

### Description
Calls `super(controller.gui, "gitmatica.gui.title.lvc_project.rename_branch", DIALOG_WIDTH, DIALOG_HEIGHT, PADDING)` to register the project screen as the parent and set the translated title and initial size, stores the controller, and normalises the branch list with `WidgetLvcBranchDropdown.normalizeBranches`. The initial selection is the first normalised branch, or `null` when the list is empty. No widgets are created here; `initGui` is called by the GUI framework after opening.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Open project controller; must be non-null because its `gui` field becomes the dialog parent. |
| `branches` | `List<String>` | Candidate branch names; null, blank and duplicate entries are dropped. |
| `headBranch` | `@Nullable String` | Attached branch to mark in the dropdown, or `null` when unknown/detached. |

### Returns
`GuiLvcRenameBranchDialog` instance.

---

## initGui

### Signature
```java
public void initGui()
```

### Description
Rebuilds the whole panel. It captures the current text with `getNewBranchName()` *before* `clearElements()` so a re-init triggered by `showErrorSpace` preserves what the user typed, then sets the size to `DIALOG_WIDTH` by `getDialogHeight()`, centres the dialog, and creates the dropdown through `addPopup` at `dialogLeft + PADDING`, `dialogTop + 38` with width `dialogWidth - PADDING * 2`. The `EditBox` is placed at `dialogTop + 81`, limited to 128 characters, coloured `0xFFFFFFFF` editable / `0xFFAAAAAA` uneditable, filled with the captured text and focused; `createButtons()` runs last so the buttons are laid out against the final height.

### Parameters
None.

### Returns
`void`

---

## onMouseClicked

### Signature
```java
public boolean onMouseClicked(MouseButtonEvent click, boolean doubleClick)
```

### Description
Routes the click in a fixed priority order: an open popup gets `handlePopupClick` first (modal), then a click inside the dropdown unfocuses the name field and is forwarded to `super.onMouseClicked` so the popup opens, then a click inside the name field is forwarded to `nameField.mouseClicked`, focuses the field and is consumed, and anything else unfocuses the field and goes to `super`. The click coordinates are truncated to `int` before the hit tests.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Raw click event; `x()`/`y()` are cast to `int` for hit testing. |
| `doubleClick` | `boolean` | Passed through to the popup host, the edit box and `super`. |

### Returns
`true` when the click was consumed by the popup, the dropdown or the name field; otherwise the result of `super.onMouseClicked`.

---

## onKeyTyped

### Signature
```java
public boolean onKeyTyped(KeyEvent input)
```

### Description
Gives an open popup the first chance to consume the key, then treats `KEY_ENTER` and `KEY_KP_ENTER` as "attempt the rename" by calling `renameSelectedBranch()` and returning `true`. Otherwise, when the name field is focused and the key is not `KEY_ESCAPE`, the event goes to `nameField.keyPressed(input)` so typing, caret movement and backspace work; `ESCAPE` falls through to `super` so the dialog can close. Unhandled keys go to `super.onKeyTyped`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `input` | `KeyEvent` | Key event; `key()` is compared against `KeyCodes` constants. |

### Returns
`true` when the key was consumed; `false` only when neither the popup, the enter handling, the name field nor `super` handled it.

---

## onCharTyped

### Signature
```java
public boolean onCharTyped(CharacterEvent input)
```

### Description
Forwards typed characters to the name field when it is focused, after letting an open popup consume the character first. When there is no focused field the event falls through to `super.onCharTyped`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `input` | `CharacterEvent` | Character input event forwarded to `nameField.charTyped`. |

### Returns
`true` when the popup or the name field consumed the character; otherwise `super`'s result.

---

## drawPanelContents

### Signature
```java
protected void drawPanelContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

### Description
Draws the two field labels with shadow at `dialogLeft + PADDING`: `gitmatica.gui.label.lvc_project.rename_branch_select` at `dialogTop + 24` (above the dropdown) and `gitmatica.gui.label.lvc_project.rename_branch_new_name` at `dialogTop + 67` (above the name field), both in `COLOR_WHITE`. The coordinates and the mouse parameters are otherwise unused.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context passed to `drawStringWithShadow`. |
| `mouseX` | `int` | Cursor x; unused by this implementation. |
| `mouseY` | `int` | Cursor y; unused by this implementation. |
| `partialTicks` | `float` | Frame interpolation factor; unused by this implementation. |

### Returns
`void`

---

## drawPanelWidgets

### Signature
```java
protected void drawPanelWidgets(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

### Description
Renders the name field with `nameField.extractRenderState(ctx.getGuiGraphics(), mouseX, mouseY, partialTicks)`, then, when `errorMessage` is set and a name field exists, paints the validation strip: an outlined box at `nameField.getX() + ERROR_HORIZONTAL_INSET`, y from `getErrorTopY()`, width `nameField.getWidth() - 2 * ERROR_HORIZONTAL_INSET`, height `ERROR_BOX_HEIGHT`, filled `0x80300000` with a `0xFFFF5555` border, followed by the message text inset 4/2 pixels in `0xFFFF5555`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context used for the field render state, `RenderUtils.drawOutlinedBox` and the message text. |
| `mouseX` | `int` | Cursor x forwarded to the field for caret/hover state. |
| `mouseY` | `int` | Cursor y forwarded to the field. |
| `partialTicks` | `float` | Frame interpolation factor forwarded to the field. |

### Returns
`void`

---

## createButtons

### Signature
```java
private void createButtons()
```

### Description
Adds the rename and cancel buttons. Labels are `gitmatica.gui.button.lvc_project.branch_action_rename` and `malilib.gui.button.cancel`; widths are `Math.max(72, textWidth + 18)` and `Math.max(60, textWidth + 18)`. Both sit at `dialogTop + dialogHeight - PADDING - BUTTON_HEIGHT`; the rename button starts at `getDropdownAlignedButtonX()` and the cancel button at `renameX + renameWidth + BUTTON_GAP`. Rename calls `renameSelectedBranch()`; cancel calls `closeGui(true)`.

### Parameters
None.

### Returns
`void`

---

## getDropdownAlignedButtonX

### Signature
```java
private int getDropdownAlignedButtonX()
```

### Description
Returns the dropdown's left edge minus `BUTTON_TEXTURE_LEFT_INSET` so the rename button's textured background lines up with the dropdown's border. When `branchDropdown` is null (before the first `initGui`) it falls back to `dialogLeft + PADDING`.

### Parameters
None.

### Returns
The x coordinate for the rename button.

---

## renameSelectedBranch

### Signature
```java
private void renameSelectedBranch()
```

### Description
Shared by the rename button and the enter key. It reads the target name with `getNewBranchName()` and asks the controller for a validation message via `validateRenameBranchInputs(selectedBranch, newBranchName)`. A non-null, non-blank message is stored in `errorMessage`, `showErrorSpace()` grows the dialog to make room and the name field is re-focused, leaving the dialog open. Otherwise `errorMessage` is cleared, the dialog is closed with `closeGui(true)` and `controller.renameBranch(selectedBranch, newBranchName)` performs the rename and its own success/failure messaging.

### Parameters
None.

### Returns
`void`

---

## getNewBranchName

### Signature
```java
private String getNewBranchName()
```

### Description
Returns the current text of `nameField.getValue()`, or the empty string when the field has not been created yet. It is the single read path used both to seed a re-init and to validate a rename.

### Parameters
None.

### Returns
The raw, untrimmed field text; empty string when the field does not exist yet; never `null`.

---

## setNameFieldFocused

### Signature
```java
private void setNameFieldFocused(boolean focused)
```

### Description
Sets the name field's focus flag when the field exists, and does nothing before the first `initGui`. Used by the click routing to move focus and by the validation failure path to return focus to the input.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `focused` | `boolean` | Desired focus state of `nameField`. |

### Returns
`void`

---

## getDialogHeight

### Signature
```java
private int getDialogHeight()
```

### Description
Returns `DIALOG_HEIGHT` plus `ERROR_VERTICAL_SPACE` once `errorSpaceVisible` is set, so the dialog grows by 14 pixels on the first validation error and stays grown afterwards. `initGui` calls it before centring, which is why the panel shifts slightly when the error strip appears.

### Parameters
None.

### Returns
The dialog height in GUI pixels.

---

## getErrorTopY

### Signature
```java
private int getErrorTopY()
```

### Description
Computes the error strip's top edge. With no name field it falls back to `dialogTop + DIALOG_HEIGHT - PADDING - BUTTON_HEIGHT - ERROR_BOX_HEIGHT`. Otherwise it starts at the field's bottom edge and centres the strip in the free space above the button row: `availableSpace = max(0, buttonY - nameBottom - ERROR_BOX_HEIGHT)` and the result is `nameBottom + availableSpace / 2`, so the strip never overlaps the field or the buttons.

### Parameters
None.

### Returns
The y coordinate of the error strip.

---

## showErrorSpace

### Signature
```java
private void showErrorSpace()
```

### Description
Makes the error area permanent and relayouts: it returns immediately when `errorSpaceVisible` is already `true` (idempotent guard), otherwise sets the flag and calls `initGui()`, which re-creates every widget at the enlarged height while preserving the typed name. Because it re-enters `initGui`, the widget references a caller holds are replaced; `renameSelectedBranch` therefore re-focuses the recreated `nameField` after the call.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [GuiLvcRenameBranchDialog_SDD.md](./GuiLvcRenameBranchDialog_SDD.md)
