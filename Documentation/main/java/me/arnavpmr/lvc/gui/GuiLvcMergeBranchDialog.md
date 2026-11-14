# GuiLvcMergeBranchDialog

> **Software Detailed Documentation:** [GuiLvcMergeBranchDialog_SDD.md](./GuiLvcMergeBranchDialog_SDD.md)  
> **Source File:** [GuiLvcMergeBranchDialog.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcMergeBranchDialog.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [GuiLvcMergeBranchDialog (Constructor)](#guilvcmergebranchdialog-constructor)
- [initGui](#initgui)
- [drawPanelContents](#drawpanelcontents)
- [createButtons](#createbuttons)
- [getDropdownAlignedButtonX](#getdropdownalignedbuttonx)
- [mergeSelectedBranch](#mergeselectedbranch)
- [See Also](#see-also)


## Usage

`GuiLvcMergeBranchDialog` is the panel dialog that chooses which local branch to merge into the current checkout. [`GuiLvcProjectController`](./GuiLvcProjectController.md) constructs it from `promptMergeBranch()`  -  only after rejecting an active operation, a detached HEAD and an empty candidate list  -  and opens it through `GuiBase.openGui`; the dialog presents the candidates in a [`WidgetLvcBranchDropdown`](./widgets/WidgetLvcBranchDropdown.md) and, on merge, delegates to `controller.mergeBranch(selectedBranch)`. It performs no Git work and shows no messages of its own; all validation, workflow start and failure reporting live in the controller and in `LvcMergeWorkflow`. It must be constructed with a non-null controller and is used only on the client thread.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcMergeBranchDialog.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `DIALOG_WIDTH` (`int`)  -  `244`; fixed dialog width applied on every `initGui`.
- `DIALOG_HEIGHT` (`int`)  -  `98`; fixed dialog height; the dialog never grows.
- `PADDING` (`int`)  -  `10`; inner margin for the label, dropdown and button row, and the padding handed to `GuiLvcPanelDialog`.
- `BUTTON_HEIGHT` (`int`)  -  `20`; height of the merge and cancel buttons.
- `BUTTON_GAP` (`int`)  -  `4`; horizontal gap between the two buttons.
- `BUTTON_TEXTURE_LEFT_INSET` (`int`)  -  `2`; offset subtracted so the merge button texture aligns with the dropdown border.
- `DROPDOWN_HEIGHT` (`int`)  -  `20`; closed height of the branch dropdown.
- `DROPDOWN_VISIBLE_ROWS` (`int`)  -  `6`; rows the open popup shows before scrolling.
- `controller` (`GuiLvcProjectController`)  -  Final back-reference used for the parent screen in the constructor and for `mergeBranch`; assigned once.
- `branches` (`List<String>`)  -  Immutable, normalised candidate list (`normalizeBranches` drops nulls, blanks and duplicates); never reassigned.
- `branchDropdown` (`@Nullable WidgetLvcBranchDropdown`)  -  Selector created in `initGui` through `addPopup`; `null` before the first init and replaced on every re-init.
- `selectedBranch` (`@Nullable String`)  -  Branch to merge; seeded with the first candidate and updated by the dropdown consumer; `null` when the list is empty.

---

## GuiLvcMergeBranchDialog (Constructor)

### Signature
```java
GuiLvcMergeBranchDialog(GuiLvcProjectController controller, List<String> branches)
```

### Description
Calls `super(controller.gui, "gitmatica.gui.title.lvc_project.merge_branch", DIALOG_WIDTH, DIALOG_HEIGHT, PADDING)` to register the project screen as parent and set the translated title and size, stores the controller, normalises the branch list with `WidgetLvcBranchDropdown.normalizeBranches`, and seeds `selectedBranch` with the first normalised name or `null` for an empty list. No widgets are created until the GUI framework calls `initGui`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Open project controller; must be non-null because its `gui` becomes the parent screen. |
| `branches` | `List<String>` | Merge-source candidates; nulls, blanks and duplicates are dropped, and an empty result leaves `selectedBranch` null. |

### Returns
`GuiLvcMergeBranchDialog` instance.

---

## initGui

### Signature
```java
public void initGui()
```

### Description
Rebuilds the panel: `clearElements`, `setWidthAndHeight(DIALOG_WIDTH, DIALOG_HEIGHT)`, `centerOnScreen`, then a `WidgetLvcBranchDropdown` registered through `addPopup` at `dialogLeft + PADDING`, `dialogTop + 38`, width `dialogWidth - PADDING * 2`, height `DROPDOWN_HEIGHT`, `DROPDOWN_VISIBLE_ROWS` visible rows. The dropdown gets the normalised list, the current selection, a `null` head branch (so HEAD is not marked and no detached-HEAD label appears) and a consumer that stores the pick in `selectedBranch`. `createButtons()` runs last.

### Parameters
None.

### Returns
`void`

---

## drawPanelContents

### Signature
```java
protected void drawPanelContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

### Description
Draws `gitmatica.gui.label.lvc_project.merge_branch_select` with `drawStringWithShadow` in `COLOR_WHITE` at `dialogLeft + PADDING`, `dialogTop + 24`, directly above the dropdown. The mouse coordinates and `partialTicks` are unused.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context passed to `drawStringWithShadow`. |
| `mouseX` | `int` | Cursor x; unused. |
| `mouseY` | `int` | Cursor y; unused. |
| `partialTicks` | `float` | Frame interpolation factor; unused. |

### Returns
`void`

---

## createButtons

### Signature
```java
private void createButtons()
```

### Description
Adds the merge and cancel buttons. Labels are `gitmatica.gui.button.lvc_project.branch_action_merge` and `malilib.gui.button.cancel`; widths are `Math.max(72, textWidth + 18)` and `Math.max(60, textWidth + 18)`. Both are placed at `dialogTop + dialogHeight - PADDING - BUTTON_HEIGHT`; merge starts at `getDropdownAlignedButtonX()` and cancel at `mergeX + mergeWidth + BUTTON_GAP`. Merge calls `mergeSelectedBranch()`; cancel calls `closeGui(true)`.

### Parameters
None.

### Returns
`void`

---

## getDropdownAlignedButtonX

### Signature
```java
private int getDropdownAlignedButtonX()
```

### Description
Returns `branchDropdown.getX() - BUTTON_TEXTURE_LEFT_INSET` so the merge button's textured edge aligns with the dropdown border, falling back to `dialogLeft + PADDING` when the dropdown has not been created.

### Parameters
None.

### Returns
The x coordinate used for the merge button.

---

## mergeSelectedBranch

### Signature
```java
private void mergeSelectedBranch()
```

### Description
Calls `controller.mergeBranch(this.selectedBranch)` and closes the dialog with `closeGui(true)` only when it returns `true`. The controller returns `false`  -  and shows `gitmatica.error.lvc_project.merge_branch_required`  -  only for a null or blank branch name, so an empty candidate list keeps the dialog open. For a valid name it hands off to `LvcMergeWorkflow.mergeBranch(controller, name)` and returns `true` immediately; the workflow may still abort later (another operation running, unsaved changes, conflicts) and report that through messages on the project screen, which is why the dialog can close before the merge completes.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [GuiLvcMergeBranchDialog_SDD.md](./GuiLvcMergeBranchDialog_SDD.md)
