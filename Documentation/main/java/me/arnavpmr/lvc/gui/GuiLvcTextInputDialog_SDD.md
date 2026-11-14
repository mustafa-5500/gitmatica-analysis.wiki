# GuiLvcTextInputDialog — Software Detailed Design

> **API Documentation:** [GuiLvcTextInputDialog.md](./GuiLvcTextInputDialog.md)  
> **Source File:** [GuiLvcTextInputDialog.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcTextInputDialog.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. `GuiLvcTextInputDialog()` (Consumer)](#5-guilvctextinputdialog-consumer)
- [6. `GuiLvcTextInputDialog()` (Consumer, int)](#6-guilvctextinputdialog-consumer-int)
- [7. `GuiLvcTextInputDialog()` (IStringConsumerFeedback)](#7-guilvctextinputdialog-istringconsumerfeedback)
- [8. `initGui()`](#8-initgui)
- [9. `createButton()`](#9-createbutton)
- [10. `drawContents()`](#10-drawcontents)
- [11. `drawTitle()`](#11-drawtitle)
- [12. `applyValue()`](#12-applyvalue)
- [13. `layoutDialog()`](#13-layoutdialog)
- [14. `getDialogHeight()`](#14-getdialogheight)
- [15. `getButtonY()`](#15-getbuttony)
- [16. `getErrorTopY()`](#16-geterrortopy)
- [17. `showErrorSpace()`](#17-showerrorspace)
- [18. `Validator`](#18-validator)


## Usage

The dialog is a short-lived, single-field modal prompt opened by screen code inside the `me.arnavpmr.lvc.gui` package: branch creation (`GuiLvcProjectController.promptCreateBranch`), remote URL editing (`GuiLvcProjectController.promptRemoteEdit`), and project creation (`LvcCreateProjectAction.promptFromSaveGui`, `GuiLvcProjectBrowser.promptCreateProject`). It runs on the client render thread only — validation executes inline during OK, including whatever filesystem checks the validator performs — and it owns its own close sequence instead of letting the superclass close on `applyValue`. Each instance captures one validator and one result sink; nothing is retained after the parent screen is restored.

---

## 1. Overview

`GuiLvcTextInputDialog` wraps malilib's `GuiTextInput` so Gitmatica can validate input before accepting it and report the reason in place. The superclass provides the field, title, OK/RESET/CANCEL buttons and the `applyValue(String)` hook; this subclass installs a no-op superclass feedback consumer (it must never deliver the value itself), keeps the caller's `Validator`, and provides two delivery styles: a plain `Consumer<String>` for callers that just use the value, and malilib's `IStringConsumerFeedback` for callers whose handler can reject the value at execution time (the remote-URL setter does exactly that).

The interaction contract is: OK runs `validator.validate(string)`; non-blank output becomes the error text and the dialog stays open with the field focused; a clean validation clears the error, restores the parent screen with `GuiBase.openGui(getParent())`, and only then invokes the sink. `applyValue` always returns `false` precisely because closing is done by the explicit `openGui` call, not by the superclass. A rejected `feedbackConsumer.setString` leaves the dialog open and refocuses the field.

Layout follows the same manual arithmetic as `GuiLvcCommitMessageDialog`: the dialog height, button row and error box derive from `totalHeight`, `totalWidth`, `dialogTop`, `buttonHeight` and `ERROR_VERTICAL_SPACE`, with the error row added once on the first failure. `buttonRowXOffset` lets the caller shift the button row relative to the field; the branch prompt passes `-1` so the row starts one pixel left of the field edge.

Nested types:

- `Validator` (package-private `@FunctionalInterface`)  -  `@Nullable String validate(String value)`; returns `null`/blank to accept, translated text to reject.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcTextInputDialog.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import java.util.function.Consumer;
import javax.annotation.Nullable;
import net.minecraft.client.gui.screens.Screen;
import me.arnavpmr.lvc.util.LvcGuiTextFields;

import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.gui.GuiTextInput;
import fi.dy.masa.malilib.gui.button.ButtonGeneric;
import fi.dy.masa.malilib.interfaces.IStringConsumerFeedback;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.render.RenderUtils;
```

- `GuiTextInput`  -  base dialog with one text field, the button plumbing and the `applyValue`/`initGui`/`drawContents` hooks.
- `GuiBase`  -  `openGui` used to restore the parent screen on acceptance.
- `ButtonGeneric`, `IStringConsumerFeedback`  -  button construction and the boolean-returning feedback sink.
- `RenderUtils`, `GuiContext`, `Screen`  -  outlined error box drawing, render context and parent screen type.
- `LvcGuiTextFields`  -  `setPosition`, which moves the field and refreshes the shadowed vanilla coordinates.
- `Consumer`, `@Nullable`  -  plain result sink and the optional parent/consumer/error fields.

---

## 3. Class Declaration

```java
class GuiLvcTextInputDialog extends GuiTextInput
{
```

Package-private and non-final: an implementation detail of the gui package, extended from malilib's single-field dialog to add validation and inline error rendering. It is not registered anywhere and is constructed directly by the caller that wants the prompt.

---

## 4. Instance Fields

```java
private static final int ERROR_VERTICAL_SPACE;
private static final int ERROR_BOX_HEIGHT;
private static final int ERROR_HORIZONTAL_INSET;
private final Validator validator;
@Nullable private final Consumer<String> consumer;
@Nullable private final IStringConsumerFeedback feedbackConsumer;
private final int buttonRowXOffset;
@Nullable private String errorMessage;
private boolean errorSpaceVisible;
```

| Field | Type | Description |
|-------|------|-------------|
| `ERROR_VERTICAL_SPACE` | `int` | `14`; extra dialog height and button-row shift once the error row is visible. |
| `ERROR_BOX_HEIGHT` | `int` | `12`; drawn height of the error box. |
| `ERROR_HORIZONTAL_INSET` | `int` | `1`; inset from both sides of the field for the error box. |
| `validator` | `Validator` | Final, non-null validation callback; the only rule source for OK. |
| `consumer` | `Consumer<String>` (`@Nullable`, final) | Set only by the two `Consumer` constructors; `null` for the feedback variant. |
| `feedbackConsumer` | `IStringConsumerFeedback` (`@Nullable`, final) | Set only by the feedback constructor; `null` for the `Consumer` variants. |
| `buttonRowXOffset` | `int` (final) | Added to `textField.getX()` when laying out buttons; `0` unless the seven-argument constructor supplied a value. |
| `errorMessage` | `String` (`@Nullable`) | Translated error text; `null` means no error box. Written by `applyValue`, cleared on success. |
| `errorSpaceVisible` | `boolean` | Latched layout flag set by `showErrorSpace` and never reset. |

---

## 5. `GuiLvcTextInputDialog()` (Consumer)

```java
GuiLvcTextInputDialog(int maxTextLength, String titleKey, String defaultText, @Nullable Screen parent,
                      Validator validator, Consumer<String> consumer)
```

Delegating constructor for the common case: it forwards everything to the seven-argument constructor with `buttonRowXOffset = 0`, so the button row starts at the field's left edge. It performs no validation and no I/O; the validator and consumer are simply stored by the delegate.

---

## 6. `GuiLvcTextInputDialog()` (Consumer, int)

```java
GuiLvcTextInputDialog(int maxTextLength, String titleKey, String defaultText, @Nullable Screen parent,
                      Validator validator, Consumer<String> consumer, int buttonRowXOffset)
```

The primary constructor. It calls `super(maxTextLength, titleKey, defaultText, parent, string -> {})` so the superclass's own feedback sink is a no-op — this subclass delivers results itself and must not have the superclass deliver them twice. It then stores `validator`, `consumer`, sets `feedbackConsumer = null`, and records `buttonRowXOffset` for `initGui`. The negative offset used by `GuiLvcProjectController.promptCreateBranch` shifts the button row one pixel left of the field.

---

## 7. `GuiLvcTextInputDialog()` (IStringConsumerFeedback)

```java
GuiLvcTextInputDialog(int maxTextLength, String titleKey, String defaultText, @Nullable Screen parent,
                      Validator validator, IStringConsumerFeedback feedbackConsumer)
```

Feedback variant: it also calls `super(...)` with a no-op sink, stores `validator` and `feedbackConsumer`, sets `consumer = null`, and fixes `buttonRowXOffset = 0`. This constructor exists for callers such as the remote-URL setter whose handler must be able to reject the value after trying to apply it, which a plain `Consumer` cannot express.

---

## 8. `initGui()`

```java
public void initGui()
```

Clears existing widgets, re-runs `layoutDialog()` so the size, centre point and field position reflect the current `errorSpaceVisible` state, and then builds the button row at `x = textField.getX() + buttonRowXOffset`, `y = getButtonY()`: OK, then RESET, then CANCEL, two pixels apart, each width taken from `createButton`'s return value. Because it is a full rebuild, `showErrorSpace` only has to flip its flag and call this method.

---

## 9. `createButton()`

```java
protected int createButton(int x, int y, ButtonType type)
```

Creates a `ButtonGeneric` with automatic width, the given height, and `type.getDisplayName()` as its label (no Gitmatica-specific relabelling here, so malilib's localized OK/RESET/CANCEL text is used). It raises the width to a minimum of 40 px and registers the button with `addButton(button, createActionListener(type))`, returning the final width so the row can advance.

---

## 10. `drawContents()`

```java
public void drawContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

Draws the superclass contents, then conditionally the error box: when `errorMessage` is non-null it calls `RenderUtils.drawOutlinedBox` at `textField.getX() + ERROR_HORIZONTAL_INSET`, `getErrorTopY()`, with width `textField.getWidth() - ERROR_HORIZONTAL_INSET * 2`, height `ERROR_BOX_HEIGHT`, fill `0x80300000` and border `0xFFFF5555`, then draws the message at `+4/+2` in `0xFFFF5555`. The method mutates no state.

---

## 11. `drawTitle()`

```java
protected void drawTitle(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

Empty override with an explanatory comment: `GuiTextInput` already draws the title inside the dialog box, so this method keeps the title from being drawn twice. None of its parameters are used.

---

## 12. `applyValue()`

```java
protected boolean applyValue(String string)
```

The heart of the class. It calls `this.validator.validate(string)` and, if the result is non-null and non-blank, assigns it to `errorMessage`, calls `showErrorSpace()`, refocuses the field and returns `false`; the dialog stays open with the error box visible. On a clean validation it clears `errorMessage` and takes one of two paths: with a `feedbackConsumer`, `setString(string)` is called and only a `true` result triggers `GuiBase.openGui(getParent())` — a `false` result refocuses the field and keeps the dialog open; with a plain `consumer`, the parent is restored first and `consumer.accept(string)` runs afterwards, so the consumer sees a fully restored screen. It returns `false` in every branch because the close is performed by that explicit `openGui` call.

---

## 13. `layoutDialog()`

```java
private void layoutDialog()
```

Resizes the dialog to `totalWidth + 20` by `getDialogHeight()`, centres it on screen, and positions the field at `dialogLeft + 12`, `dialogTop + buttonHeight` using `LvcGuiTextFields.setPosition`. That helper moves the field and then toggles the border state to force a refresh of the vanilla text and caret caches, which is required because malilib shadows the field's coordinates.

---

## 14. `getDialogHeight()`

```java
private int getDialogHeight()
```

Returns `totalHeight + buttonHeight + 40`, plus `ERROR_VERTICAL_SPACE` when the error row is visible. The `40` is the bottom margin reserved for the button row: `getButtonY` places that row at the same base plus `buttonHeight + 10`, so the row and a possible error box both fit inside the dialog.

---

## 15. `getButtonY()`

```java
private int getButtonY()
```

Returns `dialogTop + totalHeight + buttonHeight + 10`, plus `ERROR_VERTICAL_SPACE` when `errorSpaceVisible` is set. It is the single definition of the row's Y; `initGui` uses it directly and `getErrorTopY` uses it as the lower bound of the error box's free space.

---

## 16. `getErrorTopY()`

```java
private int getErrorTopY()
```

Computes `textBottom = textField.getY() + textField.getHeight()`, then `availableSpace = max(0, getButtonY() - textBottom - ERROR_BOX_HEIGHT)` and returns `textBottom + availableSpace / 2`. The box therefore sits centred between the field and the buttons, and the `max(0, ...)` clamp prevents a negative offset if the layout is ever tighter than the constants assume.

---

## 17. `showErrorSpace()`

```java
private void showErrorSpace()
```

Guarded layout switch: it returns immediately when `errorSpaceVisible` is already `true`, otherwise sets it and calls `initGui()` to rebuild the dialog at the taller size. Rebuilding rather than mutating offsets keeps one code path for layout and guarantees the field and buttons stay consistent with `getDialogHeight` and `getButtonY`.

---

## 18. `Validator`

```java
@FunctionalInterface
interface Validator
{
    @Nullable
    String validate(String value);
}
```

Nested single-method interface that decouples the dialog from concrete rules. It returns `null`/blank when the value is acceptable, otherwise the translated error text shown in the error box. Implementations run synchronously inside `applyValue` on the client thread and may touch the filesystem — the project-name validators check that the target repository directory does not already exist and translate invalid names — so a slow validator delays the OK response rather than the render loop.
