# GuiLvcDeleteVersionDialog — Software Detailed Design

> **API Documentation:** [GuiLvcDeleteVersionDialog.md](./GuiLvcDeleteVersionDialog.md)  
> **Source File:** [GuiLvcDeleteVersionDialog.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcDeleteVersionDialog.java)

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
- [9. `createButtons()`](#9-createbuttons)
- [10. `chooseAndClose()`](#10-chooseandclose)


## Usage

`LvcVersionDeleteWorkflow.prompt` is the only construction site. It runs its guards first (`promptPendingInterruptedOperationIfNeeded`, `LvcTaskRegistry.hasActiveOperation`, `isLatestDeletableCommit`), blurs the branch overlay inputs with `controller.gui.blurBranchOverlayInputs()`, and then opens the dialog with `LvcOperationCoordinator.confirmParent(controller)` as the parent. The keep/delete callbacks close over the controller and target commit and perform the actual Git work; the cancel callback only writes a debug log. The dialog itself does no repository I/O and runs entirely on the client/render thread, so its lifetime is a single screen visit.

---

## 1. Overview

The dialog exists to make the destructive delete-latest-version operation explicit: deleting the latest commit can either keep its changes as unsaved working-tree edits or throw them away as well, and the player must pick. `GuiLvcPanelDialog` provides the dimmed parent backdrop, the outlined panel, the translated title, and the fixed render order; this subclass contributes the wrapped explanatory note, a dynamically grown height, and a three-button row built with `LvcButtonRowLayout` so it lines up with the other Gitmatica dialogs.

The design keeps policy out of the screen: the constructor receives three `Runnable`s and the class never inspects the repository, the commit, or the operation registry. Closing is one-shot — `chooseAndClose` flips `handled`, dismisses the screen, and only then runs the selected action, so a rapid second click or Escape after a button press cannot start a second workflow. Escape maps to the cancel callback, and the note text is re-wrapped on every `initGui` because the panel grows with the number of lines and the screen may be resized.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcDeleteVersionDialog.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

- Java (`List`)  -  wrapped message lines.
- Minecraft (`Screen`, `KeyEvent`)  -  parent screen type and the typed-key payload.
- malilib (`ButtonGeneric`, `GuiContext`, `KeyCodes`, `StringUtils`)  -  button construction, render context, the Escape constant, and translation.
- `GuiLvcPanelDialog`, `LvcGuiText`, and `LvcButtonRowLayout` are in the same package and need no imports.

---

## 3. Class Declaration

```java
final class GuiLvcDeleteVersionDialog extends GuiLvcPanelDialog
{
```

Package-private and final: only `me.arnavpmr.lvc.gui` workflows can open it and it has no extension point. Extending `GuiLvcPanelDialog` gives it the backdrop, outlined panel, title drawing, popup hook, and the widget/button sequencing that all Gitmatica dialogs share.

---

## 4. Instance Fields

```java
private static final int DIALOG_WIDTH;
private static final int MIN_DIALOG_HEIGHT;
private static final int PADDING;
private static final int BUTTON_HEIGHT;
private static final int BUTTON_GAP;
private static final int BUTTON_MIN_WIDTH;
private static final int BUTTON_TEXT_PADDING;
private static final int LINE_HEIGHT;
private static final int MESSAGE_COLOR;
private final Runnable keepChangesAction;
private final Runnable deleteChangesAction;
private final Runnable cancelAction;
private List<String> lines;
private boolean handled;
```

| Field | Type | Description |
|-------|------|-------------|
| `DIALOG_WIDTH` | `int` | `340`; fixed width used for wrapping and panel sizing. |
| `MIN_DIALOG_HEIGHT` | `int` | `92`; floor for the computed height. |
| `PADDING` | `int` | `10`; inset for text, buttons, and the base-class title. |
| `BUTTON_HEIGHT` | `int` | `20`; action-button height. |
| `BUTTON_GAP` | `int` | `4`; spacing between buttons. |
| `BUTTON_MIN_WIDTH` | `int` | `48`; minimum width passed to `LvcButtonRowLayout`. |
| `BUTTON_TEXT_PADDING` | `int` | `12`; added to the measured label width. |
| `LINE_HEIGHT` | `int` | `12`; vertical step per wrapped line. |
| `MESSAGE_COLOR` | `int` | `0xFFAAAAAA`; grey text colour. |
| `keepChangesAction` | `Runnable` | Stored callback for the "Keep changes" choice. |
| `deleteChangesAction` | `Runnable` | Stored callback for the "Delete changes" choice. |
| `cancelAction` | `Runnable` | Stored callback for Cancel and Escape. |
| `lines` | `List<String>` | Wrapped note lines; replaced by `initGui`, defaults to `List.of()`. |
| `handled` | `boolean` | One-shot dismissal guard, `false` until `chooseAndClose` runs. |

---

## 5. Constructor

```java
GuiLvcDeleteVersionDialog(Screen parent, Runnable keepChangesAction, Runnable deleteChangesAction, Runnable cancelAction)
```

Calls `super(parent, "gitmatica.gui.title.lvc_project.delete_version", DIALOG_WIDTH, MIN_DIALOG_HEIGHT, PADDING)`, so the base class sets the parent, translates the title, disables the title hierarchy, and applies the initial 340×92 size. It then assigns the three callbacks to their final fields without null checks; `lines` and `handled` keep their defaults and are populated by `initGui`. No repository or client state is read during construction.

---

## 6. `initGui()`

```java
public void initGui()
```

Drops the previous elements with `clearElements`, then re-wraps the translated `gitmatica.gui.message.lvc_project.delete_version_note` to `DIALOG_WIDTH - PADDING * 2` inside `LvcGuiText.wrapTextToWidth`, measuring each candidate line with `this::getStringWidth`. With `textHeight = lines.size() * LINE_HEIGHT`, the panel height becomes `Math.max(MIN_DIALOG_HEIGHT, PADDING + 16 + textHeight + 14 + BUTTON_HEIGHT + PADDING)`, i.e. a 70-pixel fixed chrome budget plus the text; the 92-pixel minimum covers the one-line and empty-message cases. It applies the result with `setWidthAndHeight`, centers the dialog, and calls `createButtons`. The method runs on the client thread and performs no I/O.

---

## 7. `onKeyTyped()`

```java
public boolean onKeyTyped(KeyEvent input)
```

Checks only `input.key()`: `KeyCodes.KEY_ESCAPE` routes to `chooseAndClose(cancelAction)` and returns `true`, so Escape behaves exactly like the Cancel button. Any other key is passed to the base class, which applies malilib's normal screen handling. There is no text input in this dialog, so no other key is expected to be consumed.

---

## 8. `drawPanelContents()`

```java
protected void drawPanelContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

Called by `GuiLvcPanelDialog.drawContents` after the panel background and title. It starts at `dialogTop + 28` and renders each cached line at `dialogLeft + PADDING` with `drawStringWithShadow` in `MESSAGE_COLOR`, advancing `y` by `LINE_HEIGHT`. The extra 28 pixels leave room for the title drawn at the base class's default 6-pixel offset; the cursor and interpolation arguments are ignored.

---

## 9. `createButtons()`

```java
private void createButtons()
```

Resolves the three labels (`gitmatica.gui.button.lvc_project.keep_changes`, `gitmatica.gui.button.lvc_project.delete_changes`, and malilib's `malilib.gui.button.cancel`), anchors the row at `dialogLeft + PADDING` and `dialogTop + dialogHeight - PADDING - BUTTON_HEIGHT`, and creates an `LvcButtonRowLayout` with `BUTTON_HEIGHT`, `BUTTON_GAP`, `BUTTON_MIN_WIDTH`, `BUTTON_TEXT_PADDING`, and `this::getStringWidth`. Each `buttons.next(label)` produces a text-sized `ButtonGeneric`; the three are registered with `addButton` and a lambda that calls `chooseAndClose` with the matching callback, in keep/delete/cancel order.

---

## 10. `chooseAndClose()`

```java
private void chooseAndClose(Runnable action)
```

The single exit path for all choices. It returns early when `handled` is already `true`, otherwise sets `handled`, calls `closeGui(true)` to dismiss the dialog, and runs `action` afterwards. Ordering matters: the screen is closed before the callback, so the callback can open another screen, show an in-game message, or start a task without racing the dialog; and the flag makes a button click followed by Escape (or a double click) idempotent. If the callback throws, the exception propagates after the dialog is already closed.
