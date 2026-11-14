# WidgetLvcBranchDropdown

> **Software Detailed Documentation:** [WidgetLvcBranchDropdown_SDD.md](./WidgetLvcBranchDropdown_SDD.md)  
> **Source File:** [WidgetLvcBranchDropdown.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcBranchDropdown.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [WidgetLvcBranchDropdown (Constructor)](#widgetlvcbranchdropdown-constructor)
- [setBranches](#setbranches)
- [normalizeBranches](#normalizebranches)
- [setSelectedBranch](#setselectedbranch)
- [setHeadBranch](#setheadbranch)
- [setDetachedHead](#setdetachedhead)
- [isValidItem](#isvaliditem)
- [itemLabel](#itemlabel)
- [emptyListText](#emptylisttext)
- [noSelectionText](#noselectiontext)
- [closedLabel](#closedlabel)
- [renderClosedIcon](#renderclosedicon)
- [renderRowIcon](#renderrowicon)
- [closedTooltipLines](#closedtooltiplines)
- [iconSize](#iconsize)
- [isHeadBranch](#isheadbranch)
- [See Also](#see-also)


## Usage

`WidgetLvcBranchDropdown` specialises [`WidgetLvcSearchableListDropdown`](WidgetLvcSearchableListDropdown.md) for branch names: the searchable list mechanics are inherited, while this class supplies branch filtering, labels, icons and detached-HEAD presentation. It is created by `WidgetLvcBranchControls` for the main branch bar and by the merge, rename and delete branch dialogs, which pass a `Consumer<String>` that receives the picked branch. Before construction, callers funnel branch lists through `normalizeBranches` so blank and duplicate entries never reach the widget; after construction, `setHeadBranch` and `setDetachedHead` keep the icon and closed label in sync with the repository state.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcBranchDropdown.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `BRANCH_ICON_SIZE` (`int`)  -  Edge length in pixels for the branch/detached/check icons, `14`.
- `OPTIONS_TOOLTIP_KEY` (`String`)  -  Translation key `"gitmatica.gui.label.lvc_project.branch_dropdown_options_hint"` for the first closed-state tooltip line.
- `SOFT_LOAD_TOOLTIP_KEY` (`String`)  -  Translation key `"gitmatica.gui.label.lvc_project.branch_dropdown_soft_load_hint"` for the second closed-state tooltip line.
- `headBranch` (`@Nullable String`)  -  Name of the branch HEAD points at, used to draw the check mark; `null` means unknown or detached.
- `detachedCommitId` (`@Nullable String`)  -  Commit id shown in the closed control while HEAD is detached; only used when non-null and non-blank.
- `detachedHead` (`boolean`)  -  Whether HEAD is currently detached; selects the detached icon and the commit-id label.

---

## WidgetLvcBranchDropdown (Constructor)

### Signature
```java
public WidgetLvcBranchDropdown(int x, int y, int width, int height, int maxVisibleRows,
                               List<String> branches, @Nullable String selectedBranch, @Nullable String headBranch,
                               Consumer<String> selectionConsumer)
```

### Description
Forwards geometry, the row cap, the initial branch list, the selection and the consumer to `WidgetLvcSearchableListDropdown<String>`, which validates and de-duplicates the items, then stores `headBranch` via `setHeadBranch`. The detached state is not a constructor argument; callers apply it separately with `setDetachedHead`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Left edge of the closed control in GUI coordinates. |
| `y` | `int` | Top edge of the closed control; the expanded panel opens below it. |
| `width` | `int` | Width of the closed control and the expanded panel. |
| `height` | `int` | Height of the closed control only. |
| `maxVisibleRows` | `int` | Requested cap on visible branch rows; the base class raises values below `1` to `1`. |
| `branches` | `List<String>` | Initial branch names; `null` elements and blank entries are dropped by `isValidItem`. |
| `selectedBranch` | `@Nullable String` | Branch shown as selected initially, or `null` for none. |
| `headBranch` | `@Nullable String` | Branch that should receive the check mark, or `null` when HEAD is detached or unknown. |
| `selectionConsumer` | `Consumer<String>` | Callback invoked with the branch the user picks; not null-checked. |

### Returns
`WidgetLvcBranchDropdown` instance.

---

## setBranches

### Signature
```java
public void setBranches(List<String> branches)
```

### Description
Replaces the dropdown's items through `setItems`, which re-runs `isValidItem`, de-duplicates while preserving order and rebuilds the filtered view. It does not change the current selection, even if the selected branch disappears from the new list.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `branches` | `List<String>` | New branch names; duplicate, blank and `null` entries are ignored. |

### Returns
`void`

---

## normalizeBranches

### Signature
```java
public static List<String> normalizeBranches(List<String> branches)
```

### Description
Copies the input into a new list, skipping `null`, blank and already-added entries, then returns `List.copyOf(normalized)`. The result is immutable and preserves first-seen order, which gives callers a safe value to pass to the constructor and to keep for later comparisons.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `branches` | `List<String>` | Raw branch names; the list itself must be non-null, while `null` elements are skipped. |

### Returns
`List<String>`  -  an immutable, de-duplicated, order-preserving list without blank names.

---

## setSelectedBranch

### Signature
```java
public void setSelectedBranch(@Nullable String selectedBranch)
```

### Description
Sets the selected item through `setSelectedItem`. The value is stored as-is and not validated against the current item list; a selection that is not present simply never matches a row.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `selectedBranch` | `@Nullable String` | Branch to mark as selected, or `null` for none. |

### Returns
`void`

---

## setHeadBranch

### Signature
```java
public void setHeadBranch(@Nullable String headBranch)
```

### Description
Stores the branch that HEAD points at. `renderRowIcon` compares each row against this value to decide whether to draw a check mark; a `null` value means no row is marked.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `headBranch` | `@Nullable String` | Current HEAD branch name, or `null` when unknown or detached. |

### Returns
`void`

---

## setDetachedHead

### Signature
```java
public void setDetachedHead(boolean detachedHead, @Nullable String detachedCommitId)
```

### Description
Records both the detached flag and the commit id to display. When `detachedHead` is true and the id is non-null and non-blank, `closedLabel` shows the id and `renderClosedIcon` shows the detached icon; otherwise the normal branch label and icon are used.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `detachedHead` | `boolean` | Whether HEAD is detached. |
| `detachedCommitId` | `@Nullable String` | Commit id to display while detached; ignored when `null`, blank or not detached. |

### Returns
`void`

---

## isValidItem

### Signature
```java
protected boolean isValidItem(@Nullable String item)
```

### Description
Accepts an item only when it is non-null and not blank, so whitespace-only branch names never appear in the list. It is consulted by `setItems` on every list replacement.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `item` | `@Nullable String` | Candidate branch name. |

### Returns
`boolean`  -  `true` for a non-null, non-blank branch name.

---

## itemLabel

### Signature
```java
protected String itemLabel(String item)
```

### Description
Returns the branch name unchanged; branch names are already the display text and are not translated or shortened here (the base class ellipsizes them to the row width).

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `item` | `String` | Branch name. |

### Returns
`String`  -  the same branch name.

---

## emptyListText

### Signature
```java
protected String emptyListText()
```

### Description
Returns the fixed English literal `"No branches"`, drawn by the base class when the filtered list has no rows. Unlike the tooltip hints, this text is not translated.

### Parameters
None.

### Returns
`String`  -  `"No branches"`.

---

## noSelectionText

### Signature
```java
protected String noSelectionText()
```

### Description
Returns `"-"`, the closed-control fallback text used when no branch is selected and HEAD is not detached.

### Parameters
None.

### Returns
`String`  -  `"-"`.

---

## closedLabel

### Signature
```java
protected String closedLabel(@Nullable String selectedBranch)
```

### Description
Returns `detachedCommitId` when `detachedHead` is true and the id is non-null and non-blank; otherwise it defers to `super.closedLabel(selectedBranch)`, which yields `noSelectionText()` for `null` and the branch name for a selection. The detached id therefore overrides whatever branch name is selected, so the closed control shows only the commit id while detached.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `selectedBranch` | `@Nullable String` | Currently selected branch, possibly `null`. |

### Returns
`String`  -  detached commit id, selected branch name, or `"-"`.

---

## renderClosedIcon

### Signature
```java
protected void renderClosedIcon(GuiContext ctx, int x, int y)
```

### Description
Draws `GitmaticaIcons.DETACHED_HEAD` when `detachedHead` is true and `GitmaticaIcons.BRANCH` otherwise, scaled to `BRANCH_ICON_SIZE` square at the supplied top-left corner. The base class positions the icon inside the closed control.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context. |
| `x` | `int` | Left edge of the icon. |
| `y` | `int` | Top edge of the icon. |

### Returns
`void`

---

## renderRowIcon

### Signature
```java
protected void renderRowIcon(GuiContext ctx, String branch, int x, int y)
```

### Description
Draws `GitmaticaIcons.CHECK` for the branch that equals `headBranch` (as tested by `isHeadBranch`) and `GitmaticaIcons.BRANCH` for every other row, scaled to `BRANCH_ICON_SIZE`. When HEAD is detached, `headBranch` is normally `null`, so no row receives a check.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context. |
| `branch` | `String` | Branch name rendered in this row. |
| `x` | `int` | Left edge of the icon. |
| `y` | `int` | Top edge of the icon. |

### Returns
`void`

---

## closedTooltipLines

### Signature
```java
protected List<String> closedTooltipLines()
```

### Description
Returns a fixed two-line tooltip, translating `OPTIONS_TOOLTIP_KEY` and `SOFT_LOAD_TOOLTIP_KEY`. The base class shows it while the closed control is hovered and the dropdown is shut, explaining the supported interactions.

### Parameters
None.

### Returns
`List<String>`  -  two translated hint lines, in that order.

---

## iconSize

### Signature
```java
protected int iconSize()
```

### Description
Returns `BRANCH_ICON_SIZE`, so the base class reserves the same 14-pixel icon slot in the closed control and in every row.

### Parameters
None.

### Returns
`int`  -  `14`.

---

## isHeadBranch

### Signature
```java
private boolean isHeadBranch(String branch)
```

### Description
Returns `headBranch != null && headBranch.equals(branch)`. The null guard avoids an NPE when HEAD is detached or unknown and produces no check mark.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `branch` | `String` | Branch name to test. |

### Returns
`boolean`  -  `true` when the name matches the stored HEAD branch.

---

## See Also

- **Software Detailed Design:** [WidgetLvcBranchDropdown_SDD.md](./WidgetLvcBranchDropdown_SDD.md)
