# GuiLvcDeleteBranchDialog

> **Software Detailed Documentation:** [GuiLvcDeleteBranchDialog_SDD.md](./GuiLvcDeleteBranchDialog_SDD.md)  
> **Source File:** [GuiLvcDeleteBranchDialog.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcDeleteBranchDialog.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [GuiLvcDeleteBranchDialog (Constructor)](#guilvcdeletebranchdialog-constructor)
- [initGui](#initgui)
- [drawPanelContents](#drawpanelcontents)
- [createButtons](#createbuttons)
- [getDropdownAlignedButtonX](#getdropdownalignedbuttonx)
- [deleteSelectedBranch](#deleteselectedbranch)
- [See Also](#see-also)


## Usage

`GuiLvcDeleteBranchDialog` is the small panel dialog that deletes one local branch of the open project's Git repository. [`GuiLvcProjectController`](./GuiLvcProjectController.md) constructs it from `promptDeleteBranch()` with the branch names that are legal delete candidates and opens it through `GuiBase.openGui`, so the dialog itself performs no filtering and no Git work: it only collects the branch chosen in a [`WidgetLvcBranchDropdown`](./widgets/WidgetLvcBranchDropdown.md), then calls `controller.deleteBranch(selectedBranch)` when the delete button is pressed. The controller is required to be non-null (its `gui` becomes the dialog parent) and must be on the client thread, as are all GUI calls made here.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcDeleteBranchDialog.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `DIALOG_WIDTH` (`int`)  -  `244`; fixed dialog width applied on every `initGui`.
- `DIALOG_HEIGHT` (`int`)  -  `98`; fixed dialog height; the dialog has no dynamic growth path.
- `PADDING` (`int`)  -  `10`; inner margin for the label, the dropdown and the button row, and the padding handed to `GuiLvcPanelDialog`.
- `BUTTON_HEIGHT` (`int`)  -  `20`; height of the delete and cancel buttons.
- `BUTTON_GAP` (`int`)  -  `4`; horizontal gap between the delete and cancel buttons.
- `BUTTON_TEXTURE_LEFT_INSET` (`int`)  -  `2`; offset subtracted so the delete button's textured left edge lines up with the dropdown border.
- `DROPDOWN_HEIGHT` (`int`)  -  `20`; closed height of the branch dropdown.
- `DROPDOWN_VISIBLE_ROWS` (`int`)  -  `6`; branch rows the open popup shows before it scrolls.
- `controller` (`GuiLvcProjectController`)  -  Final back-reference used for the parent screen in the constructor and for `deleteBranch`; assigned once.
- `branches` (`List<String>`)  -  Immutable, normalised copy of the candidate names (nulls, blanks and duplicates removed by `WidgetLvcBranchDropdown.normalizeBranches`); never reassigned.
- `branchDropdown` (`@Nullable WidgetLvcBranchDropdown`)  -  Branch selector created in `initGui` through `addPopup`; `null` before the first init and replaced on every re-init.
- `selectedBranch` (`@Nullable String`)  -  Branch currently chosen; seeded with the first candidate in the constructor and updated by the dropdown's selection consumer; `null` when the candidate list is empty.

---

## GuiLvcDeleteBranchDialog (Constructor)

### Signature
```java
GuiLvcDeleteBranchDialog(GuiLvcProjectController controller, List<String> branches)
```

### Description
Calls `super(controller.gui, "gitmatica.gui.title.lvc_project.delete_branch", DIALOG_WIDTH, DIALOG_HEIGHT, PADDING)` so the project screen is registered as the parent and the translated title and initial size are set, stores the controller, normalises the branch list with `WidgetLvcBranchDropdown.normalizeBranches`, and seeds `selectedBranch` with the first normalised name or `null` for an empty list. No widgets are created here; the GUI framework calls `initGui` after the dialog is opened.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `controller` | [`GuiLvcProjectController`](./GuiLvcProjectController.md) | Open project controller; must be non-null because its `gui` becomes the parent screen. |
| `branches` | `List<String>` | Candidate branch names; null entries, blanks and duplicates are dropped, and an empty result leaves nothing to delete. |

### Returns
`GuiLvcDeleteBranchDialog` instance.

---

## initGui

### Signature
```java
public void initGui()
```

### Description
Rebuilds the panel from the fields: `clearElements`, `setWidthAndHeight(DIALOG_WIDTH, DIALOG_HEIGHT)`, `centerOnScreen`, then registers a `WidgetLvcBranchDropdown` through `addPopup` at `dialogLeft + PADDING`, `dialogTop + 38`, width `dialogWidth - PADDING * 2`, height `DROPDOWN_HEIGHT` and `DROPDOWN_VISIBLE_ROWS` visible rows. The dropdown receives the normalised list, the current `selectedBranch`, a `null` head branch (so no row is marked as HEAD and no detached-HEAD label is shown) and a consumer that stores the picked name in `selectedBranch`. `createButtons()` runs last so the buttons use the final size.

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
Draws the single label `gitmatica.gui.label.lvc_project.delete_branch_select` with `drawStringWithShadow` in `COLOR_WHITE` at `dialogLeft + PADDING`, `dialogTop + 24`, i.e. directly above the dropdown. The mouse coordinates and frame interpolation are part of the `GuiLvcPanelDialog` contract and are unused.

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
Adds the delete and cancel buttons to the base panel. Labels are `gitmatica.gui.button.lvc_project.branch_action_delete` and `malilib.gui.button.cancel`; widths are `Math.max(72, textWidth + 18)` and `Math.max(60, textWidth + 18)`, measured with `getStringWidth`. Both sit at `dialogTop + dialogHeight - PADDING - BUTTON_HEIGHT`; the delete button starts at `getDropdownAlignedButtonX()` and cancel is placed at `deleteX + deleteWidth + BUTTON_GAP`, which left-aligns the pair under the dropdown. Delete calls `deleteSelectedBranch()`; cancel calls `closeGui(true)` without contacting the controller.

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
Returns `branchDropdown.getX() - BUTTON_TEXTURE_LEFT_INSET` so the button texture's visible left edge lines up with the dropdown's border. If the dropdown has not been created (or `initGui` has not run yet) it falls back to `dialogLeft + PADDING` instead of dereferencing null.

### Parameters
None.

### Returns
The x coordinate used for the delete button.

---

## deleteSelectedBranch

### Signature
```java
private void deleteSelectedBranch()
```

### Description
Calls `controller.deleteBranch(this.selectedBranch)`, which re-checks that no operation is running, rejects a null or blank branch with `gitmatica.error.lvc_project.delete_branch_required`, and otherwise performs `LvcGitBranchOps.deleteBranch` plus the repository refresh. A non-null returned name means success: the dialog closes with `closeGui(true)` and the success message `gitmatica.message.lvc_project.branch_deleted` is shown with the returned name. A `null` result means the controller already reported the failure, and the dialog stays open so the user can pick another branch.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [GuiLvcDeleteBranchDialog_SDD.md](./GuiLvcDeleteBranchDialog_SDD.md)
