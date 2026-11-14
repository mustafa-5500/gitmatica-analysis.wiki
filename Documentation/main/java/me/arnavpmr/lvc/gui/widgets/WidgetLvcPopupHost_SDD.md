# WidgetLvcPopupHost — Software Detailed Design

> **API Documentation:** [WidgetLvcPopupHost.md](./WidgetLvcPopupHost.md)  
> **Source File:** [WidgetLvcPopupHost.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcPopupHost.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `isOpen()`](#6-isopen)
- [7. `close()`](#7-close)
- [8. `handleModalClick()`](#8-handlemodalclick)
- [9. `renderPopup()`](#9-renderpopup)
- [10. `setPosition()`](#10-setposition)
- [11. `isMouseOver()`](#11-ismouseover)
- [12. `onMouseClickedImpl()`](#12-onmouseclickedimpl)
- [13. `onMouseDragged()`](#13-onmousedragged)
- [14. `onMouseReleasedImpl()`](#14-onmousereleasedimpl)
- [15. `onMouseScrolledImpl()`](#15-onmousescrolledimpl)
- [16. `onKeyTypedImpl()`](#16-onkeytypedimpl)
- [17. `onCharTypedImpl()`](#17-onchartypedimpl)
- [18. `render()`](#18-render)
- [19. `postRenderHovered()`](#19-postrenderhovered)


## Usage

The host is created on the client thread, once per dropdown, by `GuiLvcPanelDialog.addPopup` (which registers it with `addWidget` so the dialog's input and render passes reach it) and by `WidgetLvcBranchControls` (which forwards popup input manually through `handleModalClick`, `renderPopup`, and the drag/key/scroll hooks). It lives exactly as long as the owning screen or control bar, holds no game state, performs no I/O, and is never touched off the render thread. Its only responsibility is to keep a dropdown's popup panel interactive and to dismiss that panel when the player clicks outside it.

---

## 1. Overview

`WidgetLvcSearchableListDropdown` draws an open list panel *below* its own widget bounds. malilib screens dispatch input to registered child widgets by bounds and draw them in registration order, so a dropdown that only occupies the closed field would either lose input over its panel or have the panel painted underneath sibling widgets. `WidgetLvcPopupHost` solves both problems without duplicating dropdown state: it is a `WidgetBase` whose bounds mirror the dropdown, and every input, render, and hover hook forwards to the dropdown. `isMouseOver` additionally delegates, so the dropdown's expanded open-state hit box applies to the host.

The one piece of real policy is `handleModalClick`. While the popup is open, a click outside the dropdown closes it and returns `true` rather than falling through to the widgets behind the panel; a click inside is forwarded to the dropdown, which handles the search field, the rows, and the scrollbar. This is what makes the popup modal for host screens, and why screens use `isOpen()`/`close()` to decide whether other controls should be blurred or ignored.

The class is deliberately stateless beyond the `dropdown` reference. `setPosition` is the only method that writes through to the dropdown's geometry, and `render`/`postRenderHovered` intentionally replace the base implementation instead of calling it, so the host never draws a second copy of the dropdown.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcPopupHost.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcPopupHost.java
skinparam packageStyle rectangle

rectangle "WidgetLvcPopupHost.java" <<FileLevel>> as file_WidgetLvcPopupHost {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_WidgetLvcPopupHost {
    component "WidgetLvcPopupHost.java::<b>WidgetLvcPopupHost()</b>" <<FunctionLevel>> as m_1
    component "WidgetLvcPopupHost.java::<b>close()</b>" <<FunctionLevel>> as m_2
    component "WidgetLvcPopupHost.java::<b>handleModalClick()</b>" <<FunctionLevel>> as m_3
    component "WidgetLvcPopupHost.java::<b>isMouseOver()</b>" <<FunctionLevel>> as m_4
    component "WidgetLvcPopupHost.java::<b>isOpen()</b>" <<FunctionLevel>> as m_5
    component "WidgetLvcPopupHost.java::<b>onCharTypedImpl()</b>" <<FunctionLevel>> as m_6
    component "WidgetLvcPopupHost.java::<b>onKeyTypedImpl()</b>" <<FunctionLevel>> as m_7
    component "WidgetLvcPopupHost.java::<b>onMouseClickedImpl()</b>" <<FunctionLevel>> as m_8
    component "WidgetLvcPopupHost.java::<b>onMouseDragged()</b>" <<FunctionLevel>> as m_9
    component "WidgetLvcPopupHost.java::<b>onMouseReleasedImpl()</b>" <<FunctionLevel>> as m_10
    component "WidgetLvcPopupHost.java::<b>onMouseScrolledImpl()</b>" <<FunctionLevel>> as m_11
    component "WidgetLvcPopupHost.java::<b>postRenderHovered()</b>" <<FunctionLevel>> as m_12
    component "WidgetLvcPopupHost.java::<b>render()</b>" <<FunctionLevel>> as m_13
    component "WidgetLvcPopupHost.java::<b>renderPopup()</b>" <<FunctionLevel>> as m_14
    component "WidgetLvcPopupHost.java::<b>setPosition()</b>" <<FunctionLevel>> as m_15
  }
}

cloud "getHeight()" as ext_2
cloud "getWidth()" as ext_1
cloud "onCharTyped()" as ext_4
cloud "onKeyTyped()" as ext_5
cloud "onMouseClicked()" as ext_3
cloud "onMouseReleased()" as ext_6

m_1 --> ext_1
m_1 --> ext_2
m_2 --> m_2
m_3 <--> m_5
m_3 <--> m_4
m_3 --> ext_3
m_3 --> m_2
m_4 <--> m_4
m_5 <--> m_5
m_6 --> ext_4
m_7 --> ext_5
m_8 --> ext_3
m_9 <--> m_9
m_10 --> ext_6
m_12 --> m_12
m_13 --> m_13
m_14 --> m_14
m_15 --> m_15
@enduml
```

PlantUML sources: [light theme](WidgetLvcPopupHost_decomposition_light.puml) · [dark theme](WidgetLvcPopupHost_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui.widgets;
```

```java
import net.minecraft.client.input.CharacterEvent;
import net.minecraft.client.input.KeyEvent;
import net.minecraft.client.input.MouseButtonEvent;
import fi.dy.masa.malilib.gui.widgets.WidgetBase;
import fi.dy.masa.malilib.render.GuiContext;
```

- `CharacterEvent`  -  the typed-character payload forwarded to `dropdown.onCharTyped`.
- `KeyEvent`  -  the key payload forwarded to `dropdown.onKeyTyped`.
- `MouseButtonEvent`  -  click, drag, and release payloads forwarded to the dropdown.
- `WidgetBase`  -  the malilib widget base; supplies `setPosition`, `render`, `postRenderHovered`, and the input hooks overridden here.
- `GuiContext`  -  render context passed through to the dropdown's render and hover methods.

The class imports nothing from Minecraft's world, JGit, or the rest of Gitmatica: it is pure GUI plumbing.

---

## 3. Class Declaration

```java
public class WidgetLvcPopupHost extends WidgetBase
{
```

A non-final `WidgetBase` subclass with no interfaces. It overrides the malilib input and render hooks (`setPosition`, `isMouseOver`, `onMouseClickedImpl`, `onMouseDragged`, `onMouseReleasedImpl`, `onMouseScrolledImpl`, `onKeyTypedImpl`, `onCharTypedImpl`, `render`, `postRenderHovered`) and adds the two popup-specific entry points, `handleModalClick` and `renderPopup`.

---

## 4. Instance Fields

```java
private final WidgetLvcSearchableListDropdown<?> dropdown;
```

| Field | Type | Description |
|-------|------|-------------|
| `dropdown` | `WidgetLvcSearchableListDropdown<?>` | The wrapped dropdown; assigned once in the constructor, never reassigned, and dereferenced by every method. The wildcard means the host works with any item type without knowing it. |

---

## 5. Constructor

```java
public WidgetLvcPopupHost(WidgetLvcSearchableListDropdown<?> dropdown)
```

Copies the dropdown's current position and size into the base widget with `super(dropdown.getX(), dropdown.getY(), dropdown.getWidth(), dropdown.getHeight())`, then stores the reference. The host therefore starts aligned with the closed field and only tracks later movement through the `setPosition` override. There is no validation and no registration: the caller decides whether to add the host to a screen's widget list, and a null dropdown fails while the `super(...)` arguments are evaluated.

---

## 6. `isOpen()`

```java
public boolean isOpen()
```

Returns `this.dropdown.isOpen()`. The flag lives in the dropdown and is set by its field click, item selection, escape handling, and `close()`; the host only observes it. Screens call the method to decide whether the popup is consuming input.

---

## 7. `close()`

```java
public void close()
```

Delegates to `this.dropdown.close()`, which clears the open flag and, in the dropdown, also unfocuses and clears the search field and cancels a scrollbar drag. The host's own bounds are untouched, and a closed dropdown renders nothing from `renderPopup`.

---

## 8. `handleModalClick()`

```java
public boolean handleModalClick(MouseButtonEvent click, boolean doubleClick)
```

The modal gate, evaluated in three steps. First, if `isOpen()` is false, return `false` immediately so the caller continues normal input handling. Second, if `dropdown.isMouseOver((int) click.x(), (int) click.y())` is true — the dropdown's hit box includes the open panel — return `dropdown.onMouseClicked(click, doubleClick)` so the click reaches the dropdown. Third, otherwise the click was outside the popup: call `close()` and return `true`, consuming the click so it cannot activate a widget behind the panel. The method never propagates to `super` and does not check mouse buttons; any button outside closes the popup.

---

## 9. `renderPopup()`

```java
public void renderPopup(GuiContext ctx, int mouseX, int mouseY)
```

Calls `this.dropdown.renderPopup(ctx, mouseX, mouseY)`, which draws the open panel (background, rows, scrollbar, hovered-item tooltip) only when the dropdown is open. Host screens invoke it after ordinary widget rendering so the popup overlays siblings; the host draws nothing itself.

---

## 10. `setPosition()`

```java
public void setPosition(int x, int y)
```

Calls `super.setPosition(x, y)` and then `this.dropdown.setPosition(x, y)`, so the host's bounds and the dropdown stay coincident when a screen lays out or repositions its widgets. Moving the dropdown also repositions its internal search field through the dropdown's own override. The dropdown's size is not changed, because host and dropdown keep the same dimensions.

---

## 11. `isMouseOver()`

```java
public boolean isMouseOver(int mouseX, int mouseY)
```

Returns `this.dropdown.isMouseOver(mouseX, mouseY)`. The dropdown computes a bottom edge of `y + height` when closed and `y + height + openPanelHeight` when open, so delegating makes the host's hover region match exactly what the dropdown considers interactive. This is the key reason the host does not rely on `WidgetBase`'s stored rectangle.

---

## 12. `onMouseClickedImpl()`

```java
protected boolean onMouseClickedImpl(MouseButtonEvent click, boolean doubleClick)
```

Returns `this.dropdown.onMouseClicked(click, doubleClick)` unchanged. Every click policy — toggling the panel from the closed field, focusing the search field, selecting a row and invoking the selection consumer, starting a scrollbar drag — belongs to the dropdown. There is no host-level state to update, and the dropdown's `false` result is passed through so unhandled clicks still reach the screen.

---

## 13. `onMouseDragged()`

```java
public boolean onMouseDragged(MouseButtonEvent click, double dragXAmount, double dragYAmount)
```

Forwards to `this.dropdown.onMouseDragged(click, dragXAmount, dragYAmount)`, which keeps a scrollbar thumb drag alive after the press was consumed inside the popup and otherwise defers to the base widget. Forwarding matters because malilib routes drags to the widget that received the press, which is the host when the host is the registered widget.

---

## 14. `onMouseReleasedImpl()`

```java
public void onMouseReleasedImpl(MouseButtonEvent click)
```

Forwards to `this.dropdown.onMouseReleased(click)`, which clears the dropdown's scrollbar-dragging flag when the released button is the left button. The host has no state of its own to reset.

---

## 15. `onMouseScrolledImpl()`

```java
public boolean onMouseScrolledImpl(double mouseX, double mouseY,
                                   double horizontalAmount, double verticalAmount)
```

Forwards to `this.dropdown.onMouseScrolled(mouseX, mouseY, horizontalAmount, verticalAmount)`. The dropdown returns `false` when closed and, when open, moves the scroll offset by one row per wheel notch in the requested direction and clamps it. The host adds no gating of its own, so wheel input over a closed field propagates to the screen.

---

## 16. `onKeyTypedImpl()`

```java
protected boolean onKeyTypedImpl(KeyEvent input)
```

Forwards to `this.dropdown.onKeyTyped(input)`. When the dropdown is closed this returns `false`; when open, escape closes the popup and other keys go to the search field, with the filtered list refreshed whenever the text changes. Keyboard handling therefore keeps working even though the screen's focus target is the host.

---

## 17. `onCharTypedImpl()`

```java
protected boolean onCharTypedImpl(CharacterEvent input)
```

Forwards to `this.dropdown.onCharTyped(input)`, which appends the character to the search field while the popup is open and refreshes the filtered rows. A closed dropdown returns `false` so the character is not swallowed.

---

## 18. `render()`

```java
public void render(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

Calls `this.dropdown.render(ctx, mouseX, mouseY, selected)` and deliberately does **not** call `super.render`. The host has no visuals of its own; drawing it would duplicate the dropdown's closed-field background and border. `selected` is forwarded unchanged, although the closed field does not use it.

---

## 19. `postRenderHovered()`

```java
public void postRenderHovered(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

Forwards to `this.dropdown.postRenderHovered(...)`, which draws the closed field's tooltip when the cursor is over the button and the popup is closed. The host again skips `super`, so no host-level hover rendering occurs. The tooltip is drawn in the post-render pass specifically so it appears above the panel and its siblings.
