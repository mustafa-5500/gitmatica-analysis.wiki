# GuiLvcProjectCommandListeners — Software Detailed Design

> **API Documentation:** [GuiLvcProjectCommandListeners.md](./GuiLvcProjectCommandListeners.md)  
> **Source File:** [GuiLvcProjectCommandListeners.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcProjectCommandListeners.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `ButtonListener` (record)](#5-buttonlistener-record)
- [6. `actionPerformedWithButton()`](#6-actionperformedwithbutton)
- [7. `RemoteUrlSetter` (record)](#7-remoteurlsetter-record)
- [8. `setString()`](#8-setstring)
- [9. `CommitMessageSetter` (record)](#9-commitmessagesetter-record)
- [10. `setStrings()`](#10-setstrings)
- [11. `fullCommitMessage()`](#11-fullcommitmessage)
- [12. `UpdateAreasConfirmListener` (record)](#12-updateareasconfirmlistener-record)
- [13. `onActionConfirmed()` (Update areas)](#13-onactionconfirmed-update-areas)
- [14. `onActionCancelled()` (Update areas)](#14-onactioncancelled-update-areas)
- [15. `ResetAndCheckoutCommitConfirmListener` (record)](#15-resetandcheckoutcommitconfirmlistener-record)
- [16. `onActionConfirmed()` (Reset and checkout)](#16-onactionconfirmed-reset-and-checkout)
- [17. `onActionCancelled()` (Reset and checkout)](#17-onactioncancelled-reset-and-checkout)


## Usage

The records are constructed by `GuiLvcProjectController` while it builds the project screen, and by `GuiLvcProjectManager.initGui` indirectly through `controller.buttonListener(type)` for every action button. Their callback methods run on the client/render thread in response to a button click or dialog confirmation. `RemoteUrlSetter.setString` is the exception to the "no work in callbacks" rule: it performs JGit configuration and an optional synchronous push on that same thread, so a slow remote can stall the client while the dialog is being confirmed. None of the records own state; the controller field is the only link back to the repository.

---

## 1. Overview

`GuiLvcProjectCommandListeners` exists to keep malilib's callback interfaces out of the controller. Each nested record adapts one GUI interaction to one controller method: a button click becomes `handleButton(type)`, a remote-URL dialog result becomes `setRemote` plus `refreshRepositoryState` plus an optional `push`, a commit dialog result becomes a composed message passed to the save workflow, and confirmation dialogs become `updateAreasFromCurrentSelection()` or `resetWorkingTreeThenCheckoutCommit(commit)`. User-visible failures are reported through `LvcGuiMessages` with the `gitmatica.error.lvc_project.*` keys, and the `boolean` returns follow malilib's feedback convention (a rejected remote URL returns `false` so the input dialog stays open).

The class is a static holder: it has no fields, no instances, and a private no-op constructor. The records are deliberately package-private so only the `me.arnavpmr.lvc.gui` package can construct them, and their canonical constructors are implicit and perform no null checks, leaving validation to the methods they call.

Nested types:

- `ButtonListener`  -  `IButtonActionListener` that focuses the tracking overlay and dispatches a `GuiLvcProjectButtonType`.
- `RemoteUrlSetter`  -  `IStringConsumerFeedback` for the origin-URL dialog, optionally pushing after saving.
- `CommitMessageSetter`  -  `IStringDualConsumerFeedback` that validates and joins title/description for a commit.
- `UpdateAreasConfirmListener`  -  `IConfirmationListener` that starts the update-areas workflow.
- `ResetAndCheckoutCommitConfirmListener`  -  `IConfirmationListener` for reset-plus-checkout; currently declared without a construction site.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcProjectCommandListeners.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/GuiLvcProjectCommandListeners.java
skinparam packageStyle rectangle

rectangle "GuiLvcProjectCommandListeners.java" <<FileLevel>> as file_GuiLvcProjectCommandListeners {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GuiLvcProjectCommandListeners {
    component "GuiLvcProjectCommandListeners.java::<b>GuiLvcProjectCommandListeners()</b>" <<FunctionLevel>> as m_1
    component "GuiLvcProjectCommandListeners.java::<b>actionPerformedWithButton()</b>" <<FunctionLevel>> as m_2
    component "GuiLvcProjectCommandListeners.java::<b>fullCommitMessage()</b>" <<FunctionLevel>> as m_3
    component "GuiLvcProjectCommandListeners.java::<b>onActionCancelled()</b>" <<FunctionLevel>> as m_4
    component "GuiLvcProjectCommandListeners.java::<b>onActionConfirmed()</b>" <<FunctionLevel>> as m_5
    component "GuiLvcProjectCommandListeners.java::<b>setString()</b>" <<FunctionLevel>> as m_6
    component "GuiLvcProjectCommandListeners.java::<b>setStrings()</b>" <<FunctionLevel>> as m_7
  }
}

cloud "commitStoredSelectionWithCurrentSelectionFallback()" as ext_10
cloud "describeRemoteFailure()" as ext_9
cloud "focusTrackingOverlay()" as ext_1
cloud "handleButton()" as ext_2
cloud "initGui()" as ext_8
cloud "push()" as ext_6
cloud "refreshRepositoryState()" as ext_5
cloud "resetWorkingTreeThenCheckoutCommit()" as ext_3
cloud "setRemote()" as ext_4
cloud "show()" as ext_7

m_2 --> ext_1
m_2 --> ext_2
m_5 --> ext_3
m_6 --> ext_4
m_6 --> ext_5
m_6 --> ext_6
m_6 --> ext_7
m_6 --> ext_8
m_6 --> ext_9
m_7 --> ext_7
m_7 --> ext_10
m_7 <--> m_3
@enduml
```

PlantUML sources: [light theme](GuiLvcProjectCommandListeners_decomposition_light.puml) · [dark theme](GuiLvcProjectCommandListeners_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import me.arnavpmr.lvc.git.LvcGitRemoteOps;
import me.arnavpmr.lvc.git.LvcCommitInfo;
import fi.dy.masa.malilib.gui.Message.MessageType;
import fi.dy.masa.malilib.gui.button.ButtonBase;
import fi.dy.masa.malilib.gui.button.IButtonActionListener;
import fi.dy.masa.malilib.interfaces.IConfirmationListener;
import fi.dy.masa.malilib.interfaces.IStringConsumerFeedback;
import fi.dy.masa.malilib.interfaces.IStringDualConsumerFeedback;
```

- LVC Git layer (`LvcGitRemoteOps`, `LvcCommitInfo`)  -  remote configuration/push and the commit identity carried by the reset confirmation.
- malilib (`MessageType`, `ButtonBase`, `IButtonActionListener`, `IConfirmationListener`, `IStringConsumerFeedback`, `IStringDualConsumerFeedback`)  -  message severities, the button callback, and the three dialog callback contracts the records implement.
- No imports for `GuiLvcProjectController`, `GuiLvcMessages`, or `LvcDiagnostics`: they live in the same package.

---

## 3. Class Declaration

```java
final class GuiLvcProjectCommandListeners
{
```

Package-private and final: a non-instantiable container whose only purpose is to group the listener records for the project GUI. The records themselves are implicitly static nested types and are visible only inside `me.arnavpmr.lvc.gui`.

---

## 4. Constructor

```java
private GuiLvcProjectCommandListeners()
```

Empty private constructor that suppresses instantiation. It is documented because it states the design intent: the class is a namespace, not a collaborator, and all behavior lives in the records.

---

## 5. `ButtonListener` (record)

```java
record ButtonListener(GuiLvcProjectButtonType type, GuiLvcProjectController controller) implements IButtonActionListener
```

Record adapter for every project action button. `type` is the action enum from `GuiLvcProjectButtonType`; `controller` is the single controller that owns the project manager screen and its repository. The record is created in `GuiLvcProjectController.buttonListener`, so each button holds its own immutable pair.

---

## 6. `actionPerformedWithButton()`

```java
public void actionPerformedWithButton(ButtonBase button, int mouseButton)
```

First calls `controller.focusTrackingOverlay()`, then `controller.handleButton(type)`. Focusing first means the Litematica overlay is brought to the front even if `handleButton` refuses the action because another LVC operation is running or an interrupted-operation prompt is pending; `focusTrackingOverlay` itself is a no-op returning `false` when no overlay is registered. The mouse arguments are ignored, and the method discards `handleButton`'s void result.

---

## 7. `RemoteUrlSetter` (record)

```java
record RemoteUrlSetter(GuiLvcProjectController controller, boolean pushAfterSave) implements IStringConsumerFeedback
```

Record passed as the feedback consumer of `GuiLvcTextInputDialog` for the remote-URL dialog. `controller` supplies the repository directory, the screen to reinitialise, and the state refresh; `pushAfterSave` selects the "configure and push" path used when Push is pressed on a repository without an origin. The implicit canonical constructor performs no validation.

---

## 8. `setString()`

```java
public boolean setString(String remoteUrl)
```

The whole operation is wrapped in one `try`/`catch (Exception)`:

1. `LvcGitRemoteOps.setRemote(controller.gui.repositoryDirectory, remoteUrl)` validates the URL (non-blank, not SSH) and writes `remote.origin.url`, the `+refs/heads/*:refs/remotes/origin/*` fetch spec, and remote-tracking metadata into the repository config.
2. `controller.refreshRepositoryState()` re-reads the detached/branch/remote fields and calls `gui.updateTitle()`; it has its own internal `try`/`catch` and reports `gitmatica.error.lvc_project.history_failed` instead of propagating.
3. With `pushAfterSave == true`, `LvcGitRemoteOps.push(...)` runs and the method shows `gitmatica.message.lvc_project.pushed`. The push status strings are discarded.
4. With `pushAfterSave == false`, `controller.gui.initGui()` rebuilds the screen and the method shows `gitmatica.message.lvc_project.remote_updated` with `remoteUrl.trim()`.

A thrown exception is converted to `MessageType.ERROR` with `gitmatica.error.lvc_project.push_failed` (push path) or `gitmatica.error.lvc_project.remote_failed` (plain edit), using `LvcGitRemoteOps.describeRemoteFailure(e)` so SSH/credential problems get an actionable explanation. Returning `false` makes `GuiLvcTextInputDialog.applyValue` keep the dialog open and refocus the text field.

---

## 9. `CommitMessageSetter` (record)

```java
record CommitMessageSetter(GuiLvcProjectController controller) implements IStringDualConsumerFeedback
```

Record used as the dual-string consumer of `GuiLvcCommitMessageDialog`. The only component is the controller that starts the commit. It has no state beyond that reference and is created per `openCommitMessageDialog` call.

---

## 10. `setStrings()`

```java
public boolean setStrings(String title, String description)
```

Validates the title first: `null` or `isBlank()` produces `gitmatica.error.lvc_project.commit_failed` with the hard-coded detail `"Commit message must not be blank"` and returns `false`. Otherwise it calls `controller.commitStoredSelectionWithCurrentSelectionFallback(fullCommitMessage(title, description))` and returns `true`. Because `GuiLvcCommitMessageDialog` already rejects a blank title in `applyValues`, this guard mainly protects direct callers and keeps the listener self-contained; the controller call re-checks for interrupted operations before starting the task.

---

## 11. `fullCommitMessage()`

```java
private String fullCommitMessage(String title, String description)
```

Strips the title and normalizes a `null` description to `""` before stripping it. A blank description yields the title alone; otherwise the result is `title + "\n\n" + description`, giving Git a one-line subject and a separated body. The method does not mutate its inputs and performs no escaping.

---

## 12. `UpdateAreasConfirmListener` (record)

```java
record UpdateAreasConfirmListener(GuiLvcProjectController controller) implements IConfirmationListener
```

Confirmation record passed to `GuiLvcConfirmAction` in `GuiLvcProjectController.updateAreas` after the area selection has been validated and the region count computed. It holds only the controller reference.

---

## 13. `onActionConfirmed()` (Update areas)

```java
public boolean onActionConfirmed()
```

Calls `controller.updateAreasFromCurrentSelection()`, which early-returns when an interrupted operation must be handled first and otherwise delegates to `LvcVersionWorkflow.updateAreasFromCurrentSelection`. Returns `true` unconditionally, so malilib closes the confirmation even when the downstream workflow declines to start.

---

## 14. `onActionCancelled()` (Update areas)

```java
public boolean onActionCancelled()
```

Empty cancellation handler. It performs no repository work and returns `true` to let the dialog close.

---

## 15. `ResetAndCheckoutCommitConfirmListener` (record)

```java
record ResetAndCheckoutCommitConfirmListener(GuiLvcProjectController controller, LvcCommitInfo commit) implements IConfirmationListener
```

Confirmation record that pairs a hard reset with a checkout. `controller` performs the work and `commit` is the target version. A search of the current source finds no construction site for this record; its only collaborator is `GuiLvcProjectController.resetWorkingTreeThenCheckoutCommit`, which is likewise unreferenced outside this listener, so the pair is currently dormant.

---

## 16. `onActionConfirmed()` (Reset and checkout)

```java
public boolean onActionConfirmed()
```

Calls `controller.resetWorkingTreeThenCheckoutCommit(commit)`. That method first checks for a pending interrupted operation, then runs `LvcGitBranchOps.resetWorkingTreeToHead` and delegates to `controller.checkoutCommit(commit)`; an exception from the reset is reported as a `CHECKOUT` task error. The listener returns `true` so the confirmation closes regardless of the outcome.

---

## 17. `onActionCancelled()` (Reset and checkout)

```java
public boolean onActionCancelled()
```

Empty cancellation handler; the working tree, HEAD, and overlay state are unchanged. Returns `true` to dismiss the dialog.
