# GuiLvcRenameBranchDialog — Software Detailed Design

> **API Documentation:** [GuiLvcRenameBranchDialog.md](./GuiLvcRenameBranchDialog.md)  
> **Source File:** [GuiLvcRenameBranchDialog.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcRenameBranchDialog.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `initGui()`](#6-initgui)
- [7. `onMouseClicked()`](#7-onmouseclicked)
- [8. `onKeyTyped()`](#8-onkeytyped)
- [9. `onCharTyped()`](#9-onchartyped)
- [10. `drawPanelContents()`](#10-drawpanelcontents)
- [11. `drawPanelWidgets()`](#11-drawpanelwidgets)
- [12. `createButtons()`](#12-createbuttons)
- [13. `getDropdownAlignedButtonX()`](#13-getdropdownalignedbuttonx)
- [14. `renameSelectedBranch()`](#14-renameselectedbranch)
- [15. `getNewBranchName()`](#15-getnewbranchname)
- [16. `setNameFieldFocused()`](#16-setnamefieldfocused)
- [17. `getDialogHeight()`](#17-getdialogheight)
- [18. `getErrorTopY()`](#18-geterrortopy)
- [19. `showErrorSpace()`](#19-showerrorspace)


## Usage

`GuiLvcRenameBranchDialog` is opened by [`GuiLvcProjectController`](./GuiLvcProjectController.md) `promptRenameBranch()` after the branch action menu selects `RENAME`; it is constructed with the renameable branch list and the attached head branch (or `null`), then opened with `GuiBase.openGui` after `gui.blurBranchOverlayInputs()`. It lives only for one dialog session on the client thread: the constructor builds no widgets, `initGui` builds them (and may run again after the dialog grows), and the dialog closes itself before delegating the actual Git rename to the controller. It must not be re-opened while another LVC operation is active — the controller checks that before constructing it.

---

## 1. Overview

The dialog's responsibility is input collection and inline validation feedback, not Git. It inherits `GuiLvcPanelDialog`, which draws the centred outlined panel, hosts a single modal popup (`WidgetLvcPopupHost`) and exposes `dialogLeft` / `dialogTop` / `dialogWidth` / `dialogHeight`, `clearElements`, `addPopup`, `handlePopupClick`, `isPopupOpen`, `setWidthAndHeight`, `centerOnScreen`, `addButton`, `drawStringWithShadow` and `getStringWidth`.

The layout is absolute rather than flow-based: the dropdown sits at `dialogTop + 38`, the name field at `dialogTop + 81`, and the button row is pinned to the dialog bottom (`dialogTop + dialogHeight - PADDING - BUTTON_HEIGHT`). The one dynamic element is the error strip: `showErrorSpace` raises the dialog height by `ERROR_VERTICAL_SPACE` and re-runs `initGui`, and `getErrorTopY` centres the strip in the gap between the field and the buttons. Because `initGui` calls `clearElements`, the current field text is captured by `getNewBranchName()` at the top of `initGui` and written back afterwards, which is what makes the re-init non-destructive.

Data flow: dropdown selection → `selectedBranch`; `EditBox` text → `getNewBranchName()`; both go to `controller.validateRenameBranchInputs`; a message stays in `errorMessage`, `null` means the dialog closes and `controller.renameBranch` runs. Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcRenameBranchDialog.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/GuiLvcRenameBranchDialog.java
skinparam packageStyle rectangle

rectangle "GuiLvcRenameBranchDialog.java" <<FileLevel>> as file_GuiLvcRenameBranchDialog {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GuiLvcRenameBranchDialog {
    component "GuiLvcRenameBranchDialog.java::<b>createButtons()</b>" <<FunctionLevel>> as m_1
    component "GuiLvcRenameBranchDialog.java::<b>drawPanelContents()</b>" <<FunctionLevel>> as m_2
    component "GuiLvcRenameBranchDialog.java::<b>drawPanelWidgets()</b>" <<FunctionLevel>> as m_3
    component "GuiLvcRenameBranchDialog.java::<b>getDialogHeight()</b>" <<FunctionLevel>> as m_4
    component "GuiLvcRenameBranchDialog.java::<b>getDropdownAlignedButtonX()</b>" <<FunctionLevel>> as m_5
    component "GuiLvcRenameBranchDialog.java::<b>getErrorTopY()</b>" <<FunctionLevel>> as m_6
    component "GuiLvcRenameBranchDialog.java::<b>getNewBranchName()</b>" <<FunctionLevel>> as m_7
    component "GuiLvcRenameBranchDialog.java::<b>initGui()</b>" <<FunctionLevel>> as m_8
    component "GuiLvcRenameBranchDialog.java::<b>onCharTyped()</b>" <<FunctionLevel>> as m_9
    component "GuiLvcRenameBranchDialog.java::<b>onKeyTyped()</b>" <<FunctionLevel>> as m_10
    component "GuiLvcRenameBranchDialog.java::<b>onMouseClicked()</b>" <<FunctionLevel>> as m_11
    component "GuiLvcRenameBranchDialog.java::<b>renameSelectedBranch()</b>" <<FunctionLevel>> as m_12
    component "GuiLvcRenameBranchDialog.java::<b>setNameFieldFocused()</b>" <<FunctionLevel>> as m_13
    component "GuiLvcRenameBranchDialog.java::<b>showErrorSpace()</b>" <<FunctionLevel>> as m_14
  }
}

cloud "WidgetLvcBranchDropdown()" as ext_6
cloud "addButton()" as ext_1
cloud "addPopup()" as ext_5
cloud "getHeight()" as ext_3
cloud "getValue()" as ext_4
cloud "getWidth()" as ext_2
cloud "handlePopupClick()" as ext_10
cloud "isMouseOver()" as ext_11
cloud "isPopupOpen()" as ext_8
cloud "key()" as ext_9
cloud "renameBranch()" as ext_13
cloud "setValue()" as ext_7
cloud "validateRenameBranchInputs()" as ext_12

m_1 <--> m_5
m_1 --> ext_1
m_1 --> m_12
m_3 <--> m_6
m_3 --> ext_2
m_6 --> ext_3
m_7 --> ext_4
m_8 <--> m_7
m_8 <--> m_4
m_8 --> ext_5
m_8 --> ext_6
m_8 --> ext_7
m_8 --> m_1
m_9 --> ext_8
m_9 <--> m_9
m_10 --> ext_8
m_10 <--> m_10
m_10 --> ext_9
m_10 --> m_12
m_11 --> ext_10
m_11 --> ext_11
m_11 --> m_13
m_11 <--> m_11
m_12 <--> m_7
m_12 --> ext_12
m_12 --> m_14
m_12 --> m_13
m_12 --> ext_13
m_14 --> m_8
@enduml
```

PlantUML sources: [light theme](GuiLvcRenameBranchDialog_decomposition_light.puml) · [dark theme](GuiLvcRenameBranchDialog_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import java.util.List;
import javax.annotation.Nullable;
import net.minecraft.client.gui.components.EditBox;
import net.minecraft.client.input.CharacterEvent;
import net.minecraft.client.input.KeyEvent;
import net.minecraft.client.input.MouseButtonEvent;
import net.minecraft.network.chat.CommonComponents;
import me.arnavpmr.lvc.gui.widgets.WidgetLvcBranchDropdown;
import fi.dy.masa.malilib.gui.button.ButtonGeneric;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.render.RenderUtils;
import fi.dy.masa.malilib.util.KeyCodes;
import fi.dy.masa.malilib.util.StringUtils;
```

- Minecraft GUI primitives (`EditBox`, `CharacterEvent`, `KeyEvent`, `MouseButtonEvent`, `CommonComponents`)  -  the text input, its raw input events and the empty narration component.
- `WidgetLvcBranchDropdown`  -  the searchable branch selector and its `normalizeBranches` helper.
- malilib GUI (`ButtonGeneric`, `GuiContext`, `RenderUtils`, `KeyCodes`, `StringUtils`)  -  buttons, render context, outlined-box drawing, key constants and translation.
- `List`, `javax.annotation.Nullable`  -  immutable branch list and nullable field contracts.

---

## 3. Class Declaration

```java
class GuiLvcRenameBranchDialog extends GuiLvcPanelDialog
{
```

Package-private and not `final`, extending the package's abstract `GuiLvcPanelDialog`. The base class supplies the panel chrome, the popup host and the layout helpers; this subclass only contributes the branch dropdown, the name field, the error strip and the rename/cancel buttons. It is instantiated only by `GuiLvcProjectController.promptRenameBranch()`.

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
private static final int TEXT_FIELD_HEIGHT;
private static final int ERROR_VERTICAL_SPACE;
private static final int ERROR_BOX_HEIGHT;
private static final int ERROR_HORIZONTAL_INSET;
private final GuiLvcProjectController controller;
private final List<String> branches;
@Nullable private final String headBranch;
@Nullable private WidgetLvcBranchDropdown branchDropdown;
@Nullable private EditBox nameField;
@Nullable private String selectedBranch;
@Nullable private String errorMessage;
private boolean errorSpaceVisible;
```

| Field | Type | Description |
|-------|------|-------------|
| `DIALOG_WIDTH` | `int` | `260`; fixed panel width. |
| `DIALOG_HEIGHT` | `int` | `142`; base height before the error strip is added. |
| `PADDING` | `int` | `10`; inner margin, also passed to the base-class constructor. |
| `BUTTON_HEIGHT` | `int` | `20`; button row height. |
| `BUTTON_GAP` | `int` | `4`; gap between rename and cancel. |
| `BUTTON_TEXTURE_LEFT_INSET` | `int` | `1`; aligns the rename button's texture with the dropdown border. |
| `DROPDOWN_HEIGHT` | `int` | `20`; closed dropdown height. |
| `DROPDOWN_VISIBLE_ROWS` | `int` | `6`; rows visible in the open popup. |
| `TEXT_FIELD_HEIGHT` | `int` | `20`; name field height. |
| `ERROR_VERTICAL_SPACE` | `int` | `14`; height added once the error strip appears. |
| `ERROR_BOX_HEIGHT` | `int` | `12`; error strip height. |
| `ERROR_HORIZONTAL_INSET` | `int` | `1`; horizontal inset of the strip inside the field width. |
| `controller` | `GuiLvcProjectController` | Final back-reference; used for `validateRenameBranchInputs`, `renameBranch` and via `controller.gui` as the parent screen. |
| `branches` | `List<String>` | Normalised, immutable candidate list assigned in the constructor; never reassigned, so `initGui` can rebuild the dropdown from it. |
| `headBranch` | `String` (`@Nullable`) | Attached branch forwarded to the dropdown for its check-mark row; final. |
| `branchDropdown` | `WidgetLvcBranchDropdown` (`@Nullable`) | Popup widget created in `initGui`; `null` before the first init and replaced on every re-init. |
| `nameField` | `EditBox` (`@Nullable`) | Target-name input created in `initGui`; `null` before the first init. |
| `selectedBranch` | `String` (`@Nullable`) | Source branch; seeded from the first candidate, updated by the dropdown consumer, read by `renameSelectedBranch`. |
| `errorMessage` | `String` (`@Nullable`) | Latest validation message; set by a failed rename attempt and cleared on success. |
| `errorSpaceVisible` | `boolean` | One-way latch: once `true`, the dialog keeps the extra error height for the rest of its life. |

---

## 5. Constructor

```java
GuiLvcRenameBranchDialog(GuiLvcProjectController controller, List<String> branches, @Nullable String headBranch)
```

Initialises the base class first with `controller.gui` as the parent screen, the `gitmatica.gui.title.lvc_project.rename_branch` title key, `DIALOG_WIDTH`/`DIALOG_HEIGHT` and `PADDING`, then stores the controller, assigns `branches = WidgetLvcBranchDropdown.normalizeBranches(branches)` (a `List.copyOf` of the non-null, non-blank, de-duplicated names), stores `headBranch`, and seeds `selectedBranch` with `branches.get(0)` or `null` for an empty list. No validation is performed and no widgets are created; a `null` `controller` fails immediately on the `controller.gui` dereference.

---

## 6. `initGui()`

```java
public void initGui()
```

Captures the current text first (`getNewBranchName()`), then `clearElements()` removes the previously registered widgets, `setWidthAndHeight(DIALOG_WIDTH, getDialogHeight())` applies the possibly grown height, and `centerOnScreen()` repositions the panel. It computes `fieldX = dialogLeft + PADDING`, `fieldWidth = dialogWidth - PADDING * 2` and `dropdownY = dialogTop + 38`, registers `WidgetLvcBranchDropdown` through `addPopup` (so it becomes the base class's modal popup) with a consumer that writes `selectedBranch`, and creates the `EditBox` at `dialogTop + 81` with `setMaxLength(128)`, editable colour `0xFFFFFFFF`, uneditable colour `0xFFAAAAAA`, the captured text and focus. `createButtons()` runs last so the buttons use the final `dialogHeight`.

---

## 7. `onMouseClicked()`

```java
public boolean onMouseClicked(MouseButtonEvent click, boolean doubleClick)
```

Click precedence: `handlePopupClick(click, doubleClick)` consumes the click when the popup is open; a click inside `branchDropdown` unfocuses the name field and is delegated to `super.onMouseClicked` so the base class can open/close the popup; a click inside `nameField` is forwarded to `nameField.mouseClicked`, focuses the field and returns `true`; every other click unfocuses the field and goes to `super`. The `(int) click.x()` / `(int) click.y()` casts happen before the hit tests, matching the `isMouseOver(int, int)` signatures.

---

## 8. `onKeyTyped()`

```java
public boolean onKeyTyped(KeyEvent input)
```

When the popup is open, `super.onKeyTyped` gets the first chance so the dropdown can handle navigation and search; if it consumes the key the method returns. `KEY_ENTER` and `KEY_KP_ENTER` then trigger `renameSelectedBranch()` and are always consumed. If the name field is focused and the key is not `KEY_ESCAPE`, the key is delegated to `nameField.keyPressed(input)`; `ESCAPE` deliberately falls through to `super` so the dialog can close rather than being swallowed by the text field.

---

## 9. `onCharTyped()`

```java
public boolean onCharTyped(CharacterEvent input)
```

Delegates to `super.onCharTyped` while the popup is open (the searchable dropdown needs characters), then, when no popup handled it and the name field is focused, forwards the character to `nameField.charTyped(input)`. Everything else goes to `super.onCharTyped`.

---

## 10. `drawPanelContents()`

```java
protected void drawPanelContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

Draws the static label column with `drawStringWithShadow` in `COLOR_WHITE`: `gitmatica.gui.label.lvc_project.rename_branch_select` at `dialogLeft + PADDING`, `dialogTop + 24` (above the dropdown at 38) and `gitmatica.gui.label.lvc_project.rename_branch_new_name` at `dialogLeft + PADDING`, `dialogTop + 67` (above the field at 81). The mouse and partial-tick parameters are accepted for the base-class contract but unused.

---

## 11. `drawPanelWidgets()`

```java
protected void drawPanelWidgets(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

Renders the name field through `nameField.extractRenderState(ctx.getGuiGraphics(), mouseX, mouseY, partialTicks)` — the `EditBox` is never added to the screen's widget list, so the panel has to draw it explicitly. When `errorMessage` and `nameField` are both non-null it then draws the error strip: `getErrorTopY()` for the y, `nameField.getX() + ERROR_HORIZONTAL_INSET` for the x, `nameField.getWidth() - ERROR_HORIZONTAL_INSET * 2` for the width, `ERROR_BOX_HEIGHT` height, background `0x80300000` and border `0xFFFF5555` via `RenderUtils.drawOutlinedBox`, with the text inset 4 pixels horizontally and 2 vertically.

---

## 12. `createButtons()`

```java
private void createButtons()
```

Adds two `ButtonGeneric`s to the base class: rename (label `gitmatica.gui.button.lvc_project.branch_action_rename`, width `max(72, textWidth + 18)`) and cancel (label `malilib.gui.button.cancel`, width `max(60, textWidth + 18)`). Both sit at `dialogTop + dialogHeight - PADDING - BUTTON_HEIGHT`; the rename button uses `getDropdownAlignedButtonX()` and the cancel button is placed at `renameX + renameWidth + BUTTON_GAP`, so the pair is left-aligned under the dropdown rather than centred. Rename invokes `renameSelectedBranch()`, cancel invokes `closeGui(true)` with no controller call.

---

## 13. `getDropdownAlignedButtonX()`

```java
private int getDropdownAlignedButtonX()
```

Returns `branchDropdown.getX() - BUTTON_TEXTURE_LEFT_INSET`, compensating for the button widget's textured border so the visible button edge lines up with the dropdown edge. If the dropdown has not been created yet it returns `dialogLeft + PADDING` instead of failing.

---

## 14. `renameSelectedBranch()`

```java
private void renameSelectedBranch()
```

Shared action of the rename button and both enter keys. It reads `getNewBranchName()` and calls `controller.validateRenameBranchInputs(selectedBranch, newBranchName)`, which returns `null` for valid input or a translated message for a missing source branch, a blank target, an unchanged name or a name rejected by `LvcGitBranchOps.validateNewBranchName`. A non-blank message is stored in `errorMessage`, `showErrorSpace()` grows and re-lays out the dialog, and focus returns to the name field so the user can correct it. On success the message is cleared, `closeGui(true)` closes the dialog (so controller messages land on the project screen) and `controller.renameBranch(selectedBranch, newBranchName)` performs the Git rename and its own success/failure messaging.

---

## 15. `getNewBranchName()`

```java
private String getNewBranchName()
```

Returns `nameField.getValue()`, or `""` when the field is still `null`. It is the only read path for the target name, used both to preserve text across `initGui` re-entry and to feed validation.

---

## 16. `setNameFieldFocused()`

```java
private void setNameFieldFocused(boolean focused)
```

Null-safe setter for the name field's focus flag; it exists so the click routing and the validation failure path do not each repeat the null check. Called with `false` when the dropdown is clicked and with `true` after a failed rename attempt.

---

## 17. `getDialogHeight()`

```java
private int getDialogHeight()
```

Returns `DIALOG_HEIGHT + (errorSpaceVisible ? ERROR_VERTICAL_SPACE : 0)`, i.e. `142` normally and `156` once the error strip has been requested. `initGui` uses it for both `setWidthAndHeight` and the button-row y calculation, which is why the buttons stay pinned to the bottom after the growth.

---

## 18. `getErrorTopY()`

```java
private int getErrorTopY()
```

Without a name field it returns `dialogTop + DIALOG_HEIGHT - PADDING - BUTTON_HEIGHT - ERROR_BOX_HEIGHT`. Otherwise it computes `nameBottom = nameField.getY() + nameField.getHeight()`, `buttonY = dialogTop + dialogHeight - PADDING - BUTTON_HEIGHT`, and `availableSpace = max(0, buttonY - nameBottom - ERROR_BOX_HEIGHT)`, returning `nameBottom + availableSpace / 2`. The `max(0, ...)` prevents a negative offset when the dialog is too short, and the division centres the 12-pixel strip in whatever gap the grown height produced.

---

## 19. `showErrorSpace()`

```java
private void showErrorSpace()
```

One-way latch that makes room for the error strip: it returns immediately if `errorSpaceVisible` is already set, otherwise sets it and calls `initGui()` to rebuild the widgets at `getDialogHeight()`. Because `initGui` calls `clearElements()` and re-centres, the dialog visibly grows and shifts; the typed name survives only because `initGui` captures it first. `renameSelectedBranch` calls this and then touches `nameField` for focus, which is valid because the re-init has already recreated it.
