# GuiLvcRecoveryDialog

> **Software Detailed Documentation:** [GuiLvcRecoveryDialog_SDD.md](./GuiLvcRecoveryDialog_SDD.md)  
> **Source File:** [GuiLvcRecoveryDialog.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcRecoveryDialog.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [GuiLvcRecoveryDialog (Constructor)](#guilvcrecoverydialog-constructor)
- [initGui](#initgui)
- [onKeyTyped](#onkeytyped)
- [drawPanelContents](#drawpanelcontents)
- [createLines](#createlines)
- [addWrappedLine](#addwrappedline)
- [createButtons](#createbuttons)
- [chooseAndClose](#chooseandclose)
- [displayOperation](#displayoperation)
- [shortCommit](#shortcommit)
- [formatStartedAt](#formatstartedat)
- [RecoveryLine (record)](#recoveryline-record)
- [text](#text)
- [metadata](#metadata)
- [See Also](#see-also)


## Usage

`GuiLvcRecoveryDialog` is the modal prompt shown when a Gitmatica project has an interrupted operation journal entry. `LvcProjectRecoveryWorkflow.promptPendingInterruptedOperation` opens it with the journal `Entry`, its `Operation`, and three callbacks that restart, abort or postpone the recovery; the dialog itself never touches the repository. It is a `GuiLvcPanelDialog` (a dark outlined panel drawn over the parent screen) sized to its text, with a restart/abort/cancel button row. The same class also provides the package-level `displayOperation` mapping that the recovery workflow and `LvcInterruptedOperationPrompts` use to name an operation in messages.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcRecoveryDialog.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `DIALOG_WIDTH` (`int`)  -  Fixed dialog width `360`; `createLines` uses it to derive the wrapping width (`360 - 10 * 2`) and `initGui` passes it to `setWidthAndHeight`.
- `MIN_DIALOG_HEIGHT` (`int`)  -  Lower bound `132` for the computed panel height.
- `PADDING` (`int`)  -  `10`; inner padding used for the text left edge, the button row origin and the height/button placement arithmetic.
- `BUTTON_HEIGHT` (`int`)  -  `20`; height passed to the button layout and subtracted when positioning the row.
- `BUTTON_GAP` (`int`)  -  `4`; horizontal gap between adjacent buttons.
- `BUTTON_MIN_WIDTH` (`int`)  -  `40`; minimum width of each button.
- `BUTTON_TEXT_PADDING` (`int`)  -  `6`; horizontal space added to the measured label width.
- `LINE_HEIGHT` (`int`)  -  `12`; vertical advance per rendered line and the basis of the text-height calculation.
- `METADATA_LABEL_COLOR` (`int`)  -  `0xFFAAAAAA`; gray label color for metadata rows, while values and wrapped prose use `COLOR_WHITE`.
- `entry` (`LvcOperationJournal.Entry`)  -  Journal entry being recovered; read for `targetCommit`, `targetBranch` and `startedAt`.
- `operation` (`LvcOperationJournal.Operation`)  -  Normalized operation kind from the entry; rendered through `displayOperation`.
- `restartAction` (`Runnable`)  -  Run when the player chooses "restart operation".
- `abortAction` (`Runnable`)  -  Run when the player chooses "abort operation".
- `cancelAction` (`Runnable`)  -  Run on "cancel" and on Escape; leaves the journal in place.
- `lines` (`List<RecoveryLine>`)  -  Rendered text model rebuilt by `initGui` through `createLines`; initial value `List.of()`.
- `handled` (`boolean`)  -  Single-shot latch in `chooseAndClose`; prevents a second action after the dialog has already closed.

---

## GuiLvcRecoveryDialog (Constructor)

### Signature
```java
GuiLvcRecoveryDialog(Screen parent, LvcOperationJournal.Entry entry, LvcOperationJournal.Operation operation,
                     Runnable restartAction, Runnable abortAction, Runnable cancelAction)
```

### Description
Stores the entry, operation and three callbacks, then defers to `GuiLvcPanelDialog` with the `gitmatica.gui.title.lvc_project.recovery_required` title, `DIALOG_WIDTH`, `MIN_DIALOG_HEIGHT` and `PADDING`. The parent screen is what the panel renders behind itself; the constructor performs no validation and never reads the repository.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `parent` | `Screen` | Screen drawn behind the dialog and restored when it closes; may be `null` for the base class but callers pass the project screen. |
| `entry` | `LvcOperationJournal.Entry` | Interrupted operation record whose target commit, target branch and start time are displayed when present. |
| `operation` | `LvcOperationJournal.Operation` | Operation kind used to pick the human-readable name. |
| `restartAction` | `Runnable` | Recovery action executed after the dialog closes. |
| `abortAction` | `Runnable` | Abort action executed after the dialog closes. |
| `cancelAction` | `Runnable` | Cancel/Escape action executed after the dialog closes. |

### Returns
`GuiLvcRecoveryDialog` instance.

---

## initGui

### Signature
```java
public void initGui()
```

### Description
Rebuilds the dialog for the current line set: `clearElements()` drops the previous button row, `lines` is regenerated by `createLines()`, and the height is computed as `max(MIN_DIALOG_HEIGHT, PADDING + 16 + lines.size() * LINE_HEIGHT + 14 + BUTTON_HEIGHT + PADDING)`. It then applies `setWidthAndHeight(DIALOG_WIDTH, dialogHeight)`, centers the dialog with `centerOnScreen()` and calls `createButtons()`, so a relayout always re-measures the wrapped text and repositions the buttons.

### Parameters
None.

### Returns
`void`

---

## onKeyTyped

### Signature
```java
public boolean onKeyTyped(KeyEvent input)
```

### Description
Escape closes the dialog through `chooseAndClose(cancelAction)` and is reported as handled; every other key is passed to `super.onKeyTyped(input)`. Because cancel runs the supplied callback, dismissing with Escape still goes through the recovery workflow (which logs the cancellation and leaves the journal untouched) rather than closing silently.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `input` | `KeyEvent` | Key event to inspect; only `input.key() == KeyCodes.KEY_ESCAPE` is intercepted. |

### Returns
`true` when Escape was consumed, otherwise the result of the inherited `super.onKeyTyped(input)`.

---

## drawPanelContents

### Signature
```java
protected void drawPanelContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

### Description
Renders the `lines` list starting at `dialogTop + 28`, one `LINE_HEIGHT` apart. Each line's label is drawn at `dialogLeft + PADDING` in `METADATA_LABEL_COLOR` when the line has a value, or `COLOR_WHITE` for wrapped prose; metadata values follow immediately at `x + getStringWidth(label)` in `COLOR_WHITE`. The fixed offset of `28` leaves room for the title band the base panel draws above the content.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Malilib GUI context used for the two `drawStringWithShadow` calls. |
| `mouseX` | `int` | Cursor x; unused. |
| `mouseY` | `int` | Cursor y; unused. |
| `partialTicks` | `float` | Frame interpolation; unused. |

### Returns
`void`

---

## createLines

### Signature
```java
private List<RecoveryLine> createLines()
```

### Description
Builds the text model: first the translated `gitmatica.gui.message.lvc_project.recovery_required` message, wrapped to `DIALOG_WIDTH - PADDING * 2`; then a metadata row for the operation name (`gitmatica.gui.label.lvc_project.recovery_name` plus `displayOperation(operation)`). Optional rows follow only when the corresponding entry value is non-null and non-blank: `recovery_commit` with `shortCommit(entry.targetCommit())`, `recovery_branch` with `entry.targetBranch()`, and `recovery_started_at` with `formatStartedAt(entry.startedAt())`.

### Parameters
None.

### Returns
A new mutable `ArrayList<RecoveryLine>` in display order; never `null`.

---

## addWrappedLine

### Signature
```java
private void addWrappedLine(List<RecoveryLine> lines, String text, int maxWidth)
```

### Description
Wraps `text` with `LvcGuiText.wrapTextToWidth(text, maxWidth, this::getStringWidth)` and appends each produced line as a value-less `RecoveryLine.text(line)`. Measuring through `getStringWidth` keeps the wrapping consistent with malilib's font metrics rather than assuming a character count.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `lines` | `List<RecoveryLine>` | Target list to append to; mutated in place. |
| `text` | `String` | Already-translated prose to wrap. |
| `maxWidth` | `int` | Maximum line width in GUI pixels. |

### Returns
`void`

---

## createButtons

### Signature
```java
private void createButtons()
```

### Description
Translates the three labels (`gitmatica.gui.button.lvc_project.restart_operation`, `abort_operation` and `malilib.gui.button.cancel`), positions the row at `dialogTop + dialogHeight - PADDING - BUTTON_HEIGHT` starting at `dialogLeft + PADDING`, and creates an `LvcButtonRowLayout` with `BUTTON_HEIGHT`, `BUTTON_GAP`, `BUTTON_MIN_WIDTH`, `BUTTON_TEXT_PADDING` and `this::getStringWidth`. Each button is added with a click listener that calls `chooseAndClose` with the matching action, so restart, abort and cancel share the same single-shot close path.

### Parameters
None.

### Returns
`void`

---

## chooseAndClose

### Signature
```java
private void chooseAndClose(Runnable action)
```

### Description
Guards against double activation with the `handled` latch: once a button or Escape has fired, later calls return immediately. On the first call it sets `handled`, closes the dialog with `closeGui(true)` and then runs `action.run()`, so the callback executes after the screen is gone and can safely open another GUI or start a task.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `action` | `Runnable` | One of the three stored callbacks; run exactly once. |

### Returns
`void`

---

## displayOperation

### Signature
```java
static String displayOperation(LvcOperationJournal.Operation operation)
```

### Description
Maps each journal operation to its localized action label with an exhaustive switch: `INIT` to `gitmatica.gui.button.lvc_project.create_short`, `SAVE` to `save_version`, `UPDATE_AREAS` to `update_areas`, `CHECKOUT` to `checkout_version`, `DISCARD` to `discard_changes`, `CLEAR` to `clear_area`, `MERGE` to `branch_action_merge`, and `DELETE_VERSION` to `gitmatica.gui.label.lvc_project.delete_latest_version`. It is package-visible because `LvcProjectRecoveryWorkflow` and `LvcInterruptedOperationPrompts` reuse the same wording in their messages, so the dialog and the follow-up messages cannot name an operation differently.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `operation` | `LvcOperationJournal.Operation` | Operation constant to name; non-null (`switch` throws on `null`). |

### Returns
The translated label for the operation.

---

## shortCommit

### Signature
```java
private static String shortCommit(String commit)
```

### Description
Returns `commit` unchanged when it is at most eight characters long, otherwise its first eight characters. Used for the `recovery_commit` metadata row only; the restart logic reads the full `entry.targetCommit()` directly.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commit` | `String` | Non-null, non-blank commit id from the journal entry. |

### Returns
An 8-character-or-shorter commit id.

---

## formatStartedAt

### Signature
```java
private static String formatStartedAt(String startedAt)
```

### Description
Parses the journal's ISO-8601 timestamp with `Instant.parse` and formats it through `LvcGitHistoryOps.formatCommitTime`. Any parsing or formatting exception (the journal stores whatever string it was given) returns the original `startedAt` text, so a malformed timestamp degrades to raw display instead of hiding the row or failing the dialog.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `startedAt` | `String` | Non-blank timestamp string from `entry.startedAt()`, normally produced by `Instant.now().toString()`. |

### Returns
The formatted local time, or `startedAt` verbatim when it cannot be parsed.

---

## RecoveryLine (record)

### Signature
```java
private record RecoveryLine(String label, String value)
```

### Description
One rendered row. A `null` `value` marks wrapped prose: the label is the full text and is drawn in white with no second column. A non-null `value` marks a metadata row: a gray label followed by a white value. The record is immutable and created only by its two static factories.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `label` | `String` | Text drawn first: the whole prose line, or the metadata label. |
| `value` | `String` | Metadata value drawn after the label, or `null` for prose. |

### Returns
`RecoveryLine` instance.

---

## text

### Signature
```java
private static RecoveryLine text(String text)
```

### Description
Factory for a prose row, returning `new RecoveryLine(text, null)`. `drawPanelContents` treats the `null` value as the signal to use `COLOR_WHITE` for the label and to draw no second column.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `text` | `String` | Already-wrapped line content. |

### Returns
A `RecoveryLine` with a `null` value.

---

## metadata

### Signature
```java
private static RecoveryLine metadata(String label, String value)
```

### Description
Factory for a label/value row, returning `new RecoveryLine(label, value)`. `createLines` uses it for the operation name and for whichever of commit, branch and start time the entry supplies.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `label` | `String` | Translated metadata label. |
| `value` | `String` | Non-null display value. |

### Returns
A `RecoveryLine` with both components set.

---

## See Also

- **Software Detailed Design:** [GuiLvcRecoveryDialog_SDD.md](./GuiLvcRecoveryDialog_SDD.md)
