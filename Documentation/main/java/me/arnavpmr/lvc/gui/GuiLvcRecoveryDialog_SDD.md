# GuiLvcRecoveryDialog — Software Detailed Design

> **API Documentation:** [GuiLvcRecoveryDialog.md](./GuiLvcRecoveryDialog.md)  
> **Source File:** [GuiLvcRecoveryDialog.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcRecoveryDialog.java)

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
- [9. `createLines()`](#9-createlines)
- [10. `addWrappedLine()`](#10-addwrappedline)
- [11. `createButtons()`](#11-createbuttons)
- [12. `chooseAndClose()`](#12-chooseandclose)
- [13. `displayOperation()`](#13-displayoperation)
- [14. `shortCommit()`](#14-shortcommit)
- [15. `formatStartedAt()`](#15-formatstartedat)
- [16. `RecoveryLine`](#16-recoveryline)
- [17. `text()`](#17-text)
- [18. `metadata()`](#18-metadata)


## Usage

`LvcProjectRecoveryWorkflow.promptPendingInterruptedOperation` constructs the dialog on the client thread when an operation journal survives a restart or an in-session interruption, passing the current screen as parent plus three callbacks: restart the operation, abort it, or postpone the decision. The dialog is purely presentational: it reads the journal entry, formats it, and closes itself before running whichever callback the player chose. `displayOperation` is reused outside the dialog by the recovery workflow and `LvcInterruptedOperationPrompts`, so the class also owns the canonical operation-to-label mapping.

---

## 1. Overview

An interrupted Gitmatica operation leaves `LvcOperationJournal` data describing what was being attempted and how far it got. Before the project screen can be used, the user must decide whether to resume that operation, mark it aborted, or postpone. This dialog is the UI for that decision: it shows the operation name and, when recorded, the target commit, target branch and start time, and offers the three actions as a button row.

The class extends `GuiLvcPanelDialog`, Gitmatica's package-private dark-panel dialog base, which draws the parent screen behind an outlined box, handles popups, and routes panel drawing through `drawPanelContents`. That inheritance fixes the visual style and the method contract but supplies none of the layout: this class computes its own dynamic height from the wrapped line count, keeps the width fixed at `DIALOG_WIDTH`, positions text relative to `dialogTop`, and builds its buttons with `LvcButtonRowLayout` so labels of different lengths still receive a consistent height and gap.

The design invariants are small but load-bearing: `initGui` must be idempotent because malilib calls it again on resize, hence `clearElements()` before recreating the row; `chooseAndClose` must be single-shot because both a button click and Escape can arrive for the same dialog, hence the `handled` latch; and the dialog must never call a callback before closing, because the recovery actions open other screens and task messages. The line model separates prose rows (`value == null`) from metadata rows so one list can drive both the wrapping and the two-column rendering.

Nested types: `RecoveryLine`  -  private record `(String label, String value)` representing either a wrapped prose line (`value == null`) or a label/value metadata row, built by the static factories `text` and `metadata`.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcRecoveryDialog.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/GuiLvcRecoveryDialog.java
skinparam packageStyle rectangle

rectangle "GuiLvcRecoveryDialog.java" <<FileLevel>> as file_GuiLvcRecoveryDialog {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GuiLvcRecoveryDialog {
    component "GuiLvcRecoveryDialog.java::<b>RecoveryLine()</b>" <<FunctionLevel>> as m_1
    component "GuiLvcRecoveryDialog.java::<b>addWrappedLine()</b>" <<FunctionLevel>> as m_2
    component "GuiLvcRecoveryDialog.java::<b>chooseAndClose()</b>" <<FunctionLevel>> as m_3
    component "GuiLvcRecoveryDialog.java::<b>createButtons()</b>" <<FunctionLevel>> as m_4
    component "GuiLvcRecoveryDialog.java::<b>createLines()</b>" <<FunctionLevel>> as m_5
    component "GuiLvcRecoveryDialog.java::<b>displayOperation()</b>" <<FunctionLevel>> as m_6
    component "GuiLvcRecoveryDialog.java::<b>drawPanelContents()</b>" <<FunctionLevel>> as m_7
    component "GuiLvcRecoveryDialog.java::<b>formatStartedAt()</b>" <<FunctionLevel>> as m_8
    component "GuiLvcRecoveryDialog.java::<b>initGui()</b>" <<FunctionLevel>> as m_9
    component "GuiLvcRecoveryDialog.java::<b>metadata()</b>" <<FunctionLevel>> as m_10
    component "GuiLvcRecoveryDialog.java::<b>onKeyTyped()</b>" <<FunctionLevel>> as m_11
    component "GuiLvcRecoveryDialog.java::<b>shortCommit()</b>" <<FunctionLevel>> as m_12
    component "GuiLvcRecoveryDialog.java::<b>text()</b>" <<FunctionLevel>> as m_13
  }
}

cloud "addButton()" as ext_3
cloud "formatCommitTime()" as ext_6
cloud "key()" as ext_8
cloud "label()" as ext_5
cloud "next()" as ext_4
cloud "parse()" as ext_7
cloud "run()" as ext_2
cloud "wrapTextToWidth()" as ext_1

m_1 <--> m_13
m_1 <--> m_1
m_1 <--> m_10
m_2 --> ext_1
m_2 <--> m_13
m_3 --> ext_2
m_4 --> ext_3
m_4 --> ext_4
m_4 --> m_3
m_5 --> m_2
m_5 <--> m_10
m_5 <--> m_6
m_5 <--> m_12
m_5 <--> m_8
m_7 --> ext_5
m_8 --> ext_6
m_8 --> ext_7
m_9 <--> m_5
m_9 --> m_4
m_10 <--> m_1
m_11 --> ext_8
m_11 --> m_3
m_11 <--> m_11
m_13 <--> m_1
@enduml
```

PlantUML sources: [light theme](GuiLvcRecoveryDialog_decomposition_light.puml) · [dark theme](GuiLvcRecoveryDialog_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import me.arnavpmr.lvc.git.LvcGitHistoryOps;
import java.time.Instant;
import java.util.ArrayList;
import java.util.List;
import net.minecraft.client.gui.screens.Screen;
import net.minecraft.client.input.KeyEvent;
import me.arnavpmr.lvc.task.LvcOperationJournal;
import fi.dy.masa.malilib.gui.button.ButtonGeneric;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.util.KeyCodes;
import fi.dy.masa.malilib.util.StringUtils;
```

- `LvcGitHistoryOps`  -  `formatCommitTime`, used to render the journal's ISO start time in the same format as the history list.
- `Instant`, `ArrayList`, `List`  -  timestamp parsing, the mutable line accumulator and the rendered line list.
- `Screen`, `KeyEvent`  -  the parent screen type and the key event inspected for Escape.
- `LvcOperationJournal`  -  the `Entry` payload and the `Operation` enum named by the dialog.
- `ButtonGeneric`  -  the button type returned by `LvcButtonRowLayout.next` and consumed by `addButton`.
- `GuiContext`  -  malilib render context passed to `drawStringWithShadow`.
- `KeyCodes`, `StringUtils`  -  the Escape constant and the translation calls for title, message and labels.

`GuiLvcPanelDialog`, `LvcButtonRowLayout` and `LvcGuiText` are in the same package and need no import.

---

## 3. Class Declaration

```java
class GuiLvcRecoveryDialog extends GuiLvcPanelDialog
{
```

Package-private non-final class extending the package's `GuiLvcPanelDialog`, which itself extends malilib's `GuiDialogBase`. Visibility is package-private because the dialog is created only by `LvcProjectRecoveryWorkflow`; the base class supplies the parent-screen rendering, the outlined panel, button handling and popup plumbing, while this class supplies the content and the three actions.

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
private static final int METADATA_LABEL_COLOR;
private final LvcOperationJournal.Entry entry;
private final LvcOperationJournal.Operation operation;
private final Runnable restartAction;
private final Runnable abortAction;
private final Runnable cancelAction;
private List<RecoveryLine> lines;
private boolean handled;
```

| Field | Type | Description |
|-------|------|-------------|
| `DIALOG_WIDTH` | `int` | `360`; fixed width for the panel, the wrapping width and the height formula. |
| `MIN_DIALOG_HEIGHT` | `int` | `132`; floor for the computed height so the title and button row always fit. |
| `PADDING` | `int` | `10`; text/button inset and part of the height arithmetic. |
| `BUTTON_HEIGHT` | `int` | `20`; button row height. |
| `BUTTON_GAP` | `int` | `4`; gap between buttons. |
| `BUTTON_MIN_WIDTH` | `int` | `40`; minimum button width before text measurement. |
| `BUTTON_TEXT_PADDING` | `int` | `6`; extra horizontal space around each label. |
| `LINE_HEIGHT` | `int` | `12`; per-line vertical advance and the per-line height unit. |
| `METADATA_LABEL_COLOR` | `int` | `0xFFAAAAAA`; gray for metadata labels; values use the inherited `COLOR_WHITE`. |
| `entry` | `LvcOperationJournal.Entry` | Immutable journal payload; only read after construction. |
| `operation` | `LvcOperationJournal.Operation` | Operation kind, supplied separately so the dialog does not have to parse `entry.operation()`. |
| `restartAction` | `Runnable` | Restart callback; run after the dialog closes. |
| `abortAction` | `Runnable` | Abort callback; run after the dialog closes. |
| `cancelAction` | `Runnable` | Cancel/Escape callback; run after the dialog closes. |
| `lines` | `List<RecoveryLine>` | Current render model; replaced wholesale by `initGui`, never mutated by the renderer. |
| `handled` | `boolean` | Latched by `chooseAndClose`; not reset, because the dialog is closed and discarded after one action. |

---

## 5. Constructor

```java
GuiLvcRecoveryDialog(Screen parent, LvcOperationJournal.Entry entry, LvcOperationJournal.Operation operation,
                     Runnable restartAction, Runnable abortAction, Runnable cancelAction)
```

Assigns the five components and calls `super(parent, "gitmatica.gui.title.lvc_project.recovery_required", DIALOG_WIDTH, MIN_DIALOG_HEIGHT, PADDING)`, which sets the parent, translates the title, disables the title hierarchy and applies the initial size. No validation or I/O happens here: the required strings are translated lazily during `initGui`/rendering, so a missing translation key cannot fail construction. The initial height is provisional; `initGui` replaces it with the text-dependent height before the dialog is first shown.

---

## 6. `initGui()`

```java
public void initGui()
```

Called by malilib when the screen is opened and again on resize. The order matters: `clearElements()` removes the previous buttons before `lines` is rebuilt, otherwise each resize would append another three-button row. The new height is `Math.max(MIN_DIALOG_HEIGHT, PADDING + 16 + textHeight + 14 + BUTTON_HEIGHT + PADDING)`, where `textHeight = lines.size() * LINE_HEIGHT`; the constants account for the title band (16 plus its offset), a 14-pixel gap above the row, the row itself and the bottom padding. `setWidthAndHeight(DIALOG_WIDTH, dialogHeight)` and `centerOnScreen()` follow, then `createButtons()` adds the row at the recomputed bottom.

---

## 7. `onKeyTyped()`

```java
public boolean onKeyTyped(KeyEvent input)
```

Compares `input.key()` against `KeyCodes.KEY_ESCAPE`. Escape calls `chooseAndClose(this.cancelAction)` and returns `true`; every other key delegates to `super.onKeyTyped(input)` so malilib's normal dialog handling (including any popup) still runs. The dialog does not override inventory-close or mouse handling, so clicking outside the panel is not a dismissal path; only a button or Escape resolves the prompt.

---

## 8. `drawPanelContents()`

```java
protected void drawPanelContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

The base panel calls this after drawing the outlined box and the title, so the method only renders text. It walks `lines` from `y = dialogTop + 28` (leaving the 28-pixel band used by the title and its offset) and, for each line, draws the label at `dialogLeft + PADDING` with `METADATA_LABEL_COLOR` when `value()` is non-null or `COLOR_WHITE` when it is `null`. Metadata values are drawn at `x + getStringWidth(label)` in `COLOR_WHITE`, which aligns the value column to the actual rendered label width instead of a fixed column, and the loop advances `y` by `LINE_HEIGHT`. Mouse coordinates and partial ticks are ignored because the dialog has no hover or animation behavior.

---

## 9. `createLines()`

```java
private List<RecoveryLine> createLines()
```

Builds a fresh `ArrayList<RecoveryLine>` every call. The first entry is always the translated `gitmatica.gui.message.lvc_project.recovery_required` prose, wrapped by `addWrappedLine` to `DIALOG_WIDTH - PADDING * 2` (340 pixels). A metadata row for `gitmatica.gui.label.lvc_project.recovery_name` with `displayOperation(this.operation)` always follows. Three optional rows are appended only when the entry value is both non-null and non-blank: `recovery_commit` with `shortCommit(entry.targetCommit())`, `recovery_branch` with `entry.targetBranch()` and `recovery_started_at` with `formatStartedAt(entry.startedAt())`. The order is fixed (message, name, commit, branch, started) so the most identifying information is closest to the message.

---

## 10. `addWrappedLine()`

```java
private void addWrappedLine(List<RecoveryLine> lines, String text, int maxWidth)
```

Calls `LvcGuiText.wrapTextToWidth(text, maxWidth, this::getStringWidth)` and appends one `RecoveryLine.text(line)` per produced line. Passing the dialog's own `getStringWidth` keeps wrapping identical to the width used later for the metadata value offset. An empty or whitespace-only text still produces at least the list returned by the wrapper, so the prose row is never silently dropped.

---

## 11. `createButtons()`

```java
private void createButtons()
```

Resolves the three labels with `StringUtils.translate` (`restart_operation`, `abort_operation`, `malilib.gui.button.cancel`) and positions the row at `dialogTop + dialogHeight - PADDING - BUTTON_HEIGHT`, starting at `dialogLeft + PADDING`. The `LvcButtonRowLayout` is constructed with the row's `y`, `BUTTON_HEIGHT`, `BUTTON_GAP`, `BUTTON_MIN_WIDTH`, `BUTTON_TEXT_PADDING` and `this::getStringWidth`, so each button width is `max(40, labelWidth + 6)` and the next button starts after the previous width plus the gap. Each `addButton` listener ignores the button and mouse arguments and calls `chooseAndClose` with the corresponding action, which is why the three paths cannot diverge.

---

## 12. `chooseAndClose()`

```java
private void chooseAndClose(Runnable action)
```

The single terminal path for every action. It returns immediately if `handled` is already `true`; otherwise it sets `handled`, calls `closeGui(true)` and then runs the action. Closing before running is deliberate: the callbacks may open a new GUI (`GuiBase.openGui`) or start tasks that show chat/HUD messages, and doing that from a still-open modal would either be overwritten by the close or leave the dialog stacked above the next screen. The latch also makes a key repeat or a double-click harmless, since the second call observes `handled` and exits without re-running the action.

---

## 13. `displayOperation()`

```java
static String displayOperation(LvcOperationJournal.Operation operation)
```

An expression-form switch over all eight `LvcOperationJournal.Operation` constants, each mapped to a translation key; because there is no `default` branch, adding a constant to the enum breaks compilation here until a label is chosen. The mapping is package-visible rather than private because `LvcProjectRecoveryWorkflow` (dialog invocation, restart messages and the merge/data-unreadable paths) and `LvcInterruptedOperationPrompts` (the "cancelled operations" summary) call it directly, which keeps every user-visible operation name identical. The returned strings are already translated; callers pass them as plain arguments.

---

## 14. `shortCommit()`

```java
private static String shortCommit(String commit)
```

`commit.length() <= 8 ? commit : commit.substring(0, 8)`, i.e. a defensive abbreviation that accepts an already-short id. Only the display row uses it; the journal entry keeps the full hash for the restart logic, which reads `entry.targetCommit()` directly.

---

## 15. `formatStartedAt()`

```java
private static String formatStartedAt(String startedAt)
```

Parses with `Instant.parse(startedAt)` and formats with `LvcGitHistoryOps.formatCommitTime`, matching the history list's date style. Both the parse and the format call are inside the `try`, and the `catch (Exception)` returns the original string. That fallback matters because the journal is plain JSON on disk: an older or hand-edited file can contain a timestamp the current parser rejects, and showing the raw text is better than dropping the row or failing the dialog.

---

## 16. `RecoveryLine`

```java
private record RecoveryLine(String label, String value)
```

Private record with an implicit canonical constructor and no validation. It encodes two shapes in one type: `value == null` means "wrapped prose", drawn entirely in white; a non-null `value` means "metadata", drawn with a gray label and a white value. The renderer branches on `value() == null` rather than on a separate flag, which keeps the record minimal and makes the factories the only way to express intent.

---

## 17. `text()`

```java
private static RecoveryLine text(String text)
```

Returns `new RecoveryLine(text, null)`. It is used only by `addWrappedLine`, once per wrapped segment, and its `null` value is what selects the prose rendering branch in `drawPanelContents`.

---

## 18. `metadata()`

```java
private static RecoveryLine metadata(String label, String value)
```

Returns `new RecoveryLine(label, value)`. `createLines` calls it for the operation name and for each optional entry field. It does not null-check `value`; the callers already gate on non-null and non-blank journal values, and passing `null` here would silently turn a metadata row into a prose row showing only the label.
