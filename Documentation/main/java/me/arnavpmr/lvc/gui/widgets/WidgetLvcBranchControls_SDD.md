# WidgetLvcBranchControls — Software Detailed Design

> **API Documentation:** [WidgetLvcBranchControls.md](./WidgetLvcBranchControls.md)  
> **Source File:** [WidgetLvcBranchControls.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcBranchControls.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `setPushEnabled()`](#6-setpushenabled)
- [7. `setPullEnabled()`](#7-setpullenabled)
- [8. `setBranches()`](#8-setbranches)
- [9. `setSelectedBranch()`](#9-setselectedbranch)
- [10. `setHeadBranch()`](#10-setheadbranch)
- [11. `setDetachedHead()`](#11-setdetachedhead)
- [12. `closePopup()`](#12-closepopup)
- [13. `handleModalClick()`](#13-handlemodalclick)
- [14. `isMouseOverDropdownButton()`](#14-ismouseoverdropdownbutton)
- [15. `getDropdownX()`](#15-getdropdownx)
- [16. `getDropdownY()`](#16-getdropdowny)
- [17. `getDropdownWidth()`](#17-getdropdownwidth)
- [18. `getDropdownHeight()`](#18-getdropdownheight)
- [19. `renderPopup()`](#19-renderpopup)
- [20. `setPosition()`](#20-setposition)
- [21. `isMouseOver()`](#21-ismouseover)
- [22. `onMouseClickedImpl()`](#22-onmouseclickedimpl)
- [23. `onMouseDragged()`](#23-onmousedragged)
- [24. `onMouseReleasedImpl()`](#24-onmousereleasedimpl)
- [25. `onMouseScrolledImpl()`](#25-onmousescrolledimpl)
- [26. `onKeyTypedImpl()`](#26-onkeytypedimpl)
- [27. `onCharTypedImpl()`](#27-onchartypedimpl)
- [28. `render()`](#28-render)
- [29. `postRenderHovered()`](#29-postrenderhovered)
- [30. `isDropdownButtonRightClick()`](#30-isdropdownbuttonrightclick)
- [31. `requiredWidth()`](#31-requiredwidth)


## Usage

`GuiLvcProjectManager.initGui()` builds the strip once per screen initialisation and registers it as a widget, then calls `setPushEnabled(false)`, `setPullEnabled(false)` and `setDetachedHead(...)` before the first frame; the manager keeps a single nullable field and re-reads repository state when it rebuilds. Click routing needs cooperation from the host: `GuiLvcProjectManager.onMouseClicked` calls `handleModalClick` first, `drawTextFields` calls `renderPopup` after the normal widget pass, and `closeBranchDropdown()` calls `closePopup()` before the branch action menu opens. Everything executes on the client render/input thread; the widget only mutates UI state and delegates branch semantics to the host's consumers.

---

## 1. Overview

`WidgetLvcBranchControls` is a composite strip that packs the three most-used branch controls of the project manager into one widget: a Push button, a Pull button and a searchable branch dropdown. It exists so the manager can treat the group as a single layout unit — one `getWidth()` for row wrapping, one `setPosition` for alignment, one `isMouseOver` for hit testing — while still exposing the dropdown rectangle for the action-menu overlay.

The widget is mostly orchestration. `ButtonGeneric` handles button painting and click detection, [`WidgetLvcBranchDropdown`](WidgetLvcBranchDropdown.md) owns branch filtering, icons, tooltips and the open list, and [`WidgetLvcPopupHost`](WidgetLvcPopupHost.md) adapts that dropdown to the "floating popup" contract: modal clicks, popup rendering in a separate pass, and input forwarding while open. The strip adds coordinate arithmetic (`setPosition`, `requiredWidth`), the right-click-to-menu gesture on the dropdown button, and a pass-through surface for every input hook the manager needs.

Invariants the class maintains: the three children always stay in the order Push → Pull → dropdown separated by `gap`; the popup host and the dropdown always share a position, because both are moved through `popupHost.setPosition`; and `isMouseOver` reports the union of the strip and the open popup so the host screen never treats a click on the expanded list as a click elsewhere. There is no validation and no failure state: every method forwards to a child and returns its result.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcBranchControls.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui.widgets;
```

```java
import java.util.List;
import java.util.function.Consumer;
import net.minecraft.client.input.CharacterEvent;
import net.minecraft.client.input.KeyEvent;
import net.minecraft.client.input.MouseButtonEvent;

import fi.dy.masa.malilib.gui.button.ButtonGeneric;
import fi.dy.masa.malilib.gui.button.IButtonActionListener;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.util.StringUtils;
```

- `java.util.List`, `java.util.function.Consumer`  -  the branch list handed to the dropdown and the selection callback type.
- Minecraft input types (`CharacterEvent`, `KeyEvent`, `MouseButtonEvent`)  -  parameters of the overridden input hooks.
- Malilib (`ButtonGeneric`, `IButtonActionListener`, `GuiContext`)  -  the two action buttons, their listener contract and the draw context.
- `StringUtils`  -  measures the button labels in `requiredWidth`.

The base class `WidgetBase` is referenced by its fully qualified name in the class declaration instead of being imported.

---

## 3. Class Declaration

```java
public class WidgetLvcBranchControls extends fi.dy.masa.malilib.gui.widgets.WidgetBase
{
```

A non-final `WidgetBase` subclass whose superclass is spelled out in full (`fi.dy.masa.malilib.gui.widgets.WidgetBase`) rather than imported. It overrides the input, render and geometry hooks and keeps all children as final fields.

---

## 4. Instance Fields

```java
private static final int RIGHT_MOUSE_BUTTON;
private final int gap;
private final ButtonGeneric pushButton;
private final ButtonGeneric pullButton;
private final WidgetLvcBranchDropdown dropdown;
private final WidgetLvcPopupHost popupHost;
private final Runnable actionMenuConsumer;
```

| Field | Type | Description |
|-------|------|-------------|
| `RIGHT_MOUSE_BUTTON` | `int` | Constant `1`; the `click.input()` value treated as a right-click for the action menu. |
| `gap` | `int` | Horizontal spacing between the three controls; final, reused by `setPosition`. |
| `pushButton` | `ButtonGeneric` | Push button created at `x`, auto-width; listener comes from the constructor. |
| `pullButton` | `ButtonGeneric` | Pull button created one gap after Push; listener comes from the constructor. |
| `dropdown` | `WidgetLvcBranchDropdown` | Branch selector; created one gap after Pull and never repositioned directly. |
| `popupHost` | `WidgetLvcPopupHost` | Final adapter around `dropdown`; owns popup rendering, modal clicks and input forwarding. |
| `actionMenuConsumer` | `Runnable` | Final host callback for a right-click on the dropdown button. |

---

## 5. Constructor

```java
public WidgetLvcBranchControls(int x, int y, int height, int gap, int dropdownWidth,
                               int maxVisibleRows, String pushLabel, String pullLabel,
                               List<String> branches, String selectedBranch, String headBranch,
                               IButtonActionListener pushListener, IButtonActionListener pullListener,
                               Consumer<String> branchSelectionConsumer, Runnable actionMenuConsumer)
```

The constructor first calls `super(x, y, requiredWidth(pushLabel, pullLabel, gap, dropdownWidth), height)` so the base rectangle is computed from the label widths before any child exists. It then stores `gap` and `actionMenuConsumer`, creates `pushButton` at `(x, y)` with width `-1`, creates `pullButton` at `pushButton.getX() + pushButton.getWidth() + gap`, creates the dropdown at `pullButton.getX() + pullButton.getWidth() + gap`, and wraps that dropdown in a new popup host. Both buttons get their listeners immediately. Neither button is enabled or disabled here, and the constructor performs no validation of the labels or branch list and no null checks.

---

## 6. `setPushEnabled()`

```java
public void setPushEnabled(boolean enabled)
```

Forwards the flag to `pushButton.setEnabled`; the strip itself never inspects the state afterwards, so it cannot observe that Push is disabled. Click suppression and the dimmed appearance are malilib's `ButtonGeneric` behaviour, not this class's.

---

## 7. `setPullEnabled()`

```java
public void setPullEnabled(boolean enabled)
```

Forwards the flag to `pullButton.setEnabled`, with the same semantics as `setPushEnabled`.

---

## 8. `setBranches()`

```java
public void setBranches(List<String> branches)
```

Forwards to `dropdown.setBranches`, which rebuilds the dropdown's internal item list (dropping nulls, blanks and duplicates) and re-applies the current search filter. The strip keeps no copy of the list, so the dropdown is the single source of truth.

---

## 9. `setSelectedBranch()`

```java
public void setSelectedBranch(String branch)
```

Forwards to `dropdown.setSelectedBranch`. Only presentation changes: the closed-button label and the highlight of the selected row. No selection consumer is invoked, so programmatic updates never loop back into the host.

---

## 10. `setHeadBranch()`

```java
public void setHeadBranch(String branch)
```

Forwards to `dropdown.setHeadBranch`, which stores the value used by the dropdown's `renderRowIcon` to choose between the check and branch icons.

---

## 11. `setDetachedHead()`

```java
public void setDetachedHead(boolean detachedHead, String commitId)
```

Forwards both values to `dropdown.setDetachedHead`; while detached the dropdown renders the commit id in its closed state with the detached-head icon. The strip does not interpret the flag.

---

## 12. `closePopup()`

```java
public void closePopup()
```

Calls `popupHost.close()`, which delegates to `dropdown.close()` and clears the dropdown's open flag. `GuiLvcProjectManager` calls it before opening the branch action menu so two overlays are never visible simultaneously; it is safe to call while already closed.

---

## 13. `handleModalClick()`

```java
public boolean handleModalClick(MouseButtonEvent click, boolean doubleClick)
```

The host's first-chance click handler. A right-click on the dropdown button (`isDropdownButtonRightClick`) closes the popup, runs `actionMenuConsumer` and returns `true`; every other click goes to `popupHost.handleModalClick`, which consumes clicks while the list is open — clicking inside the list forwards to the dropdown, clicking outside closes it and returns `true`. Note the difference from `onMouseClickedImpl`: this path closes the popup before opening the menu, the non-modal path does not.

---

## 14. `isMouseOverDropdownButton()`

```java
public boolean isMouseOverDropdownButton(int mouseX, int mouseY)
```

Compares the coordinates against the dropdown's closed rectangle using half-open bounds on both axes (`>=` min, `<` max). The open list is not part of this test, which is exactly what the manager needs to decide whether a click while the action menu is open should close the menu or fall through to the dropdown.

---

## 15. `getDropdownX()`

```java
public int getDropdownX()
```

Returns `dropdown.getX()`; the manager uses it as the action menu's anchor X.

---

## 16. `getDropdownY()`

```java
public int getDropdownY()
```

Returns `dropdown.getY()`; the action menu's anchor Y.

---

## 17. `getDropdownWidth()`

```java
public int getDropdownWidth()
```

Returns `dropdown.getWidth()`, the width the manager gives the action menu.

---

## 18. `getDropdownHeight()`

```java
public int getDropdownHeight()
```

Returns `dropdown.getHeight()`, i.e. the closed strip height rather than the open list height, which is what the action menu matches.

---

## 19. `renderPopup()`

```java
public void renderPopup(GuiContext ctx, int mouseX, int mouseY)
```

Delegates to `popupHost.renderPopup`, which renders the open panel only while the dropdown is open. It exists as a separate pass because the open list must paint above sibling widgets; the manager calls it from `drawTextFields` after `super.drawTextFields`, not from the strip's own `render`.

---

## 20. `setPosition()`

```java
public void setPosition(int x, int y)
```

Repositions the base widget and then the children in order: Push at `(x, y)`, Pull at `(x + pushButton.getWidth() + gap, y)`, and the popup host at `(pullButton.getX() + pullButton.getWidth() + gap, y)`. Since `WidgetLvcPopupHost.setPosition` forwards to the dropdown, moving the host moves the dropdown. Widths are read from the live buttons, so this matches the constructor layout only as long as the labels did not change.

---

## 21. `isMouseOver()`

```java
public boolean isMouseOver(int mouseX, int mouseY)
```

Returns the union of the base rectangle and `popupHost.isMouseOver`, which in turn delegates to the dropdown and includes the open list's height. This widening is what allows the strip to receive hover and click events for rows of the expanded list even though they lie outside the widget's declared height.

---

## 22. `onMouseClickedImpl()`

```java
protected boolean onMouseClickedImpl(MouseButtonEvent click, boolean doubleClick)
```

Implements the non-modal click path in four steps: a right-click on the dropdown button runs `actionMenuConsumer` and returns `true`; otherwise `popupHost.handleModalClick` gets the click; otherwise, if the click is inside the Push button's rectangle, `pushButton.onMouseClicked` is returned directly; otherwise the same test is applied to Pull; and finally `popupHost.onMouseClicked` is returned as a fallback. The button branches return the child's value immediately, so a click that lands on a button is never offered to the dropdown fallback, while a click outside both buttons always ends at the popup host.

---

## 23. `onMouseDragged()`

```java
public boolean onMouseDragged(MouseButtonEvent click, double dragXAmount, double dragYAmount)
```

Forwards to `popupHost.onMouseDragged`, which lets the dropdown drag its internal scrollbar. The result is returned unchanged; the buttons do not participate in dragging.

---

## 24. `onMouseReleasedImpl()`

```java
public void onMouseReleasedImpl(MouseButtonEvent click)
```

Releases the press state of the Push button, the Pull button and the popup host in that order, without checking which control was pressed. This clears a stuck pressed state when the cursor left a button before release.

---

## 25. `onMouseScrolledImpl()`

```java
public boolean onMouseScrolledImpl(double mouseX, double mouseY,
                                   double horizontalAmount, double verticalAmount)
```

Forwards to `popupHost.onMouseScrolled`, which delegates to the dropdown: while closed the dropdown returns `false`, while open it moves the list by one row per wheel notch and clamps the offset. Horizontal scrolling is passed along but not used by the dropdown.

---

## 26. `onKeyTypedImpl()`

```java
protected boolean onKeyTypedImpl(KeyEvent input)
```

Forwards the key to `popupHost.onKeyTyped`, which forwards to the dropdown: when open, Escape closes the list and other keys edit the search box; when closed, the dropdown returns `false` and the key bubbles up to the screen's own bindings.

---

## 27. `onCharTypedImpl()`

```java
protected boolean onCharTypedImpl(CharacterEvent input)
```

Forwards the character to `popupHost.onCharTyped`, so typing while the list is open appends to the dropdown's search field and re-filters. Closed, the dropdown returns `false`.

---

## 28. `render()`

```java
public void render(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

Renders the Push button, the Pull button and then the popup host, which paints the closed dropdown (icon, label, arrow, and the search field when open). The override neither calls `super.render` nor renders the open list: the base implementation is bypassed, and the expanded list belongs to the later `renderPopup` pass that the host drives. The `selected` argument is ignored and `false` is passed to every child.

---

## 29. `postRenderHovered()`

```java
public void postRenderHovered(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

Forwards the hover pass to Push, Pull and the popup host so their tooltips are drawn last. The dropdown contributes its closed-state tooltip lines (options hint and soft-load hint) through its parent class.

---

## 30. `isDropdownButtonRightClick()`

```java
private boolean isDropdownButtonRightClick(MouseButtonEvent click)
```

The shared predicate for the action-menu gesture: `click.input() == RIGHT_MOUSE_BUTTON` and `isMouseOverDropdownButton((int) click.x(), (int) click.y())`. It is used by `handleModalClick` and `onMouseClickedImpl`, so the gesture behaves the same in the modal and non-modal click paths apart from the popup being closed only in the modal path.

---

## 31. `requiredWidth()`

```java
private static int requiredWidth(String pushLabel, String pullLabel, int gap, int dropdownWidth)
```

A static helper, called from the `super(...)` argument list, that sums `StringUtils.getStringWidth(pushLabel)`, `StringUtils.getStringWidth(pullLabel)`, `dropdownWidth` and two gaps, adding `+ 10` of label padding for each button. The children themselves occupy `pushWidth + gap + pullWidth + gap + dropdownWidth`, so the declared width is 20 px wider than the visible strip; the extra padding mirrors the padding malilib adds to auto-sized buttons, keeping the reported width comfortably above the content. It is static because it must run before `this` is available.
