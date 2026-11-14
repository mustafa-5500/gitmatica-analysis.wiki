# GuiLvcNoticeDialog — Software Detailed Design

> **API Documentation:** [GuiLvcNoticeDialog.md](./GuiLvcNoticeDialog.md)  
> **Source File:** [GuiLvcNoticeDialog.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcNoticeDialog.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. Constructor (width and padding)](#6-constructor-width-and-padding)
- [7. `initGui()`](#7-initgui)
- [8. `onKeyTyped()`](#8-onkeytyped)
- [9. `drawPanelContents()`](#9-drawpanelcontents)


## Usage

Three callers construct this dialog, all on the client thread and all followed by `GuiBase.openGui`: [`LvcOperationCoordinator`](./LvcOperationCoordinator.md) `showUnsavedChangesNotice` (250 wide, padding 8, grey text), `LvcInterruptedOperationPrompts` (short constructor, red text, up to a list of cancelled operations as one joined argument) and `LvcProjectRecoveryWorkflow` (short constructor, red or amber text, with `GuiLvcRecoveryDialog.displayOperation` arguments). The dialog is a one-shot informational screen: it owns no controller, performs no I/O, and its only actions are OK and Escape, both of which close it.

---

## 1. Overview

The class is the generic "tell the player something" panel for the GUI package, complementing [`GuiLvcWarningConfirmDialog`](./GuiLvcWarningConfirmDialog.md) (which asks a question) and the input dialogs. It inherits [`GuiLvcPanelDialog`](./GuiLvcPanelDialog.md), which draws the outlined panel, the translated title and the parent screen behind it. The subclass contributes the pre-translated message string, its colour, the wrapped line list, the dynamic height and a single OK button.

Layout is computed rather than fixed. `initGui` wraps the message to `configuredWidth - padding * 2` using `LvcGuiText.wrapTextToWidth` with the dialog's own `getStringWidth`, then derives the height as `padding + 16 + lines * LINE_HEIGHT + 14 + BUTTON_HEIGHT + padding`, floored at `MIN_DIALOG_HEIGHT` (92). The 16-pixel band covers the title and the 14-pixel band separates the last line from the button row, so the constants are layout approximations rather than measured font metrics; text drawing starts at `dialogTop + 28` and the OK button is pinned to `dialogTop + dialogHeight - padding - BUTTON_HEIGHT`. Because the message is translated in the constructor and wrapped in `initGui`, a language change while the dialog is open is not picked up until the dialog is reopened.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcNoticeDialog.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import java.util.List;
import net.minecraft.client.gui.screens.Screen;
import net.minecraft.client.input.KeyEvent;

import fi.dy.masa.malilib.gui.button.ButtonGeneric;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.util.KeyCodes;
import fi.dy.masa.malilib.util.StringUtils;
```

- Minecraft (`Screen`, `KeyEvent`)  -  the parent screen type and the raw key event examined by `onKeyTyped`.
- `List`  -  the wrapped-line field.
- malilib (`ButtonGeneric`, `GuiContext`, `KeyCodes`, `StringUtils`)  -  the button type returned by `LvcButtonRowLayout.next`, the render context, the Escape constant and translation/splitting helpers. `ButtonGeneric` is never named in a declaration in this file; the import documents the type produced by the layout helper.

---

## 3. Class Declaration

```java
class GuiLvcNoticeDialog extends GuiLvcPanelDialog
{
```

Package-private, non-final subclass of the panel dialog, so it is only reachable from `me.arnavpmr.lvc.gui`. It overrides the panel hooks for size, content drawing and key handling, and relies on the base class for the border, background, title and widget/popup management. Two constructors exist so the common case (default width and padding) stays terse.

---

## 4. Instance Fields

```java
private static final int DEFAULT_DIALOG_WIDTH;
private static final int MIN_DIALOG_HEIGHT;
private static final int DEFAULT_PADDING;
private static final int BUTTON_HEIGHT;
private static final int LINE_HEIGHT;
private final String message;
private final int textColor;
private final int configuredWidth;
private final int padding;
private List<String> lines;
```

| Field | Type | Description |
|-------|------|-------------|
| `DEFAULT_DIALOG_WIDTH` | `int` | `360`; width applied by the short constructor. |
| `MIN_DIALOG_HEIGHT` | `int` | `92`; lower bound for both the constructor's initial size and the height computed in `initGui`. |
| `DEFAULT_PADDING` | `int` | `10`; padding applied by the short constructor. |
| `BUTTON_HEIGHT` | `int` | `20`; OK button height, also a term in the height formula. |
| `LINE_HEIGHT` | `int` | `12`; line advance in both the height formula and `drawPanelContents`. |
| `message` | `String` | Translated message text, computed once in the constructor; final. |
| `textColor` | `int` | ARGB colour used for every message line; final. |
| `configuredWidth` | `int` | Clamped width (`>= 180`), used as the dialog width and as the wrap basis; final. |
| `padding` | `int` | Clamped padding (`>= 4`), used for insets, the button position and the height formula; final. |
| `lines` | `List<String>` | Mutable field replaced by `initGui` with the wrapped output; initialised to `List.of()` so it is never null. |

---

## 5. Constructor

```java
GuiLvcNoticeDialog(Screen parent, String titleKey, String messageKey, int textColor, Object... args)
```

The convenience overload: it forwards every argument to the full constructor with `DEFAULT_DIALOG_WIDTH` and `DEFAULT_PADDING`, so the resulting dialog is 360 pixels wide with 10-pixel padding unless the caller uses the other constructor. It stores nothing itself and performs no validation.

---

## 6. Constructor (width and padding)

```java
GuiLvcNoticeDialog(Screen parent, int configuredWidth, int padding, String titleKey, String messageKey, int textColor, Object... args)
```

Calls `super(parent, titleKey, Math.max(180, configuredWidth), MIN_DIALOG_HEIGHT, Math.max(4, padding))`, which sets the parent, translates the title, and stores the clamped width and padding with the minimum height. It then evaluates `StringUtils.translate(messageKey, args)` into `message`  -  so the argument array is consumed here and not kept  -  and stores the text colour plus the same clamped width and padding. The height given to the base class is only a floor; `initGui` replaces it once the line count is known.

---

## 7. `initGui()`

```java
public void initGui()
```

Clears previous elements, recomputes `lines` as `LvcGuiText.wrapTextToWidth(message, configuredWidth - padding * 2, this::getStringWidth)`, and computes `dialogHeight = Math.max(MIN_DIALOG_HEIGHT, padding + 16 + lines.size() * LINE_HEIGHT + 14 + BUTTON_HEIGHT + padding)`. It applies `setWidthAndHeight(configuredWidth, dialogHeight)` and centres the panel, so a long message grows the dialog and re-centres it. The OK button is produced by translating `malilib.gui.button.ok` and calling `next(okLabel)` on a `new LvcButtonRowLayout(dialogLeft + padding, dialogTop + dialogHeight - padding - BUTTON_HEIGHT, BUTTON_HEIGHT, 0, 50, 18, this::getStringWidth)`, then wired to `closeGui(true)`; the layout's gap of `0`, minimum width of `50` and text padding of `18` keep the label legible in translated languages without a second button. A second init re-wraps from the stored `message`, not from `lines`, so repeated calls are idempotent.

---

## 8. `onKeyTyped()`

```java
public boolean onKeyTyped(KeyEvent input)
```

Intercepts `KeyCodes.KEY_ESCAPE` and closes the dialog with `closeGui(true)`, returning `true` so the key does not reach the parent screen. Every other key is passed to `super.onKeyTyped`, which handles the remaining malilib dialog behaviour. Because the dialog contains no text field, there is no key-forwarding branch to maintain.

---

## 9. `drawPanelContents()`

```java
protected void drawPanelContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

Paints the wrapped message line by line: starting at `dialogLeft + padding` and `dialogTop + 28`, it calls `drawStringWithShadow(ctx, line, x, y, textColor)` for each entry of `lines` and advances `y` by `LINE_HEIGHT` (`12`). The starting offset of 28 leaves room for the panel title drawn by the base class at `titleOffsetY()` (6) plus the font height, and the loop draws nothing when `lines` is still the empty initial list. The mouse position and frame interpolation are unused.
