# WidgetLvcBranchControls

> **Software Detailed Documentation:** [WidgetLvcBranchControls_SDD.md](./WidgetLvcBranchControls_SDD.md)  
> **Source File:** [WidgetLvcBranchControls.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcBranchControls.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [WidgetLvcBranchControls (Constructor)](#widgetlvcbranchcontrols-constructor)
- [setPushEnabled](#setpushenabled)
- [setPullEnabled](#setpullenabled)
- [setBranches](#setbranches)
- [setSelectedBranch](#setselectedbranch)
- [setHeadBranch](#setheadbranch)
- [setDetachedHead](#setdetachedhead)
- [closePopup](#closepopup)
- [handleModalClick](#handlemodalclick)
- [isMouseOverDropdownButton](#ismouseoverdropdownbutton)
- [getDropdownX](#getdropdownx)
- [getDropdownY](#getdropdowny)
- [getDropdownWidth](#getdropdownwidth)
- [getDropdownHeight](#getdropdownheight)
- [renderPopup](#renderpopup)
- [setPosition](#setposition)
- [isMouseOver](#ismouseover)
- [onMouseClickedImpl](#onmouseclickedimpl)
- [onMouseDragged](#onmousedragged)
- [onMouseReleasedImpl](#onmousereleasedimpl)
- [onMouseScrolledImpl](#onmousescrolledimpl)
- [onKeyTypedImpl](#onkeytypedimpl)
- [onCharTypedImpl](#onchartypedimpl)
- [render](#render)
- [postRenderHovered](#postrenderhovered)
- [isDropdownButtonRightClick](#isdropdownbuttonrightclick)
- [requiredWidth](#requiredwidth)
- [See Also](#see-also)


## Usage

One horizontal strip of branch-related controls: a Push button, a Pull button, and a [`WidgetLvcBranchDropdown`](WidgetLvcBranchDropdown.md) whose open list is rendered and hit-tested through a [`WidgetLvcPopupHost`](WidgetLvcPopupHost.md). `GuiLvcProjectManager.createBranchControls()` builds it with translated button labels, the repository's branch names, the currently selected and checked-out branch names, the controller's button listeners and dropdown-selection consumer, and `this::openBranchActionMenuFromDropdown` for the dropdown's right-click menu. The host must forward modal clicks through `handleModalClick` before its own handling, call `renderPopup` after the regular widgets so the open list paints on top, and call `closePopup` when opening a competing overlay; the strip never toggles the push/pull buttons on its own, so the controls start enabled and the host decides availability.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcBranchControls.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcBranchControls.java
skinparam packageStyle rectangle

rectangle "WidgetLvcBranchControls.java" <<FileLevel>> as file_WidgetLvcBranchControls {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_WidgetLvcBranchControls {
    component "WidgetLvcBranchControls.java::<b>WidgetLvcBranchControls()</b>" <<FunctionLevel>> as m_1
    component "WidgetLvcBranchControls.java::<b>closePopup()</b>" <<FunctionLevel>> as m_2
    component "WidgetLvcBranchControls.java::<b>getDropdownHeight()</b>" <<FunctionLevel>> as m_3
    component "WidgetLvcBranchControls.java::<b>getDropdownWidth()</b>" <<FunctionLevel>> as m_4
    component "WidgetLvcBranchControls.java::<b>getDropdownX()</b>" <<FunctionLevel>> as m_5
    component "WidgetLvcBranchControls.java::<b>getDropdownY()</b>" <<FunctionLevel>> as m_6
    component "WidgetLvcBranchControls.java::<b>handleModalClick()</b>" <<FunctionLevel>> as m_7
    component "WidgetLvcBranchControls.java::<b>isDropdownButtonRightClick()</b>" <<FunctionLevel>> as m_8
    component "WidgetLvcBranchControls.java::<b>isMouseOver()</b>" <<FunctionLevel>> as m_9
    component "WidgetLvcBranchControls.java::<b>isMouseOverDropdownButton()</b>" <<FunctionLevel>> as m_10
    component "WidgetLvcBranchControls.java::<b>onCharTypedImpl()</b>" <<FunctionLevel>> as m_11
    component "WidgetLvcBranchControls.java::<b>onKeyTypedImpl()</b>" <<FunctionLevel>> as m_12
    component "WidgetLvcBranchControls.java::<b>onMouseClickedImpl()</b>" <<FunctionLevel>> as m_13
    component "WidgetLvcBranchControls.java::<b>onMouseDragged()</b>" <<FunctionLevel>> as m_14
    component "WidgetLvcBranchControls.java::<b>onMouseReleasedImpl()</b>" <<FunctionLevel>> as m_15
    component "WidgetLvcBranchControls.java::<b>onMouseScrolledImpl()</b>" <<FunctionLevel>> as m_16
    component "WidgetLvcBranchControls.java::<b>postRenderHovered()</b>" <<FunctionLevel>> as m_17
    component "WidgetLvcBranchControls.java::<b>render()</b>" <<FunctionLevel>> as m_18
    component "WidgetLvcBranchControls.java::<b>renderPopup()</b>" <<FunctionLevel>> as m_19
    component "WidgetLvcBranchControls.java::<b>requiredWidth()</b>" <<FunctionLevel>> as m_20
    component "WidgetLvcBranchControls.java::<b>setBranches()</b>" <<FunctionLevel>> as m_21
    component "WidgetLvcBranchControls.java::<b>setDetachedHead()</b>" <<FunctionLevel>> as m_22
    component "WidgetLvcBranchControls.java::<b>setHeadBranch()</b>" <<FunctionLevel>> as m_23
    component "WidgetLvcBranchControls.java::<b>setPosition()</b>" <<FunctionLevel>> as m_24
    component "WidgetLvcBranchControls.java::<b>setPullEnabled()</b>" <<FunctionLevel>> as m_25
    component "WidgetLvcBranchControls.java::<b>setPushEnabled()</b>" <<FunctionLevel>> as m_26
    component "WidgetLvcBranchControls.java::<b>setSelectedBranch()</b>" <<FunctionLevel>> as m_27
  }
}

cloud "WidgetLvcBranchDropdown()" as ext_2
cloud "WidgetLvcPopupHost()" as ext_3
cloud "close()" as ext_4
cloud "getHeight()" as ext_5
cloud "getWidth()" as ext_1
cloud "onCharTyped()" as ext_7
cloud "onKeyTyped()" as ext_8
cloud "onMouseClicked()" as ext_9
cloud "onMouseReleased()" as ext_10
cloud "run()" as ext_6

m_1 <--> m_20
m_1 --> ext_1
m_1 --> ext_2
m_1 --> ext_3
m_2 --> ext_4
m_3 --> ext_5
m_4 --> ext_1
m_7 <--> m_8
m_7 --> m_2
m_7 --> ext_6
m_7 <--> m_7
m_8 <--> m_10
m_9 <--> m_9
m_10 --> ext_1
m_10 --> ext_5
m_11 --> ext_7
m_12 --> ext_8
m_13 <--> m_8
m_13 --> ext_6
m_13 <--> m_7
m_13 <--> m_9
m_13 --> ext_9
m_14 <--> m_14
m_15 --> ext_10
m_17 --> m_17
m_18 --> m_18
m_19 --> m_19
m_21 --> m_21
m_22 --> m_22
m_23 --> m_23
m_24 --> m_24
m_24 --> ext_1
m_27 --> m_27
@enduml
```

PlantUML sources: [light theme](WidgetLvcBranchControls_decomposition_light.puml) · [dark theme](WidgetLvcBranchControls_decomposition_dark.puml)

---

## Fields

- `RIGHT_MOUSE_BUTTON` (`int`)  -  `1`; the mouse button value that opens the branch action menu when it lands on the dropdown.
- `gap` (`int`)  -  Horizontal gap between Push, Pull and the dropdown, also used when the widget is repositioned.
- `pushButton` (`ButtonGeneric`)  -  Push action button; width is auto-derived (`-1`), listener supplied by the constructor.
- `pullButton` (`ButtonGeneric`)  -  Pull action button, placed one `gap` after the Push button.
- `dropdown` (`WidgetLvcBranchDropdown`)  -  Branch selector, placed one `gap` after the Pull button; its open state drives `popupHost`.
- `popupHost` (`WidgetLvcPopupHost`)  -  Facade that owns the dropdown's open-panel rendering, modal click handling and popup input routing.
- `actionMenuConsumer` (`Runnable`)  -  Host action invoked on a right-click over the dropdown button (in Gitmatica: open the branch action menu at the dropdown's rectangle).

---

## WidgetLvcBranchControls (Constructor)

### Signature
```java
public WidgetLvcBranchControls(int x, int y, int height, int gap, int dropdownWidth,
                               int maxVisibleRows, String pushLabel, String pullLabel,
                               List<String> branches, String selectedBranch, String headBranch,
                               IButtonActionListener pushListener, IButtonActionListener pullListener,
                               Consumer<String> branchSelectionConsumer, Runnable actionMenuConsumer)
```

### Description
Calls `super(x, y, requiredWidth(pushLabel, pullLabel, gap, dropdownWidth), height)`, then creates the Push button at `x`, the Pull button at `pushButton.getX() + pushButton.getWidth() + gap`, the branch dropdown right after Pull, and wraps the dropdown in a new `WidgetLvcPopupHost`. The buttons use width `-1` (auto-sized from their labels) and absolute coordinates; the declared widget width ends up 20 px wider than the children's extent because `requiredWidth` adds 10 px of label padding per button while the layout only inserts `gap` between them. The constructor enables neither action button.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Left edge of the Push button, and of the strip. |
| `y` | `int` | Top edge shared by all three controls. |
| `height` | `int` | Shared height of the buttons and dropdown. |
| `gap` | `int` | Horizontal gap between the three controls. |
| `dropdownWidth` | `int` | Width of the branch dropdown. |
| `maxVisibleRows` | `int` | Maximum rows the open branch list shows before it scrolls. |
| `pushLabel` | `String` | Translated Push button label; also used to compute the strip width. |
| `pullLabel` | `String` | Translated Pull button label; also used to compute the strip width. |
| `branches` | `List<String>` | Branch names offered by the dropdown; may be empty. |
| `selectedBranch` | `String` | Branch shown as selected; `null` renders the dropdown's no-selection text. |
| `headBranch` | `String` | The checked-out branch, marked with a check icon in the open list; `null` for none. |
| `pushListener` | `IButtonActionListener` | Malilib action listener for the Push button. |
| `pullListener` | `IButtonActionListener` | Malilib action listener for the Pull button. |
| `branchSelectionConsumer` | `Consumer<String>` | Receives the branch clicked in the dropdown. |
| `actionMenuConsumer` | `Runnable` | Runs on a right-click over the dropdown button. |

### Returns
`WidgetLvcBranchControls` instance.

---

## setPushEnabled

### Signature
```java
public void setPushEnabled(boolean enabled)
```

### Description
Delegates the flag to `pushButton.setEnabled(enabled)`; after that the enabled state is entirely malilib's `ButtonGeneric` concern, and the strip never inspects it.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `enabled` | `boolean` | Whether Push may be clicked. |

### Returns
`void`

---

## setPullEnabled

### Signature
```java
public void setPullEnabled(boolean enabled)
```

### Description
Delegates to `pullButton.setEnabled(enabled)`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `enabled` | `boolean` | Whether Pull may be clicked. |

### Returns
`void`

---

## setBranches

### Signature
```java
public void setBranches(List<String> branches)
```

### Description
Replaces the dropdown's items via `dropdown.setBranches`, which filters blank/duplicate names and re-applies the current search filter.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `branches` | `List<String>` | New branch names; the list is copied into the dropdown. |

### Returns
`void`

---

## setSelectedBranch

### Signature
```java
public void setSelectedBranch(String branch)
```

### Description
Forwards to `dropdown.setSelectedBranch`; the value only changes the closed-button label and the selected row highlight.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `branch` | `String` | Branch to display as selected; `null` is allowed and shows `-`. |

### Returns
`void`

---

## setHeadBranch

### Signature
```java
public void setHeadBranch(String branch)
```

### Description
Forwards to `dropdown.setHeadBranch`, which decides which rows get the check icon.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `branch` | `String` | Checked-out branch name; `null` clears the marker. |

### Returns
`void`

---

## setDetachedHead

### Signature
```java
public void setDetachedHead(boolean detachedHead, String commitId)
```

### Description
Forwards to `dropdown.setDetachedHead`; in detached-HEAD mode the closed button shows the commit id instead of the selected branch name and uses the detached icon.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `detachedHead` | `boolean` | Whether the repository is in detached-HEAD state. |
| `commitId` | `String` | Short commit id to display while detached; blank or `null` falls back to the branch label. |

### Returns
`void`

---

## closePopup

### Signature
```java
public void closePopup()
```

### Description
Calls `popupHost.close()`, which closes the dropdown's open list. `GuiLvcProjectManager.closeBranchDropdown()` uses it before opening the branch action menu so the two overlays never show at once.

### Parameters
None.

### Returns
`void`

---

## handleModalClick

### Signature
```java
public boolean handleModalClick(MouseButtonEvent click, boolean doubleClick)
```

### Description
Modal-click entry point for the host: a right-click on the dropdown button closes the popup, runs `actionMenuConsumer` and returns `true`; otherwise the click is handed to `popupHost.handleModalClick`. The host calls this before its own click handling so an open dropdown swallows clicks outside it (the popup host closes and returns `true`).

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | The click to test. |
| `doubleClick` | `boolean` | Vanilla double-click flag, passed to the dropdown. |

### Returns
`boolean`  -  `true` when the right-click menu was opened or the popup consumed the click.

---

## isMouseOverDropdownButton

### Signature
```java
public boolean isMouseOverDropdownButton(int mouseX, int mouseY)
```

### Description
Bounds check against the dropdown's closed rectangle only (`x <= mouseX < x + width`, `y <= mouseY < y + height`); the open list below it is not covered. The host uses it to decide whether a click belongs to the dropdown while the branch action menu is open.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mouseX` | `int` | Cursor X in screen coordinates. |
| `mouseY` | `int` | Cursor Y in screen coordinates. |

### Returns
`boolean`  -  `true` when the cursor is inside the closed dropdown button.

---

## getDropdownX

### Signature
```java
public int getDropdownX()
```

### Description
Returns the dropdown's current `x`, used by the host to anchor the branch action menu.

### Parameters
None.

### Returns
`int`  -  dropdown left edge.

---

## getDropdownY

### Signature
```java
public int getDropdownY()
```

### Description
Returns the dropdown's current `y`.

### Parameters
None.

### Returns
`int`  -  dropdown top edge.

---

## getDropdownWidth

### Signature
```java
public int getDropdownWidth()
```

### Description
Returns the dropdown's current width.

### Parameters
None.

### Returns
`int`  -  dropdown width in pixels.

---

## getDropdownHeight

### Signature
```java
public int getDropdownHeight()
```

### Description
Returns the dropdown's closed height (not the height of the open list).

### Parameters
None.

### Returns
`int`  -  dropdown height in pixels.

---

## renderPopup

### Signature
```java
public void renderPopup(GuiContext ctx, int mouseX, int mouseY)
```

### Description
Delegates to `popupHost.renderPopup`, which draws the open branch panel when the dropdown is open and does nothing otherwise. The host calls it after the regular widget pass (`GuiLvcProjectManager.drawTextFields`) so the list paints above buttons and other widgets.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Draw context. |
| `mouseX` | `int` | Cursor X for row hover highlighting. |
| `mouseY` | `int` | Cursor Y for row hover highlighting. |

### Returns
`void`

---

## setPosition

### Signature
```java
public void setPosition(int x, int y)
```

### Description
Calls `super.setPosition`, moves the Push button to `(x, y)`, the Pull button to `(x + pushButton.getWidth() + gap, y)` and the popup host (and therefore the dropdown) to `(pullButton.getX() + pullButton.getWidth() + gap, y)`. The gaps are read from the stored `gap` field, so a reposition after construction reproduces the constructor layout.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | New left edge of the Push button. |
| `y` | `int` | New top edge of the whole strip. |

### Returns
`void`

---

## isMouseOver

### Signature
```java
public boolean isMouseOver(int mouseX, int mouseY)
```

### Description
Returns `super.isMouseOver(...) || popupHost.isMouseOver(...)`, so the open branch list counts as part of the strip. This is what keeps the surrounding screen from treating clicks on the expanded list as clicks on the panel behind it.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mouseX` | `int` | Cursor X in screen coordinates. |
| `mouseY` | `int` | Cursor Y in screen coordinates. |

### Returns
`boolean`  -  `true` when the cursor is over the strip rectangle or the open popup.

---

## onMouseClickedImpl

### Signature
```java
protected boolean onMouseClickedImpl(MouseButtonEvent click, boolean doubleClick)
```

### Description
Order of precedence: a right-click on the dropdown button runs `actionMenuConsumer` and returns `true` (unlike `handleModalClick`, it does not close the popup first); then `popupHost.handleModalClick`; then, when the click is inside its rectangle, `pushButton.onMouseClicked`, whose result is returned directly; then the same test for the Pull button; and only if the click is outside both buttons does it fall back to `popupHost.onMouseClicked` for the dropdown body itself. Because the button branches return immediately, a click inside a disabled button never reaches the dropdown fallback.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Click event routed to the children. |
| `doubleClick` | `boolean` | Vanilla double-click flag, passed through. |

### Returns
`boolean`  -  the child's result: `true` when the action menu ran, the modal popup handler consumed the click, or the clicked button consumed it.

---

## onMouseDragged

### Signature
```java
public boolean onMouseDragged(MouseButtonEvent click, double dragXAmount, double dragYAmount)
```

### Description
Forwards the drag to `popupHost.onMouseDragged` and returns its result; the Push/Pull buttons are not draggable, so nothing else is considered.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Drag event with the current cursor position. |
| `dragXAmount` | `double` | Horizontal drag delta. |
| `dragYAmount` | `double` | Vertical drag delta. |

### Returns
`boolean`  -  `true` when the dropdown consumed the drag (e.g. its scrollbar).

---

## onMouseReleasedImpl

### Signature
```java
public void onMouseReleasedImpl(MouseButtonEvent click)
```

### Description
Releases the Push button, the Pull button and the popup host unconditionally, clearing any pressed state left by a drag that ended off-widget.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | The release event. |

### Returns
`void`

---

## onMouseScrolledImpl

### Signature
```java
public boolean onMouseScrolledImpl(double mouseX, double mouseY,
                                   double horizontalAmount, double verticalAmount)
```

### Description
Forwards scrolling to the popup host; the dropdown only reacts while open, so scrolling over the closed strip returns `false`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mouseX` | `double` | Cursor X. |
| `mouseY` | `double` | Cursor Y. |
| `horizontalAmount` | `double` | Horizontal wheel amount; ignored by the dropdown. |
| `verticalAmount` | `double` | Vertical wheel amount; positive scrolls the list up. |

### Returns
`boolean`  -  `true` when the open dropdown consumed the scroll.

---

## onKeyTypedImpl

### Signature
```java
protected boolean onKeyTypedImpl(KeyEvent input)
```

### Description
Forwards the key to the popup host, which passes it to the dropdown; while open the dropdown handles Escape (closes) and edits its search field.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `input` | `KeyEvent` | The key event. |

### Returns
`boolean`  -  `true` when the dropdown handled the key.

---

## onCharTypedImpl

### Signature
```java
protected boolean onCharTypedImpl(CharacterEvent input)
```

### Description
Forwards the character to the popup host, so typing filters the open branch list through the dropdown's search field.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `input` | `CharacterEvent` | The character event. |

### Returns
`boolean`  -  `true` when the dropdown consumed the character.

---

## render

### Signature
```java
public void render(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

### Description
Draws the Push button, the Pull button and then the popup host, which in turn renders the closed dropdown value. The open list is not drawn here; it is drawn by `renderPopup` in a later pass so it is not clipped by neighbours. This override does not call `super.render`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Draw context. |
| `mouseX` | `int` | Cursor X for hover states. |
| `mouseY` | `int` | Cursor Y for hover states. |
| `selected` | `boolean` | Ignored; children are always rendered unselected. |

### Returns
`void`

---

## postRenderHovered

### Signature
```java
public void postRenderHovered(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

### Description
Emits the hover tooltips of the Push button, the Pull button and the popup host/dropdown (the dropdown's closed tooltip explains the options hint and the soft-load hint).

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Draw context. |
| `mouseX` | `int` | Cursor X. |
| `mouseY` | `int` | Cursor Y. |
| `selected` | `boolean` | Ignored; passed as `false`. |

### Returns
`void`

---

## isDropdownButtonRightClick

### Signature
```java
private boolean isDropdownButtonRightClick(MouseButtonEvent click)
```

### Description
Returns `click.input() == RIGHT_MOUSE_BUTTON && isMouseOverDropdownButton((int) click.x(), (int) click.y())`; it is the shared test behind both `handleModalClick` and `onMouseClickedImpl`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | The click to test. |

### Returns
`boolean`  -  `true` for a right-click inside the closed dropdown rectangle.

---

## requiredWidth

### Signature
```java
private static int requiredWidth(String pushLabel, String pullLabel, int gap, int dropdownWidth)
```

### Description
Returns `StringUtils.getStringWidth(pushLabel) + 10 + StringUtils.getStringWidth(pullLabel) + 10 + dropdownWidth + gap * 2`, the width the base widget reports to the host. Because the layout inserts only `gap` between the children, the visible strip is 20 px narrower than this value: the `+ 10` per button over-reserves for the label padding while the computation assumes auto-sized (`-1`) button widths.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `pushLabel` | `String` | Label whose rendered width is measured. |
| `pullLabel` | `String` | Label whose rendered width is measured. |
| `gap` | `int` | Gap inserted twice (Push→Pull→dropdown). |
| `dropdownWidth` | `int` | Width reserved for the dropdown. |

### Returns
`int`  -  required widget width in pixels.

---

## See Also

- **Software Detailed Design:** [WidgetLvcBranchControls_SDD.md](./WidgetLvcBranchControls_SDD.md)
