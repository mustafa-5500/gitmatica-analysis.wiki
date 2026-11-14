# GuiLvcDeleteBranchDialog — Software Detailed Design

> **API Documentation:** [GuiLvcDeleteBranchDialog.md](./GuiLvcDeleteBranchDialog.md)  
> **Source File:** [GuiLvcDeleteBranchDialog.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcDeleteBranchDialog.java)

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
- [10. `deleteSelectedBranch()`](#10-deleteselectedbranch)


## Usage

The dialog is opened by `GuiLvcProjectController.promptDeleteBranch()` after the project screen's branch action menu selects `DELETE`; that method first rejects an active operation, builds the deletable branch names (the current head is excluded there), reports `gitmatica.message.lvc_project.delete_branch_no_candidates` when the list is empty, and otherwise blurs the overlay inputs and calls `GuiBase.openGui(new GuiLvcDeleteBranchDialog(this, branches))`. The dialog lives for one modal session on the client thread: the constructor only captures state, `initGui` builds the widgets, and the Git delete is delegated back to the controller before the dialog closes. Nothing here touches JGit directly.

---

## 1. Overview

The class is a thin confirmation-and-selection surface over `GuiLvcProjectController.deleteBranch`. It inherits [`GuiLvcPanelDialog`](./GuiLvcPanelDialog.md), which draws the centred outlined panel, owns the single modal popup (`WidgetLvcPopupHost` via `addPopup`) and provides `dialogLeft` / `dialogTop` / `dialogWidth` / `dialogHeight`, `clearElements`, `addButton`, `closeGui`, `drawStringWithShadow` and `getStringWidth`. The layout is absolute: label at `dialogTop + 24`, dropdown at `+38`, button row pinned to the panel bottom.

Data flow is one-way. The normalised branch list is fixed at construction, the dropdown writes the user's pick into `selectedBranch`, and `deleteSelectedBranch` passes that value to the controller, whose non-null return value is the only success signal. The dialog deliberately holds no reference to the repository path or to `LvcGitBranchOps`  -  all validation, execution, repository refresh and failure messaging stay in the controller, so a failed delete leaves this dialog open with the controller's error message on screen.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcDeleteBranchDialog.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/GuiLvcDeleteBranchDialog.java
skinparam packageStyle rectangle

rectangle "GuiLvcDeleteBranchDialog.java" <<FileLevel>> as file_GuiLvcDeleteBranchDialog {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GuiLvcDeleteBranchDialog {
    component "GuiLvcDeleteBranchDialog.java::<b>createButtons()</b>" <<FunctionLevel>> as m_1
    component "GuiLvcDeleteBranchDialog.java::<b>deleteSelectedBranch()</b>" <<FunctionLevel>> as m_2
    component "GuiLvcDeleteBranchDialog.java::<b>drawPanelContents()</b>" <<FunctionLevel>> as m_3
    component "GuiLvcDeleteBranchDialog.java::<b>getDropdownAlignedButtonX()</b>" <<FunctionLevel>> as m_4
    component "GuiLvcDeleteBranchDialog.java::<b>initGui()</b>" <<FunctionLevel>> as m_5
  }
}

cloud "WidgetLvcBranchDropdown()" as ext_5
cloud "addButton()" as ext_1
cloud "addPopup()" as ext_4
cloud "deleteBranch()" as ext_2
cloud "show()" as ext_3

m_1 <--> m_4
m_1 --> ext_1
m_1 --> m_2
m_2 --> ext_2
m_2 --> ext_3
m_5 --> ext_4
m_5 --> ext_5
m_5 --> m_1
@enduml
```

PlantUML sources: [light theme](GuiLvcDeleteBranchDialog_decomposition_light.puml) · [dark theme](GuiLvcDeleteBranchDialog_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import java.util.List;
import javax.annotation.Nullable;
import me.arnavpmr.lvc.gui.widgets.WidgetLvcBranchDropdown;

import fi.dy.masa.malilib.gui.Message.MessageType;
import fi.dy.masa.malilib.gui.button.ButtonGeneric;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.util.StringUtils;
```

- `WidgetLvcBranchDropdown`  -  the searchable branch selector popup and its static `normalizeBranches` filter.
- malilib (`MessageType`, `ButtonGeneric`, `GuiContext`, `StringUtils`)  -  the success message level, the two buttons, the render context and translation of the title and labels.
- `List`, `javax.annotation.Nullable`  -  the immutable candidate list and the nullable dropdown/selection fields.

---

## 3. Class Declaration

```java
class GuiLvcDeleteBranchDialog extends GuiLvcPanelDialog
{
```

Package-private and non-final, extending the package's abstract panel dialog. The base class supplies the panel chrome, popup hosting and layout helpers; this subclass adds only the dropdown, one label and the delete/cancel pair. It is constructed exclusively by `GuiLvcProjectController.promptDeleteBranch()`.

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
| `DIALOG_WIDTH` | `int` | `244`; applied by `initGui` on every rebuild. |
| `DIALOG_HEIGHT` | `int` | `98`; fixed, because this dialog never grows. |
| `PADDING` | `int` | `10`; also forwarded to the base constructor as the panel padding. |
| `BUTTON_HEIGHT` | `int` | `20`; used for both buttons and for the bottom-anchored y calculation. |
| `BUTTON_GAP` | `int` | `4`; spacing between delete and cancel. |
| `BUTTON_TEXTURE_LEFT_INSET` | `int` | `2`; compensates for the button texture border when aligning with the dropdown. |
| `DROPDOWN_HEIGHT` | `int` | `20`; closed dropdown height. |
| `DROPDOWN_VISIBLE_ROWS` | `int` | `6`; rows shown by the open popup. |
| `controller` | `GuiLvcProjectController` | Final back-reference: supplies the parent screen through `controller.gui` and performs the delete. |
| `branches` | `List<String>` | `List.copyOf` result of `normalizeBranches`; immutable, assigned once. |
| `branchDropdown` | `WidgetLvcBranchDropdown` (`@Nullable`) | Popup widget created in `initGui`; null before the first init and replaced on each re-init. |
| `selectedBranch` | `String` (`@Nullable`) | Current pick; initialised to the first candidate, updated by the dropdown consumer, read by `deleteSelectedBranch`. |

---

## 5. Constructor

```java
GuiLvcDeleteBranchDialog(GuiLvcProjectController controller, List<String> branches)
```

Initialises the base class with `controller.gui` as parent, the title key `gitmatica.gui.title.lvc_project.delete_branch`, `DIALOG_WIDTH`, `DIALOG_HEIGHT` and `PADDING`. It then stores the controller, assigns `branches = WidgetLvcBranchDropdown.normalizeBranches(branches)` (nulls, blanks and duplicates removed, wrapped in an immutable list) and sets `selectedBranch` to `branches.get(0)` or `null` when the list is empty. There is no validation and no widget creation; a null `controller` fails immediately on the `controller.gui` dereference, and a null `branches` list fails inside `normalizeBranches`.

---

## 6. `initGui()`

```java
public void initGui()
```

Discards the previous widget set with `clearElements()`, re-applies the fixed size with `setWidthAndHeight(DIALOG_WIDTH, DIALOG_HEIGHT)`, centres the panel, and computes `dropdownX = dialogLeft + PADDING`, `dropdownY = dialogTop + 38`, `dropdownWidth = dialogWidth - PADDING * 2`. It then registers `WidgetLvcBranchDropdown` through `addPopup`, passing the normalised list, `selectedBranch`, `null` as the head branch and a consumer that assigns the selection, and finishes with `createButtons()`. The `null` head branch means the dropdown never renders a check mark or a detached-HEAD label in this dialog, since the controller has already removed the head from the candidates. A second `initGui` call simply rebuilds the same widgets and keeps the current selection.

---

## 7. `drawPanelContents()`

```java
protected void drawPanelContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

Draws `gitmatica.gui.label.lvc_project.delete_branch_select` with `drawStringWithShadow` at `dialogLeft + PADDING`, `dialogTop + 24` in `COLOR_WHITE`, leaving a 14-pixel gap before the dropdown at `dialogTop + 38`. The mouse position and `partialTicks` are accepted for the base-class hook but not read; the panel background and title are drawn by `GuiLvcPanelDialog` before this hook runs.

---

## 8. `createButtons()`

```java
private void createButtons()
```

Creates the two `ButtonGeneric`s. Delete uses the label `gitmatica.gui.button.lvc_project.branch_action_delete` and width `Math.max(72, getStringWidth(label) + 18)`; cancel uses `malilib.gui.button.cancel` and `Math.max(60, getStringWidth(label) + 18)`. Both share `y = dialogTop + dialogHeight - PADDING - BUTTON_HEIGHT`; `deleteX = getDropdownAlignedButtonX()` and `cancelX = deleteX + deleteWidth + BUTTON_GAP` keep the pair left-aligned under the dropdown instead of centred. The listeners are lambdas: delete calls `deleteSelectedBranch()`, cancel calls `closeGui(true)` and never reaches the controller.

---

## 9. `getDropdownAlignedButtonX()`

```java
private int getDropdownAlignedButtonX()
```

Returns `branchDropdown.getX() - BUTTON_TEXTURE_LEFT_INSET` when the dropdown exists, falling back to `dialogLeft + PADDING` otherwise. The inset accounts for the button texture's border so the two visible edges coincide; the fallback keeps the method total when called before `initGui` has run.

---

## 10. `deleteSelectedBranch()`

```java
private void deleteSelectedBranch()
```

Delegates to `controller.deleteBranch(selectedBranch)` and inspects the returned name. The controller performs every check and side effect: it refuses while `LvcTaskRegistry.hasActiveOperation()`, reports `gitmatica.error.lvc_project.delete_branch_required` for a null or blank name, runs `LvcGitBranchOps.deleteBranch`, then `refreshRepositoryState()`, `gui.refreshHistory()` and `gui.initGui()` so the project screen shows the new branch list. On a non-null result this method closes the dialog first (`closeGui(true)`) and only then shows `gitmatica.message.lvc_project.branch_deleted` at `SUCCESS` with the normalised deleted name, so the message is displayed on the project screen rather than on a closing dialog. On `null` it does nothing, because the controller has already emitted the error and leaving the dialog open lets the user retry with another branch.
