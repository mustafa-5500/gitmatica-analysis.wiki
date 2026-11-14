# WidgetLvcBranchDropdown — Software Detailed Design

> **API Documentation:** [WidgetLvcBranchDropdown.md](./WidgetLvcBranchDropdown.md)  
> **Source File:** [WidgetLvcBranchDropdown.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcBranchDropdown.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `setBranches()`](#6-setbranches)
- [7. `normalizeBranches()`](#7-normalizebranches)
- [8. `setSelectedBranch()`](#8-setselectedbranch)
- [9. `setHeadBranch()`](#9-setheadbranch)
- [10. `setDetachedHead()`](#10-setdetachedhead)
- [11. `isValidItem()`](#11-isvaliditem)
- [12. `itemLabel()`](#12-itemlabel)
- [13. `emptyListText()`](#13-emptylisttext)
- [14. `noSelectionText()`](#14-noselectiontext)
- [15. `closedLabel()`](#15-closedlabel)
- [16. `renderClosedIcon()`](#16-renderclosedicon)
- [17. `renderRowIcon()`](#17-renderrowicon)
- [18. `closedTooltipLines()`](#18-closedtooltiplines)
- [19. `iconSize()`](#19-iconsize)
- [20. `isHeadBranch()`](#20-isheadbranch)


## Usage

`WidgetLvcBranchControls` owns one dropdown for the branch toolbar, and `GuiLvcMergeBranchDialog`, `GuiLvcRenameBranchDialog` and `GuiLvcDeleteBranchDialog` each own one for their branch picker. Every owner wraps it in a `WidgetLvcPopupHost` (directly or through `GuiLvcPanelDialog.addPopup`), because the expanded list is painted by `renderPopup` after the rest of the screen and needs the host to receive modal input. The widget is a pure client-side control: branch names arrive as plain strings from the caller, the selection consumer forwards the user's pick, and no JGit access happens here.

---

## 1. Overview

This subclass fills in the branch-specific parts of the generic searchable dropdown: it accepts only non-blank names, displays them verbatim, marks the branch that HEAD points at with a check icon, and can present a detached HEAD by showing the commit id together with a detached icon. The base class owns filtering, scrolling, hit testing and painting; this class only supplies the abstract hooks plus a few small state setters.

The invariants are deliberately loose: `selectedBranch` is not required to exist in the item list, `headBranch` may be `null`, and a detached commit id is used only when `detachedHead` is true and the id is non-blank. That makes every combination of repository states (normal, detached at a commit, empty branch list) renderable without throwing.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcBranchDropdown.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcBranchDropdown.java
skinparam packageStyle rectangle

rectangle "WidgetLvcBranchDropdown.java" <<FileLevel>> as file_WidgetLvcBranchDropdown {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_WidgetLvcBranchDropdown {
    component "WidgetLvcBranchDropdown.java::<b>WidgetLvcBranchDropdown()</b>" <<FunctionLevel>> as m_1
    component "WidgetLvcBranchDropdown.java::<b>closedLabel()</b>" <<FunctionLevel>> as m_2
    component "WidgetLvcBranchDropdown.java::<b>closedTooltipLines()</b>" <<FunctionLevel>> as m_3
    component "WidgetLvcBranchDropdown.java::<b>emptyListText()</b>" <<FunctionLevel>> as m_4
    component "WidgetLvcBranchDropdown.java::<b>iconSize()</b>" <<FunctionLevel>> as m_5
    component "WidgetLvcBranchDropdown.java::<b>isHeadBranch()</b>" <<FunctionLevel>> as m_6
    component "WidgetLvcBranchDropdown.java::<b>isValidItem()</b>" <<FunctionLevel>> as m_7
    component "WidgetLvcBranchDropdown.java::<b>itemLabel()</b>" <<FunctionLevel>> as m_8
    component "WidgetLvcBranchDropdown.java::<b>noSelectionText()</b>" <<FunctionLevel>> as m_9
    component "WidgetLvcBranchDropdown.java::<b>normalizeBranches()</b>" <<FunctionLevel>> as m_10
    component "WidgetLvcBranchDropdown.java::<b>renderClosedIcon()</b>" <<FunctionLevel>> as m_11
    component "WidgetLvcBranchDropdown.java::<b>renderRowIcon()</b>" <<FunctionLevel>> as m_12
    component "WidgetLvcBranchDropdown.java::<b>setBranches()</b>" <<FunctionLevel>> as m_13
    component "WidgetLvcBranchDropdown.java::<b>setDetachedHead()</b>" <<FunctionLevel>> as m_14
    component "WidgetLvcBranchDropdown.java::<b>setHeadBranch()</b>" <<FunctionLevel>> as m_15
    component "WidgetLvcBranchDropdown.java::<b>setSelectedBranch()</b>" <<FunctionLevel>> as m_16
  }
}

cloud "contains()" as ext_2
cloud "of()" as ext_1
cloud "renderScaledAt()" as ext_3
cloud "setItems()" as ext_4
cloud "setSelectedItem()" as ext_5

m_1 --> m_15
m_2 <--> m_2
m_3 --> ext_1
m_10 --> ext_2
m_11 --> ext_3
m_12 <--> m_6
m_12 --> ext_3
m_13 --> ext_4
m_16 --> ext_5
@enduml
```

PlantUML sources: [light theme](WidgetLvcBranchDropdown_decomposition_light.puml) · [dark theme](WidgetLvcBranchDropdown_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui.widgets;
```

```java
import java.util.ArrayList;
import java.util.List;
import java.util.function.Consumer;
import javax.annotation.Nullable;

import me.arnavpmr.lvc.gui.GitmaticaIcons;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.util.StringUtils;
```

- `ArrayList` / `List`  -  `normalizeBranches` accumulator and the tooltip-line return type.
- `Consumer`  -  selection callback type inherited from the base constructor.
- `javax.annotation.Nullable`  -  documents the nullable branch and detached-commit fields and parameters.
- [`GitmaticaIcons`](../GitmaticaIcons.md)  -  `BRANCH`, `CHECK` and `DETACHED_HEAD` icons.
- `GuiContext`  -  render context for the two icon hooks.
- `StringUtils`  -  translation of the closed-state tooltip lines.

---

## 3. Class Declaration

```java
public class WidgetLvcBranchDropdown extends WidgetLvcSearchableListDropdown<String>
{
```

A concrete, non-final dropdown specialised to `String` items. It inherits the whole open/closed interaction model from [`WidgetLvcSearchableListDropdown`](WidgetLvcSearchableListDropdown.md) and overrides only the label, empty/no-selection text, closed label, icons, tooltip lines and icon size hooks.

---

## 4. Instance Fields

```java
private static final int BRANCH_ICON_SIZE;
private static final String OPTIONS_TOOLTIP_KEY;
private static final String SOFT_LOAD_TOOLTIP_KEY;
@Nullable private String headBranch;
@Nullable private String detachedCommitId;
private boolean detachedHead;
```

| Field | Type | Description |
|-------|------|-------------|
| `BRANCH_ICON_SIZE` | `int` | `14`; side length used for every branch icon. |
| `OPTIONS_TOOLTIP_KEY` | `String` | `"gitmatica.gui.label.lvc_project.branch_dropdown_options_hint"`. |
| `SOFT_LOAD_TOOLTIP_KEY` | `String` | `"gitmatica.gui.label.lvc_project.branch_dropdown_soft_load_hint"`. |
| `headBranch` | `@Nullable String` | Branch HEAD points at; `null` when detached or unknown. |
| `detachedCommitId` | `@Nullable String` | Commit id displayed while detached; may be `null` or blank. |
| `detachedHead` | `boolean` | Whether the repository is in detached-HEAD state. |

---

## 5. Constructor

```java
public WidgetLvcBranchDropdown(int x, int y, int width, int height, int maxVisibleRows,
                               List<String> branches, @Nullable String selectedBranch, @Nullable String headBranch,
                               Consumer<String> selectionConsumer)
```

Calls `super(x, y, width, height, maxVisibleRows, branches, selectedBranch, selectionConsumer)`. That base constructor invokes `setItems`, which calls the overridden `isValidItem` and `itemLabel` — safe here because both only inspect the item value and do not touch the not-yet-assigned fields. The subclass body then calls `setHeadBranch(headBranch)`; `detachedHead` and `detachedCommitId` stay at their defaults until `setDetachedHead` is called.

---

## 6. `setBranches()`

```java
public void setBranches(List<String> branches)
```

Delegates to `setItems`. The base class clears its accepted-item list, re-applies `isValidItem`, drops duplicates and rebuilds the filtered list, which also re-clamps the scroll offset. The selection is untouched, so a refresh after a branch is deleted can leave the closed label showing a branch that is no longer in the list.

---

## 7. `normalizeBranches()`

```java
public static List<String> normalizeBranches(List<String> branches)
```

The shared preprocessing step: iterate the input, add each non-null, non-blank name that is not already present, then return `List.copyOf(normalized)`. The copy makes the result immutable and independent of the caller's list, which is useful when the value is kept as GUI state. Iteration order is preserved, so the dropdown shows branches in the order the repository supplied them.

---

## 8. `setSelectedBranch()`

```java
public void setSelectedBranch(@Nullable String selectedBranch)
```

Forwards to `setSelectedItem`, which stores the value without validating it against the items. The base class renders a row as selected only when `item.equals(selectedItem)`, so an orphaned selection has no visual effect beyond the closed label.

---

## 9. `setHeadBranch()`

```java
public void setHeadBranch(@Nullable String headBranch)
```

Stores the HEAD branch name used by `renderRowIcon`/`isHeadBranch`. Passing `null` is the normal way to clear the check mark when HEAD becomes detached.

---

## 10. `setDetachedHead()`

```java
public void setDetachedHead(boolean detachedHead, @Nullable String detachedCommitId)
```

Stores both values together so the flag and the id cannot disagree. `closedLabel` and `renderClosedIcon` consult both: the detached presentation requires the flag to be true *and* the id to be non-null and non-blank, so a detached state with an unknown id keeps the detached icon while falling back to the normal branch/no-selection label.

---

## 11. `isValidItem()`

```java
protected boolean isValidItem(@Nullable String item)
```

Returns `item != null && !item.isBlank()`. This is the only filtering rule for branches; it runs inside `setItems`, before `itemLabel`, and therefore also protects the deduplication check from `null` values.

---

## 12. `itemLabel()`

```java
protected String itemLabel(String item)
```

Returns the branch name unchanged. Branch names are used verbatim in the row and in the closed control; the base class is responsible for ellipsizing them to the available width and for lower-casing during filtering.

---

## 13. `emptyListText()`

```java
protected String emptyListText()
```

Returns the hard-coded `"No branches"`, shown by the base class when the filtered list is empty (for example, a search with no matches or an empty repository). It is not translated, unlike the tooltip hints.

---

## 14. `noSelectionText()`

```java
protected String noSelectionText()
```

Returns `"-"`, used by the base `closedLabel` when the selection is `null` and by the closed control when nothing is selected.

---

## 15. `closedLabel()`

```java
protected String closedLabel(@Nullable String selectedBranch)
```

Implements the detached override: if `detachedHead && detachedCommitId != null && !detachedCommitId.isBlank()`, it returns the commit id; otherwise it returns `super.closedLabel(selectedBranch)`, i.e. the selected branch name or `noSelectionText()`. The closed control therefore shows only the commit id while detached at a known commit.

---

## 16. `renderClosedIcon()`

```java
protected void renderClosedIcon(GuiContext ctx, int x, int y)
```

Chooses `GitmaticaIcons.DETACHED_HEAD` when `detachedHead` is true and `GitmaticaIcons.BRANCH` otherwise, then calls `renderScaledAt(ctx, x, y, BRANCH_ICON_SIZE, BRANCH_ICON_SIZE)`. The base class supplies the icon position inside the closed control.

---

## 17. `renderRowIcon()`

```java
protected void renderRowIcon(GuiContext ctx, String branch, int x, int y)
```

Draws `GitmaticaIcons.CHECK` when `isHeadBranch(branch)` is true and `GitmaticaIcons.BRANCH` otherwise, again scaled to `BRANCH_ICON_SIZE`. The icon is rendered at the left of the row's text area; because `headBranch` is usually `null` while detached, no check is shown in that state.

---

## 18. `closedTooltipLines()`

```java
protected List<String> closedTooltipLines()
```

Returns an immutable two-element list translating `OPTIONS_TOOLTIP_KEY` followed by `SOFT_LOAD_TOOLTIP_KEY`. The base class renders it with `RenderUtils.drawHoverText` while the closed control is hovered and the panel is shut; it deliberately returns lines even when the list is empty.

---

## 19. `iconSize()`

```java
protected int iconSize()
```

Returns `BRANCH_ICON_SIZE`, telling the base class how much horizontal space to reserve for the closed icon and each row icon. Both icons are square, so a single value suffices.

---

## 20. `isHeadBranch()`

```java
private boolean isHeadBranch(String branch)
```

Returns `headBranch != null && headBranch.equals(branch)`. The explicit null check keeps `renderRowIcon` total for detached or unknown HEAD states and makes the check mark depend purely on name equality (branch names are unique within a repository).
