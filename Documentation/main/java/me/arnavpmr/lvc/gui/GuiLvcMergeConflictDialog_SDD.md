# GuiLvcMergeConflictDialog — Software Detailed Design

> **API Documentation:** [GuiLvcMergeConflictDialog.md](./GuiLvcMergeConflictDialog.md)  
> **Source File:** [GuiLvcMergeConflictDialog.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcMergeConflictDialog.java)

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
- [9. `drawMessageLines()`](#9-drawmessagelines)
- [10. `createButtons()`](#10-createbuttons)
- [11. `chooseAndClose()`](#11-chooseandclose)
- [12. `cancelAndClose()`](#12-cancelandclose)


## Usage

`LvcMergeWorkflow.openMergeConflictDialog` opens this dialog on the client thread when a branch merge aborts with `LvcMergeConflictException`, before any semantic restore is scheduled. The dialog plays no part in the merge itself: it only collects the player's policy choice and hands it to the `Consumer` the workflow passed, which re-attempts `LvcBranchMergeOps.mergeBranch(repositoryDirectory, sourceBranch, identity, resolution)`. Cancelling (button or Escape) invokes the workflow's cleanup, which releases the `LvcOperationHandle` and reports the conflict error instead of retrying.

---

## 1. Overview

The dialog is a fixed-format choice panel built on [`GuiLvcPanelDialog`](./GuiLvcPanelDialog.md). Its message is static and comes from `gitmatica.gui.message.lvc_project.merge_conflict_choose`; the only variable part is the player's decision among the three semantic resolutions - base, incoming branch, or your side - or cancel. Because a merge that already failed once can fail again, the dialog does not present a "retry" action: the chosen resolution is passed straight back into the merge workflow, which re-validates uncommitted changes and can surface a second conflict through the normal error path.

Layout mirrors the other small dialogs: a 300-pixel-wide panel whose height grows with the wrapped message, a four-button row pinned to the bottom padding, and a `handled` flag that makes the dialog single-shot so the consumer and the cancel callback can never both run. The class holds no repository state and performs no I/O.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcMergeConflictDialog.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import me.arnavpmr.lvc.git.LvcBranchMergeConflictResolution;
import java.util.List;
import java.util.function.Consumer;
import net.minecraft.client.gui.screens.Screen;
import net.minecraft.client.input.KeyEvent;
import fi.dy.masa.malilib.gui.button.ButtonGeneric;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.util.KeyCodes;
import fi.dy.masa.malilib.util.StringUtils;
```

- LVC (`LvcBranchMergeConflictResolution`)  -  the enum the four actions map onto.
- Java (`List`, `Consumer`)  -  wrapped message storage and the resolution callback type.
- Minecraft (`Screen`, `KeyEvent`)  -  parent screen and Escape handling.
- malilib (`ButtonGeneric`, `GuiContext`, `KeyCodes`, `StringUtils`)  -  button construction, render context, key codes, and translation.

---

## 3. Class Declaration

```java
class GuiLvcMergeConflictDialog extends GuiLvcPanelDialog
{
```

Package-private, non-final class: only `LvcMergeWorkflow` creates it, and it inherits the panel chrome, popup plumbing, and render order from [`GuiLvcPanelDialog`](./GuiLvcPanelDialog.md).

---

## 4. Instance Fields

```java
private static final String TITLE_KEY;
private static final String MESSAGE_KEY;
private static final int DIALOG_WIDTH;
private static final int MIN_DIALOG_HEIGHT;
private static final int PADDING;
private static final int MESSAGE_Y;
private static final int BUTTON_TOP_GAP;
private static final int BUTTON_HEIGHT;
private static final int BUTTON_GAP;
private static final int BUTTON_MIN_WIDTH;
private static final int BUTTON_TEXT_PADDING;
private static final int MESSAGE_COLOR;
private static final int LINE_HEIGHT;
private final Consumer<LvcBranchMergeConflictResolution> resolutionConsumer;
private final Runnable cancelAction;
private List<String> messageLines;
private boolean handled;
```

| Field | Type | Description |
|-------|------|-------------|
| `TITLE_KEY` | `String` | `"gitmatica.gui.title.lvc_project.merge_conflict"`. |
| `MESSAGE_KEY` | `String` | `"gitmatica.gui.message.lvc_project.merge_conflict_choose"`. |
| `DIALOG_WIDTH` | `int` | `300`; fixed panel width. |
| `MIN_DIALOG_HEIGHT` | `int` | `92`; floor for the computed height. |
| `PADDING` | `int` | `10`; content inset. |
| `MESSAGE_Y` | `int` | `30`; prompt block top offset. |
| `BUTTON_TOP_GAP` | `int` | `10`; gap between prompt and buttons. |
| `BUTTON_HEIGHT` | `int` | `20`; button row height. |
| `BUTTON_GAP` | `int` | `4`; gap between buttons. |
| `BUTTON_MIN_WIDTH` | `int` | `44`; minimum button width. |
| `BUTTON_TEXT_PADDING` | `int` | `14`; extra width added to a measured label. |
| `MESSAGE_COLOR` | `int` | `0xFFAAAAAA`; prompt text colour. |
| `LINE_HEIGHT` | `int` | `12`; per-line vertical advance. |
| `resolutionConsumer` | `Consumer<LvcBranchMergeConflictResolution>` | Receives the chosen resolution exactly once. |
| `cancelAction` | `Runnable` | Cleanup invoked on cancel or Escape. |
| `messageLines` | `List<String>` | Wrapped prompt; rebuilt on each `initGui`. |
| `handled` | `boolean` | One-shot guard shared by `chooseAndClose` and `cancelAndClose`. |

---

## 5. Constructor

```java
GuiLvcMergeConflictDialog(Screen parent, Consumer<LvcBranchMergeConflictResolution> resolutionConsumer, Runnable cancelAction)
```

Passes the parent, `TITLE_KEY`, `DIALOG_WIDTH`, `MIN_DIALOG_HEIGHT`, and `PADDING` to the base constructor and stores the resolution consumer and cancel callback. It resolves no text and creates no widgets, so construction is side-effect free; the message is translated and measured in `initGui`.

---

## 6. `initGui()`

```java
public void initGui()
```

Clears the element list, wraps `StringUtils.translate(MESSAGE_KEY)` with `LvcGuiText.wrapTextToWidth` at `DIALOG_WIDTH - PADDING * 2`, and computes `messageHeight` as `max(LINE_HEIGHT, messageLines.size() * LINE_HEIGHT)` so an empty wrap still reserves one line. The height is `max(MIN_DIALOG_HEIGHT, MESSAGE_Y + messageHeight + BUTTON_TOP_GAP + BUTTON_HEIGHT + PADDING)`; after resizing and centring, it calls `createButtons`, which relies on the final `dialogHeight` to pin the row to the bottom edge.

---

## 7. `onKeyTyped()`

```java
public boolean onKeyTyped(KeyEvent input)
```

Escape maps to `cancelAndClose()` and returns `true`; all other keys go to `super.onKeyTyped` so malilib-level shortcuts still apply.

---

## 8. `drawPanelContents()`

```java
protected void drawPanelContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

Draws the wrapped prompt by calling `drawMessageLines(ctx, dialogTop + MESSAGE_Y)`. The cursor and partial-tick parameters are unused.

---

## 9. `drawMessageLines()`

```java
private void drawMessageLines(GuiContext ctx, int y)
```

Iterates `messageLines` from `dialogLeft + PADDING`, drawing each entry with `drawStringWithShadow` in `MESSAGE_COLOR` and incrementing y by `LINE_HEIGHT`. The absolute starting y is a parameter so the caller controls the block position; the method does no clipping or scrolling.

---

## 10. `createButtons()`

```java
private void createButtons()
```

Creates one `LvcButtonRowLayout` at `dialogLeft + PADDING`, `dialogTop + dialogHeight - PADDING - BUTTON_HEIGHT` with the class's height, gap, minimum width, and text padding, then adds four buttons in order: the `merge_accept_base` label bound to `chooseAndClose(BASE)`, `merge_accept_incoming` to `chooseAndClose(INCOMING)`, `merge_accept_yours` to `chooseAndClose(YOURS)`, and the malilib cancel label to `cancelAndClose`. Button width grows with the translated labels, and the row is neither wrapped nor clipped, so a wide translation simply extends past the nominal 300-pixel panel width.

---

## 11. `chooseAndClose()`

```java
private void chooseAndClose(LvcBranchMergeConflictResolution resolution)
```

Returns immediately when `handled` is set. Otherwise it sets `handled = true`, closes the screen with `closeGui(true)`, and calls `resolutionConsumer.accept(resolution)`. The consumer runs after the screen is gone and is where the workflow retries the merge; exceptions from it are the workflow's responsibility, not the dialog's.

---

## 12. `cancelAndClose()`

```java
private void cancelAndClose()
```

Same guard and close sequence as `chooseAndClose`, but runs `cancelAction` without reporting a resolution. In the merge workflow this release path frees the operation handle and reports `gitmatica.error.lvc_project.merge_branch_conflicts`.
