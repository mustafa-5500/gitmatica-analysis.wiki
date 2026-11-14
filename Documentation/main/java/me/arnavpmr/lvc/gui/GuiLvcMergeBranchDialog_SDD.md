# GuiLvcMergeBranchDialog — Software Detailed Design

> **API Documentation:** [GuiLvcMergeBranchDialog.md](./GuiLvcMergeBranchDialog.md)  
> **Source File:** [GuiLvcMergeBranchDialog.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcMergeBranchDialog.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `initGui()`](#6-initgui)
- [7. `drawPanelContents()`](#7-drawpanelcontents)
- [8. `createButtons()`](#8-createbuttons)
- [9. `getDropdownAlignedButtonX()`](#9-getdropdownalignedbuttonx)
- [10. `mergeSelectedBranch()`](#10-mergeselectedbranch)


## Usage

`GuiLvcProjectController.promptMergeBranch()` opens this dialog with `GuiBase.openGui(new GuiLvcMergeBranchDialog(this, branches))` after the branch action menu selects merge and after its own guards have passed: no active `LvcTaskRegistry` operation, no detached HEAD, and a non-empty `mergeableBranchNames()` list (the current head is excluded there). The dialog is a single-screen modal session on the client thread, and it never touches JGit: pressing merge calls `controller.mergeBranch`, which hands the branch to `LvcMergeWorkflow.mergeBranch` for the scan/preflight/confirm pipeline.

---

## 1. Overview

The dialog has one job: pick the merge source. It inherits [`GuiLvcPanelDialog`](./GuiLvcPanelDialog.md), which draws the outlined panel and title, owns the single modal popup through `addPopup`, and exposes `dialogLeft`, `dialogTop`, `dialogWidth`, `dialogHeight`, `clearElements`, `addButton`, `closeGui`, `drawStringWithShadow` and `getStringWidth`. The layout is fixed and absolute: label at `dialogTop + 24`, dropdown at `dialogTop + 38`, buttons on the bottom edge. No validation happens here, and no error text is rendered  -  a rejected action always produces a controller or workflow message.

The state is minimal and one-way: the normalised candidate list is immutable after construction, the dropdown writes the current pick into `selectedBranch`, and `mergeSelectedBranch` reads it once. Because `controller.mergeBranch` returns `true` as soon as it has started the workflow, a `true` result is not proof that a merge happened; it only means the dialog should close and let the workflow's own confirmations and messages take over.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcMergeBranchDialog.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/GuiLvcMergeBranchDialog.java
skinparam packageStyle rectangle

rectangle "GuiLvcMergeBranchDialog.java" <<FileLevel>> as file_GuiLvcMergeBranchDialog {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GuiLvcMergeBranchDialog {
    component "GuiLvcMergeBranchDialog.java::<b>createButtons()</b>" <<FunctionLevel>> as m_1
    component "GuiLvcMergeBranchDialog.java::<b>drawPanelContents()</b>" <<FunctionLevel>> as m_2
    component "GuiLvcMergeBranchDialog.java::<b>getDropdownAlignedButtonX()</b>" <<FunctionLevel>> as m_3
    component "GuiLvcMergeBranchDialog.java::<b>initGui()</b>" <<FunctionLevel>> as m_4
    component "GuiLvcMergeBranchDialog.java::<b>mergeSelectedBranch()</b>" <<FunctionLevel>> as m_5
  }
}

cloud "WidgetLvcBranchDropdown()" as ext_3
cloud "addButton()" as ext_1
cloud "addPopup()" as ext_2
cloud "mergeBranch()" as ext_4

m_1 <--> m_3
m_1 --> ext_1
m_1 --> m_5
m_4 --> ext_2
m_4 --> ext_3
m_4 --> m_1
m_5 --> ext_4
@enduml
```

PlantUML sources: [light theme](GuiLvcMergeBranchDialog_decomposition_light.puml) · [dark theme](GuiLvcMergeBranchDialog_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import java.util.List;
import javax.annotation.Nullable;
import me.arnavpmr.lvc.gui.widgets.WidgetLvcBranchDropdown;

import fi.dy.masa.malilib.gui.button.ButtonGeneric;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.util.StringUtils;
```

- `WidgetLvcBranchDropdown`  -  the searchable branch selector popup and its `normalizeBranches` filter.
- malilib (`ButtonGeneric`, `GuiContext`, `StringUtils`)  -  the two buttons, the render context and title/label translation.
- `List`, `javax.annotation.Nullable`  -  the immutable candidate list and the nullable dropdown/selection fields.

The class imports no `MessageType` because it never shows a message itself; that distinction is what keeps all wording in the controller and workflow layers.

---

## 3. Class Declaration

```java
class GuiLvcMergeBranchDialog extends GuiLvcPanelDialog
{
```

Package-private, non-final subclass of the package's abstract panel dialog. It is instantiated only by `GuiLvcProjectController.promptMergeBranch()`; the base class owns the panel frame, the popup host and the widget list, while this subclass contributes the label, the dropdown and the merge/cancel pair.

---

## 4. Instance Fields

```java
private static final int DIALOG_WIDTH;
private static final int DIALOG_HEIGHT;
private static final int PADDING;
private static final int BUTTON_HEIGHT;
private static final int BUTTON_GAP;
private static final int BUTTON_TEXTURE_LEFT_INSET;
private static final int DROPDOWN_HEIGHT;
private static final int DROPDOWN_VISIBLE_ROWS;
private final GuiLvcProjectController controller;
private final List<String> branches;
@Nullable private WidgetLvcBranchDropdown branchDropdown;
@Nullable private String selectedBranch;
```

| Field | Type | Description |
|-------|------|-------------|
| `DIALOG_WIDTH` | `int` | `244`; fixed width. |
| `DIALOG_HEIGHT` | `int` | `98`; fixed height, since the dialog has no error strip. |
| `PADDING` | `int` | `10`; inner margin and the base-class panel padding. |
| `BUTTON_HEIGHT` | `int` | `20`; button row height. |
| `BUTTON_GAP` | `int` | `4`; gap between merge and cancel. |
| `BUTTON_TEXTURE_LEFT_INSET` | `int` | `2`; texture-border compensation for the merge button. |
| `DROPDOWN_HEIGHT` | `int` | `20`; closed dropdown height. |
| `DROPDOWN_VISIBLE_ROWS` | `int` | `6`; visible rows when open. |
| `controller` | `GuiLvcProjectController` | Final back-reference to the project controller; supplies the parent screen and the merge entry point. |
| `branches` | `List<String>` | Immutable normalised candidates; assigned once so a re-init can rebuild the dropdown. |
| `branchDropdown` | `WidgetLvcBranchDropdown` (`@Nullable`) | Popup widget created in `initGui`, null before the first init. |
| `selectedBranch` | `String` (`@Nullable`) | Current merge source; seeded from the first candidate and updated by the dropdown consumer. |

---

## 5. Constructor

```java
GuiLvcMergeBranchDialog(GuiLvcProjectController controller, List<String> branches)
```

Calls the base constructor with `controller.gui` as the parent, the title key `gitmatica.gui.title.lvc_project.merge_branch`, `DIALOG_WIDTH`, `DIALOG_HEIGHT` and `PADDING`. It then stores the controller, normalises the candidates through `WidgetLvcBranchDropdown.normalizeBranches` into an immutable list, and initialises `selectedBranch` to the first entry or `null`. No validation, logging or widget creation happens; a null controller fails on `controller.gui`, and a null list fails inside the normaliser.

---

## 6. `initGui()`

```java
public void initGui()
```

Clears the previous widgets, re-applies `DIALOG_WIDTH` by `DIALOG_HEIGHT`, centres the dialog, computes `dropdownX = dialogLeft + PADDING`, `dropdownY = dialogTop + 38` and `dropdownWidth = dialogWidth - PADDING * 2`, and registers `WidgetLvcBranchDropdown` via `addPopup` with the normalised list, the current `selectedBranch`, `null` for the head branch, and a consumer assigning the new selection. It then calls `createButtons()`. Because `selectedBranch` lives in the dialog rather than only in the widget, a re-init preserves the user's pick; the `null` head branch disables the HEAD check-mark and detached-HEAD label paths of the dropdown, which are unnecessary because the controller already excluded HEAD from the candidates.

---

## 7. `drawPanelContents()`

```java
protected void drawPanelContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

Draws the translated `gitmatica.gui.label.lvc_project.merge_branch_select` with shadow at `dialogLeft + PADDING`, `dialogTop + 24` in `COLOR_WHITE`. The panel background, border and title are drawn by the base class before this hook; `mouseX`, `mouseY` and `partialTicks` are accepted but not used.

---

## 8. `createButtons()`

```java
private void createButtons()
```

Adds the merge button (label `gitmatica.gui.button.lvc_project.branch_action_merge`, width `max(72, textWidth + 18)`) and the cancel button (label `malilib.gui.button.cancel`, width `max(60, textWidth + 18)`). Both are bottom-anchored at `dialogTop + dialogHeight - PADDING - BUTTON_HEIGHT`; merge uses `getDropdownAlignedButtonX()` and cancel is placed `BUTTON_GAP` after it. The merge listener calls `mergeSelectedBranch()`; the cancel listener calls `closeGui(true)` and does not notify the controller, so cancelling has no side effect beyond closing the screen.

---

## 9. `getDropdownAlignedButtonX()`

```java
private int getDropdownAlignedButtonX()
```

Returns the dropdown's left edge minus `BUTTON_TEXTURE_LEFT_INSET` (2), correcting for the button texture's border so both visible left edges coincide. When `branchDropdown` is null it returns `dialogLeft + PADDING`, which keeps the method safe to call before `initGui` has created the popup.

---

## 10. `mergeSelectedBranch()`

```java
private void mergeSelectedBranch()
```

Calls `controller.mergeBranch(selectedBranch)` and closes the dialog only when the result is `true`. The controller returns `false` exactly when the name is null or blank, after showing `gitmatica.error.lvc_project.merge_branch_required`; it does not consult `LvcTaskRegistry` at this point, because `promptMergeBranch` already checked for an active operation before opening the dialog. A non-blank name makes the controller call `LvcMergeWorkflow.mergeBranch(controller, name)` and return `true` straight away, so the dialog closes while the workflow is still running its own checks (active operation, unsaved changes, preflight and confirmation). Any later failure is therefore reported by the workflow on the project screen, not in this dialog.
