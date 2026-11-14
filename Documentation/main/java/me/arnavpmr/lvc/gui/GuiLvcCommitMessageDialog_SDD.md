# GuiLvcCommitMessageDialog — Software Detailed Design

> **API Documentation:** [GuiLvcCommitMessageDialog.md](./GuiLvcCommitMessageDialog.md)  
> **Source File:** [GuiLvcCommitMessageDialog.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcCommitMessageDialog.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `initGui()`](#6-initgui)
- [7. `createButton()`](#7-createbutton)
- [8. `drawContents()`](#8-drawcontents)
- [9. `drawTitle()`](#9-drawtitle)
- [10. `getButtonY()`](#10-getbuttony)
- [11. `layoutDialog()`](#11-layoutdialog)
- [12. `getDialogHeight()`](#12-getdialogheight)
- [13. `getErrorTopY()`](#13-geterrortopy)
- [14. `onMouseClicked()`](#14-onmouseclicked)
- [15. `applyValues()`](#15-applyvalues)
- [16. `showErrorSpace()`](#16-showerrorspace)


## Usage

The dialog is constructed and opened by `GuiLvcProjectController.openCommitMessageDialog` (via `GuiBase.openGui`) when the player saves a version, and it is the only UI that collects a commit title and description. It lives entirely on the client render thread: it reads and writes malilib dialog geometry, text fields and buttons, performs no Git work itself, and passes the accepted values to its `IStringDualConsumerFeedback` consumer (`GuiLvcProjectCommandListeners.CommitMessageSetter`), which starts the actual commit through the controller. Its lifetime is one screen session; `errorSpaceVisible` and `errorMessage` are per-instance and reset only when a new dialog is created.

---

## 1. Overview

`GuiLvcCommitMessageDialog` specializes malilib's `GuiTextInputStackedMultiLine` for Git commit messages. The superclass provides the stacked title/description text fields, the OK/RESET/CANCEL button plumbing, the action listeners and the in-box title; the subclass adds a description label, grey placeholder hints for both empty fields, a title-required validation path with an outlined error box, and an explicit click router so a click on a field is handled as field selection rather than falling through to the superclass.

Layout is the delicate part: the dialog is manually sized and centred, and the button row, error box and description field are computed from `dialogTop`, `dialogLeft`, `totalHeight`, `totalWidth`, `buttonHeight` and `text1Height` supplied by the superclass. `getDialogHeight`, `getButtonY` and `layoutDialog` share the same gap constants, so the dialog grows by exactly `ERROR_VERTICAL_SPACE` when validation first fails and the fields and buttons are rebuilt by `initGui`.

Validation is intentionally minimal: the title must be non-null and non-blank, the description is optional, and length/line limits are enforced by the superclass through `maxTextLength`, `displayLines` and `maxLines`. Failures are shown in place; this class never routes anything through `LvcGuiMessages`, because the player is already looking at the dialog.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcCommitMessageDialog.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import javax.annotation.Nullable;
import net.minecraft.client.gui.screens.Screen;
import net.minecraft.client.input.MouseButtonEvent;
import me.arnavpmr.lvc.util.LvcGuiTextFields;

import fi.dy.masa.malilib.gui.GuiTextInputStackedMultiLine;
import fi.dy.masa.malilib.gui.button.ButtonGeneric;
import fi.dy.masa.malilib.interfaces.IStringDualConsumerFeedback;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.render.RenderUtils;
import fi.dy.masa.malilib.util.StringUtils;
```

- `GuiTextInputStackedMultiLine`  -  base dialog: two stacked text fields, button plumbing, title drawing, OK/RESET/CANCEL handling, and the protected `applyValues(String, String)` hook.
- `ButtonGeneric`, `IStringDualConsumerFeedback`  -  button construction and the two-string result consumer.
- `GuiContext`, `RenderUtils`, `StringUtils`  -  drawing the label, placeholders and error box, and translating every user-visible string.
- `Screen`, `MouseButtonEvent`  -  parent screen type and the vanilla click event forwarded to the field hit tests.
- `LvcGuiTextFields`  -  `setPosition`, which moves a field and refreshes its vanilla text/caret caches after malilib shadows the coordinates.
- `@Nullable`  -  marks the optional parent screen and the error message field.

---

## 3. Class Declaration

```java
class GuiLvcCommitMessageDialog extends GuiTextInputStackedMultiLine
{
```

Package-private and non-final: the dialog is an implementation detail of the `me.arnavpmr.lvc.gui` package, constructed only by `GuiLvcProjectController`, and it extends the malilib stacked-input dialog to inherit field layout, button listeners and the `applyValues` contract.

---

## 4. Instance Fields

```java
private static final int DESCRIPTION_LABEL_VERTICAL_SPACE;
private static final int DESCRIPTION_LABEL_FIELD_OFFSET;
private static final int ERROR_VERTICAL_SPACE;
private static final int ERROR_BOX_HEIGHT;
private static final int ERROR_HORIZONTAL_INSET;
@Nullable private String errorMessage;
private boolean errorSpaceVisible;
```

| Field | Type | Description |
|-------|------|-------------|
| `DESCRIPTION_LABEL_VERTICAL_SPACE` | `int` | `20`; reserved gap between the title block and the description field, and the extra height the dialog allocates for it. |
| `DESCRIPTION_LABEL_FIELD_OFFSET` | `int` | `16`; offset above `textField2` where the description label is drawn. |
| `ERROR_VERTICAL_SPACE` | `int` | `14`; extra height/button offset added once `errorSpaceVisible` is set. |
| `ERROR_BOX_HEIGHT` | `int` | `12`; drawn height of the error box. |
| `ERROR_HORIZONTAL_INSET` | `int` | `1`; inset of the error box from each side of the description field. |
| `errorMessage` | `String` (`@Nullable`) | Translated validation text; `null` means no error box. Written only in `applyValues`. |
| `errorSpaceVisible` | `boolean` | Starts `false`; latched `true` by `showErrorSpace` and never reset, so the dialog keeps its taller layout for the rest of the session. |

---

## 5. Constructor

```java
GuiLvcCommitMessageDialog(int maxTextLength, int displayLines, int maxLines, String titleKey,
                          String defaultText1, String defaultText2, @Nullable Screen parent,
                          IStringDualConsumerFeedback consumer)
```

Passes all parameters straight to `super(...)`, which owns `textField1` (title) and `textField2` (description) with the given limits and defaults and the OK/RESET/CANCEL listeners. It then calls `layoutDialog()` to size, centre and position both fields, and finally focuses `textField1` while clearing `textField2` focus so typing starts in the commit title without an extra click. No validation runs here; defaults may be empty and the error row stays hidden.

---

## 6. `initGui()`

```java
public void initGui()
```

Clears all widgets with `clearElements()` and re-runs `layoutDialog()`, which recomputes the dialog size (now including `ERROR_VERTICAL_SPACE` if the error row is visible), re-centres it and repositions both fields. It then lays out the button row starting at `dialogLeft + 11` and `getButtonY()`: OK (`createButton` returns its width, plus 2 px), RESET (same pattern), then CANCEL. This is a full rebuild, which is why `showErrorSpace` can simply flip its flag and call `initGui()` to reflow the dialog.

---

## 7. `createButton()`

```java
protected int createButton(int x, int y, ButtonType type)
```

Overrides the superclass factory to relabel the confirm button: `ButtonType.OK` uses `gitmatica.gui.button.lvc_project.save`, every other type keeps `type.getDisplayName()` (so RESET and CANCEL stay localized by malilib). It creates a `ButtonGeneric` with automatic width, raises the width to a minimum of 40 px so "Save" fits, registers it through `addButton(button, createActionListener(type))` — the superclass maps the type to its action — and returns the final width for the next button's offset.

---

## 8. `drawContents()`

```java
public void drawContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

Calls `super.drawContents` first, so the fields, borders and background are drawn by malilib, then overlays three additions. (1) The label `gitmatica.gui.label.lvc_project.commit_description` is drawn with shadow at `dialogLeft + 10`, `textField2.getY() - DESCRIPTION_LABEL_FIELD_OFFSET` in `COLOR_WHITE`. (2) If `textField1` is empty, `gitmatica.gui.label.lvc_project.commit_title_placeholder` is drawn at `+4/+6` inside it; if `textField2` is empty, `gitmatica.gui.label.lvc_project.commit_description_optional` is drawn at `+4/+5` — both in `0xFF777777` and both drawn with the shadow flag disabled. (3) If `errorMessage` is non-null, `RenderUtils.drawOutlinedBox` paints a `0x80300000` fill with a `0xFFFF5555` border at `textField2.getX() + ERROR_HORIZONTAL_INSET`, `getErrorTopY()`, width `textField2.getWidth() - ERROR_HORIZONTAL_INSET * 2` and height `ERROR_BOX_HEIGHT`, and the message is drawn at `+4/+2` in `0xFFFF5555`. Nothing here mutates state.

---

## 9. `drawTitle()`

```java
protected void drawTitle(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

Empty override with an explanatory comment: `GuiTextInputStackedMultiLine` already draws the title inside the dialog box, so calling through would render it twice. The override makes the intent explicit instead of leaving a duplicated title in the middle of the custom layout.

---

## 10. `getButtonY()`

```java
private int getButtonY()
```

Returns `dialogTop + totalHeight + buttonHeight + 10 + DESCRIPTION_LABEL_VERTICAL_SPACE`, plus `ERROR_VERTICAL_SPACE` when `errorSpaceVisible`. It is the single source of truth for the button row top edge: `initGui` places buttons there and `getErrorTopY` uses it as the lower bound of the free space for the error box.

---

## 11. `layoutDialog()`

```java
private void layoutDialog()
```

Sets the dialog size to `totalWidth + 20` by `getDialogHeight()`, centres it with `centerOnScreen()`, and positions the fields: `textField1` at `dialogLeft + 12`, `dialogTop + buttonHeight` via `LvcGuiTextFields.setPosition` (which also forces a border-state refresh so vanilla text and caret caches follow the move), and `textField2` at `dialogLeft + 12`, `dialogTop + text1Height + buttonHeight + 2 + DESCRIPTION_LABEL_VERTICAL_SPACE`, with width `totalWidth`. The `+ 2` keeps a small gap below the first field, and the label offset subtracts back into the same reserved `DESCRIPTION_LABEL_VERTICAL_SPACE`.

---

## 12. `getDialogHeight()`

```java
private int getDialogHeight()
```

Returns `totalHeight + buttonHeight + 40 + DESCRIPTION_LABEL_VERTICAL_SPACE`, plus `ERROR_VERTICAL_SPACE` when the error row is visible. The `40` covers the button row's bottom margin; the description gap and the optional error gap mirror the constants used by `getButtonY`, so the dialog grows exactly as much as the row moves.

---

## 13. `getErrorTopY()`

```java
private int getErrorTopY()
```

Computes the vertical centre of the space between the description field and the button row: `descriptionBottom = textField2.getY() + textField2.getHeight()`, `availableSpace = max(0, getButtonY() - descriptionBottom - ERROR_BOX_HEIGHT)`, result `descriptionBottom + availableSpace / 2`. The `max(0, ...)` guard prevents a negative offset if the layout is ever tighter than expected, in which case the box sits flush under the field.

---

## 14. `onMouseClicked()`

```java
public boolean onMouseClicked(MouseButtonEvent click, boolean doubleClick)
```

Overrides the superclass click handling to keep the two fields independently selectable. A click consumed by `textField1.mouseClicked` focuses field 1, unfocuses field 2, sets `selectedBox = 1` and returns `true`; the mirrored branch handles `textField2` with `selectedBox = 2`. If neither field consumes the click, both are unfocused and the event is passed to `super.onMouseClicked` for the buttons and the remaining dialog behaviour. The explicit routing is what guarantees that the clicked field becomes the text target and that `selectedBox` agrees with it, which the inherited OK/RESET actions use to decide which value they read.

---

## 15. `applyValues()`

```java
protected boolean applyValues(String title, String description)
```

The OK validation hook. A `null` or blank title sets `errorMessage` to `StringUtils.translate("gitmatica.error.lvc_project.commit_title_required")`, calls `showErrorSpace()` to enlarge the dialog, restores focus to `textField1`, sets `selectedBox = 1`, and returns `false` so the superclass keeps the screen open. A valid title clears `errorMessage` and returns `super.applyValues(title, description)`, delegating acceptance and delivery of the two strings to the superclass (which calls the consumer's `setStrings(title, description)` and closes on `true`). The description is never validated and may be empty, and the technical length/line caps are enforced by the fields themselves.

---

## 16. `showErrorSpace()`

```java
private void showErrorSpace()
```

Idempotent layout switch: returns immediately when `errorSpaceVisible` is already `true`, otherwise sets it and calls `initGui()` so the dialog height, field positions and button row are rebuilt with `ERROR_VERTICAL_SPACE`. Because it calls `initGui()` rather than nudging offsets, there is no separate "resize" code path; the same rebuild logic runs for the first paint and after a validation failure. The flag is never cleared, so correcting the title does not shrink the dialog back.
