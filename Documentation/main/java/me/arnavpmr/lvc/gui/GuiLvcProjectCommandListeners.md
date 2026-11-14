# GuiLvcProjectCommandListeners

> **Software Detailed Documentation:** [GuiLvcProjectCommandListeners_SDD.md](./GuiLvcProjectCommandListeners_SDD.md)  
> **Source File:** [GuiLvcProjectCommandListeners.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcProjectCommandListeners.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [GuiLvcProjectCommandListeners (Constructor)](#guilvcprojectcommandlisteners-constructor)
- [ButtonListener (record)](#buttonlistener-record)
- [actionPerformedWithButton](#actionperformedwithbutton)
- [RemoteUrlSetter (record)](#remoteurlsetter-record)
- [setString](#setstring)
- [CommitMessageSetter (record)](#commitmessagesetter-record)
- [setStrings](#setstrings)
- [fullCommitMessage](#fullcommitmessage)
- [UpdateAreasConfirmListener (record)](#updateareasconfirmlistener-record)
- [onActionConfirmed (UpdateAreas)](#onactionconfirmed-updateareas)
- [onActionCancelled (UpdateAreas)](#onactioncancelled-updateareas)
- [ResetAndCheckoutCommitConfirmListener (record)](#resetandcheckoutcommitconfirmlistener-record)
- [onActionConfirmed (ResetAndCheckout)](#onactionconfirmed-resetandcheckout)
- [onActionCancelled (ResetAndCheckout)](#onactioncancelled-resetandcheckout)
- [See Also](#see-also)


## Usage

`GuiLvcProjectCommandListeners` is a package-private namespace holding the malilib callback records used by the project manager screen. `GuiLvcProjectController.buttonListener(type)` builds a `ButtonListener` for every project button, the remote-URL prompt passes a `RemoteUrlSetter` into `GuiLvcTextInputDialog`, the commit prompt passes a `CommitMessageSetter` into `GuiLvcCommitMessageDialog`, and the update-areas confirmation passes an `UpdateAreasConfirmListener` into `GuiLvcConfirmAction`. The class itself is never instantiated; each record is created on demand on the client thread and immediately handed to a button or dialog.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcProjectCommandListeners.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## GuiLvcProjectCommandListeners (Constructor)

### Signature
```java
private GuiLvcProjectCommandListeners()
```

### Description
Private no-op constructor that prevents instantiation; the type is used only as a container for the nested listener records.

### Parameters
None.

### Returns
`GuiLvcProjectCommandListeners` instance.

---

## ButtonListener (record)

### Signature
```java
record ButtonListener(GuiLvcProjectButtonType type, GuiLvcProjectController controller) implements IButtonActionListener
```

### Description
Adapter that forwards a project-button click to the controller. The `type` component identifies the button action and `controller` is the project controller that owns the current repository and screen.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `type` | `GuiLvcProjectButtonType` | Action to perform; forwarded unchanged to `controller.handleButton`. |
| `controller` | `GuiLvcProjectController` | Controller whose tracking overlay is focused and whose button dispatcher runs. |

### Returns
`ButtonListener` instance.

---

## actionPerformedWithButton

### Signature
```java
public void actionPerformedWithButton(ButtonBase button, int mouseButton)
```

### Description
Calls `controller.focusTrackingOverlay()` and then `controller.handleButton(type)`. The overlay focus happens before any validation in `handleButton`, so the tracking overlay is brought forward even when the requested action is then rejected (for example because another LVC operation is already running). The click arguments are not inspected.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `button` | `ButtonBase` | Clicked button; unused. |
| `mouseButton` | `int` | Mouse button index; unused. |

### Returns
`void`

---

## RemoteUrlSetter (record)

### Signature
```java
record RemoteUrlSetter(GuiLvcProjectController controller, boolean pushAfterSave) implements IStringConsumerFeedback
```

### Description
Feedback consumer for the "Remote Git URL" dialog. It writes the entered URL as the repository's `origin` remote and optionally pushes immediately; `pushAfterSave` distinguishes the first-push flow from a plain URL edit.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Supplies `gui.repositoryDirectory`, refreshes repository state, and carries the owning screen. |
| `pushAfterSave` | `boolean` | When `true`, a successful save is followed by a push; when `false`, only the remote configuration changes. |

### Returns
`RemoteUrlSetter` instance.

---

## setString

### Signature
```java
public boolean setString(String remoteUrl)
```

### Description
Calls `LvcGitRemoteOps.setRemote(controller.gui.repositoryDirectory, remoteUrl)`, which rejects a blank URL and SSH remotes and rewrites `remote.origin.url`, the fetch refspec, and remote-tracking configuration. It then calls `controller.refreshRepositoryState()` so the branch/remote fields and title reflect the new origin. On success it either pushes and shows `gitmatica.message.lvc_project.pushed`, or calls `controller.gui.initGui()` and shows `gitmatica.message.lvc_project.remote_updated` with the trimmed URL; both paths return `true`. Any exception is reported with `gitmatica.error.lvc_project.push_failed` or `gitmatica.error.lvc_project.remote_failed`, using `LvcGitRemoteOps.describeRemoteFailure(e)` as the detail, and returns `false`, which makes `GuiLvcTextInputDialog` keep the dialog open.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `remoteUrl` | `String` | Raw text from the dialog; trimmed and validated by `LvcGitRemoteOps.setRemote` (must be non-blank and not SSH). |

### Returns
`boolean`  -  `true` when the remote was saved (and the optional push succeeded), `false` after a reported failure.

---

## CommitMessageSetter (record)

### Signature
```java
record CommitMessageSetter(GuiLvcProjectController controller) implements IStringDualConsumerFeedback
```

### Description
Feedback consumer for the commit-title/description dialog. It assembles the final commit message and hands it to `controller.commitStoredSelectionWithCurrentSelectionFallback`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Controller that starts the save-version commit with the composed message. |

### Returns
`CommitMessageSetter` instance.

---

## setStrings

### Signature
```java
public boolean setStrings(String title, String description)
```

### Description
Rejects a `null` or blank `title` by showing `gitmatica.error.lvc_project.commit_failed` with the literal detail `"Commit message must not be blank"` and returning `false`. Otherwise it calls `controller.commitStoredSelectionWithCurrentSelectionFallback(fullCommitMessage(title, description))` and returns `true`. This is a defensive second check: `GuiLvcCommitMessageDialog.applyValues` already blocks a blank title with its own translated error.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `title` | `String` | Commit title from the first field; must contain non-whitespace. |
| `description` | `String` | Optional description from the second field; may be `null` or blank. |

### Returns
`boolean`  -  `false` only for a blank title, `true` once the commit workflow has been invoked.

---

## fullCommitMessage

### Signature
```java
private String fullCommitMessage(String title, String description)
```

### Description
Strips both inputs (`title.strip()`; a `null` description becomes `""` before stripping). When the stripped description is blank it returns only the stripped title, otherwise `title + "\n\n" + description`. The blank-line separator produces a Git message whose first line is the subject.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `title` | `String` | Non-null title; callers have already rejected blank values. |
| `description` | `String` | Optional description; `null` is treated as empty. |

### Returns
`String`  -  the composed commit message.

---

## UpdateAreasConfirmListener (record)

### Signature
```java
record UpdateAreasConfirmListener(GuiLvcProjectController controller) implements IConfirmationListener
```

### Description
Confirmation adapter for the "Update Areas" probe, constructed with the project controller after the current area selection has been validated.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Controller on which the update-areas workflow is started. |

### Returns
`UpdateAreasConfirmListener` instance.

---

## onActionConfirmed (UpdateAreas)

### Signature
```java
public boolean onActionConfirmed()
```

### Description
Calls `controller.updateAreasFromCurrentSelection()`, which re-checks for interrupted operations before delegating to the version workflow, and reports that the dialog was handled.

### Parameters
None.

### Returns
`boolean`  -  always `true`.

---

## onActionCancelled (UpdateAreas)

### Signature
```java
public boolean onActionCancelled()
```

### Description
No-op cancellation; the dialog closes and no repository work is started.

### Parameters
None.

### Returns
`boolean`  -  always `true`.

---

## ResetAndCheckoutCommitConfirmListener (record)

### Signature
```java
record ResetAndCheckoutCommitConfirmListener(GuiLvcProjectController controller, LvcCommitInfo commit) implements IConfirmationListener
```

### Description
Confirmation adapter that pairs a reset of the working tree with a checkout of a captured commit. No construction site exists in the current source: the controller's `resetWorkingTreeThenCheckoutCommit` / `GuiLvcProjectCommandListeners.ResetAndCheckoutCommitConfirmListener` pair is declared but not yet wired into a dialog, unlike `UpdateAreasConfirmListener`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | `GuiLvcProjectController` | Controller that performs the reset and checkout. |
| `commit` | `LvcCommitInfo` | Commit to check out after the reset. |

### Returns
`ResetAndCheckoutCommitConfirmListener` instance.

---

## onActionConfirmed (ResetAndCheckout)

### Signature
```java
public boolean onActionConfirmed()
```

### Description
Calls `controller.resetWorkingTreeThenCheckoutCommit(commit)`, which first resets the working tree to HEAD with `LvcGitBranchOps.resetWorkingTreeToHead` and then delegates to `controller.checkoutCommit(commit)`; failures inside that method are reported as `CHECKOUT` task errors. Returns `true` so malilib closes the confirmation.

### Parameters
None.

### Returns
`boolean`  -  always `true`.

---

## onActionCancelled (ResetAndCheckout)

### Signature
```java
public boolean onActionCancelled()
```

### Description
No-op cancellation; the working tree and HEAD are left untouched.

### Parameters
None.

### Returns
`boolean`  -  always `true`.

---

## See Also

- **Software Detailed Design:** [GuiLvcProjectCommandListeners_SDD.md](./GuiLvcProjectCommandListeners_SDD.md)
- **Related:** [`GuiLvcProjectController`](./GuiLvcProjectController.md), [`GuiLvcProjectManager`](./GuiLvcProjectManager.md), [`GuiLvcTextInputDialog`](./GuiLvcTextInputDialog.md), [`GuiLvcCommitMessageDialog`](./GuiLvcCommitMessageDialog.md), [`LvcGitRemoteOps`](../git/LvcGitRemoteOps.md)
