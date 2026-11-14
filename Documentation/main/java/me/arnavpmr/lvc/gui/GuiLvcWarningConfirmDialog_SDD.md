# GuiLvcWarningConfirmDialog — Software Detailed Design

> **API Documentation:** [GuiLvcWarningConfirmDialog.md](./GuiLvcWarningConfirmDialog.md)  
> **Source File:** [GuiLvcWarningConfirmDialog.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcWarningConfirmDialog.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `initGui()`](#6-initgui)
- [7. `onKeyTyped()`](#7-onkeytyped)
- [8. `drawPanelContents()`](#8-drawpanelcontents)
- [9. `drawWarningText()`](#9-drawwarningtext)
- [10. `createCheckbox()`](#10-createcheckbox)
- [11. `createButtons()`](#11-createbuttons)
- [12. `confirmAndClose()`](#12-confirmandclose)
- [13. `chooseAndClose()`](#13-chooseandclose)


## Usage

`GuiLvcWarningConfirmDialog` is opened by the destructive-operation workflows in `LvcCheckoutWorkflow` and `LvcAreaWorkflow` on the client thread, right after they have checked the matching `LvcConfigs.Generic` flag and before the operation is allowed to mutate either the repository or the world. The dialog itself performs no task scheduling: it only closes the screen and invokes the `Runnable` the workflow supplied, which is where the real work (or the handle release on cancel) happens. Because the confirm and cancel callbacks are mutually exclusive and guarded, a workflow can rely on exactly one of them running.

---

## 1. Overview

The dialog is a small, self-sizing confirmation panel built on [`GuiLvcPanelDialog`](./GuiLvcPanelDialog.md). It renders a red translated warning prefix followed by the grey wrapped message, a "don't show again" checkbox, and an OK/Cancel row. Its reason for existing is the recurring "proceed with a destructive action?" question in the LVC project GUI: the three flags (`SHOW_CHECKOUT_WARNING`, `SHOW_DISCARD_CHANGES_WARNING`, `SHOW_CLEAR_AREA_WARNING`) share the same layout and the same global opt-out mechanic, so the behavior lives in one class instead of separate copies.

Layout is message-driven. `initGui` measures the text through the `LvcGuiText` helpers and grows the fixed 330-pixel-wide panel downwards, so translating the message into a longer language cannot clip the text. The opt-out is deliberately global rather than per project: ticking the box writes `false` into the `ConfigBoolean` supplied by the caller and saves the Litematica config file immediately, which means the workflow's flag check will skip the dialog next time. Once either callback fires, the `handled` flag blocks any second dispatch.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcWarningConfirmDialog.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import java.util.List;
import net.minecraft.client.gui.screens.Screen;
import net.minecraft.client.input.KeyEvent;
import fi.dy.masa.litematica.config.Configs;
import fi.dy.masa.litematica.gui.Icons;
import fi.dy.masa.malilib.config.options.ConfigBoolean;
import fi.dy.masa.malilib.gui.button.ButtonGeneric;
import fi.dy.masa.malilib.gui.widgets.WidgetCheckBox;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.util.KeyCodes;
import fi.dy.masa.malilib.util.StringUtils;
import me.arnavpmr.lvc.LvcDiagnostics;
```

- Java (`List`)  -  wrapped message lines.
- Minecraft (`Screen`, `KeyEvent`)  -  parent screen and Escape handling.
- Litematica (`Configs`, `Icons`)  -  config-file persistence and checkbox icons.
- malilib (`ConfigBoolean`, `ButtonGeneric`, `WidgetCheckBox`, `GuiContext`, `KeyCodes`, `StringUtils`)  -  the warning flag type, button factory use, checkbox widget, render context, key codes, and translation.
- LVC (`LvcDiagnostics`)  -  info log when the warning is disabled permanently.

---

## 3. Class Declaration

```java
final class GuiLvcWarningConfirmDialog extends GuiLvcPanelDialog
{
```

Package-private and `final`: the dialog is instantiated only by the workflows in the same package and is not a subclassing point. It inherits the panel chrome, popup plumbing, and extension hooks from [`GuiLvcPanelDialog`](./GuiLvcPanelDialog.md).

---

## 4. Instance Fields

```java
private static final int DIALOG_WIDTH;
private static final int MIN_DIALOG_HEIGHT;
private static final int PADDING;
private static final int MESSAGE_Y;
private static final int LINE_HEIGHT;
private static final int CHECKBOX_GAP;
private static final int BUTTON_HEIGHT;
private static final int BUTTON_GAP;
private static final int BUTTON_MIN_WIDTH;
private static final int BUTTON_TEXT_PADDING;
private static final int WARNING_COLOR;
private static final int MESSAGE_COLOR;
private final ConfigBoolean showAgainConfig;
private final Runnable confirmedAction;
private final Runnable cancelAction;
private final String operationName;
private final String warningPrefix;
private final String message;
private List<String> lines;
private WidgetCheckBox dontShowAgainCheckbox;
private boolean handled;
```

| Field | Type | Description |
|-------|------|-------------|
| `DIALOG_WIDTH` | `int` | `330`; fixed panel width. |
| `MIN_DIALOG_HEIGHT` | `int` | `126`; floor for the computed height. |
| `PADDING` | `int` | `10`; content inset. |
| `MESSAGE_Y` | `int` | `27`; message block top offset. |
| `LINE_HEIGHT` | `int` | `12`; per-line vertical advance. |
| `CHECKBOX_GAP` | `int` | `7`; gap above and below the checkbox. |
| `BUTTON_HEIGHT` | `int` | `20`; button row height. |
| `BUTTON_GAP` | `int` | `4`; gap between buttons. |
| `BUTTON_MIN_WIDTH` | `int` | `44`; minimum button width. |
| `BUTTON_TEXT_PADDING` | `int` | `14`; extra width added to the measured label. |
| `WARNING_COLOR` | `int` | `0xFFFF5555`; colour of the warning prefix. |
| `MESSAGE_COLOR` | `int` | `0xFFAAAAAA`; colour of the message body. |
| `showAgainConfig` | `ConfigBoolean` | Global flag cleared and persisted when the checkbox is ticked. |
| `confirmedAction` | `Runnable` | Confirm callback; immutable. |
| `cancelAction` | `Runnable` | Cancel/Escape callback; immutable. |
| `operationName` | `String` | Label used in the diagnostic log only. |
| `warningPrefix` | `String` | Translated warning prefix, resolved once in the constructor. |
| `message` | `String` | Translated message, resolved once in the constructor. |
| `lines` | `List<String>` | Rebuilt on every `initGui`; never `null`. |
| `dontShowAgainCheckbox` | `WidgetCheckBox` | Created in `initGui`; `null` before the first layout. |
| `handled` | `boolean` | One-shot guard set by `chooseAndClose`. |

---

## 5. Constructor

```java
GuiLvcWarningConfirmDialog(Screen parent, String titleKey, String messageKey, ConfigBoolean showAgainConfig, String operationName, Runnable confirmedAction, Runnable cancelAction)
```

Forwards the parent, title key, `DIALOG_WIDTH`, `MIN_DIALOG_HEIGHT`, and `PADDING` to `GuiLvcPanelDialog`, then stores the flag, the callbacks, and the operation label. It resolves `warningPrefix` from `"gitmatica.gui.label.lvc_project.warning_prefix"` and `message` from the supplied key through `StringUtils.translate`, both without format arguments. No widget is created here; the layout is produced by `initGui`, which malilib calls when the screen is opened and whenever it is re-initialized.

---

## 6. `initGui()`

```java
public void initGui()
```

Clears the element list first so repeated calls do not accumulate widgets. It computes `fullWidth = DIALOG_WIDTH - PADDING * 2` and a narrower `firstWidth` that leaves room for the inline warning prefix, then wraps `message` with `LvcGuiText.wrapTextToWidths(message, firstWidth, fullWidth, this::getStringWidth)`. The height is `max(MIN_DIALOG_HEIGHT, MESSAGE_Y + lines.size() * LINE_HEIGHT + CHECKBOX_GAP + 12 + CHECKBOX_GAP + BUTTON_HEIGHT + PADDING)`, where `12` is the checkbox height; the dialog is resized, centred, and then the checkbox and buttons are created at offsets derived from the measured message height.

---

## 7. `onKeyTyped()`

```java
public boolean onKeyTyped(KeyEvent input)
```

Escape maps to `chooseAndClose(cancelAction)` and returns `true`, mirroring the Cancel button including its one-shot guard. All other keys are passed to `super.onKeyTyped` so malilib shortcuts keep working.

---

## 8. `drawPanelContents()`

```java
protected void drawPanelContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

Immediately delegates to `drawWarningText(ctx)`; the cursor and partial-tick parameters are ignored because the panel draws no hoverable content of its own.

---

## 9. `drawWarningText()`

```java
private void drawWarningText(GuiContext ctx)
```

Starts at the content origin (`dialogLeft + PADDING`, `dialogTop + MESSAGE_Y`), draws the prefix in `WARNING_COLOR`, and advances the pen by the measured prefix width plus 4 pixels so the first message line continues on the same line. When the loop reaches line index `1` it resets the pen to the left padding, so every line after the first starts at the content edge; each line is drawn in `MESSAGE_COLOR` and the y coordinate advances by `LINE_HEIGHT`.

---

## 10. `createCheckbox()`

```java
private void createCheckbox(int yOffset)
```

Creates a `WidgetCheckBox` at `dialogLeft + PADDING`, `dialogTop + yOffset` with `Icons.CHECKBOX_UNSELECTED` and `Icons.CHECKBOX_SELECTED` and the label translated from `"gitmatica.gui.label.lvc_project.dont_show_warning_again"`. The instance is kept in `dontShowAgainCheckbox` because `confirmAndClose` reads its state, and it is registered through `addWidget` so the base widget pass renders it and malilib routes clicks to it.

---

## 11. `createButtons()`

```java
private void createButtons()
```

Resolves `"malilib.gui.button.ok"` and `"malilib.gui.button.cancel"` and lays them out with `LvcButtonRowLayout` starting at `dialogLeft + PADDING`, `dialogTop + dialogHeight - PADDING - BUTTON_HEIGHT`, using the class's height, gap, minimum-width, and text-padding constants. OK is bound to `confirmAndClose` and Cancel to `chooseAndClose(cancelAction)`; both are registered with `addButton`, so the panel's `drawContents` renders them and `drawPanelForeground` can still overlay them.

---

## 12. `confirmAndClose()`

```java
private void confirmAndClose()
```

Checks `dontShowAgainCheckbox` for a non-null, ticked state. If ticked, it sets `showAgainConfig` to `false`, calls `Configs.saveToFile()` to persist the Litematica config immediately, and logs `"{} warning disabled by global config"` with `operationName` through `LvcDiagnostics.info`. It then calls `chooseAndClose(confirmedAction)` whatever the checkbox state, so the confirm path is otherwise identical.

---

## 13. `chooseAndClose()`

```java
private void chooseAndClose(Runnable action)
```

Returns immediately when `handled` is already set. Otherwise it sets `handled = true`, closes the screen with `closeGui(true)`, and runs `action`. Setting the flag before closing and invoking the callback guarantees that a stray Escape or second click cannot produce a second callback for the same dialog.
