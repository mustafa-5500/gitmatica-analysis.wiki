# WidgetLvcBranchActionMenu — Software Detailed Design

> **API Documentation:** [WidgetLvcBranchActionMenu.md](./WidgetLvcBranchActionMenu.md)  
> **Source File:** [WidgetLvcBranchActionMenu.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcBranchActionMenu.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `getPanelY()`](#6-getpanely)
- [7. `onMouseClickedImpl()`](#7-onmouseclickedimpl)
- [8. `render()`](#8-render)
- [9. `createActionButton()`](#9-createactionbutton)
- [10. `getActionAt()`](#10-getactionat)
- [11. `getRequiredWidth()`](#11-getrequiredwidth)
- [12. `getPanelHeight()`](#12-getpanelheight)
- [13. `Action` (enum)](#13-action-enum)
- [14. `label()` (Action)](#14-label-action)


## Usage

The panel is created on the client thread by [`GuiLvcProjectManager`](../GuiLvcProjectManager.md) inside `openBranchActionMenuFromDropdown`, which runs when the player right-clicks the branch dropdown of the LVC project manager. The screen stores it in its nullable `branchActionMenu` field, renders it from `drawTextFields` after the dropdown popup, and forwards clicks to it from `onMouseClicked` while the field is set. Its lifetime is one menu opening: `closeBranchActionMenu` nulls the field when an action is dispatched or when the player clicks outside the panel and outside the dropdown button. No Git work, task scheduling, or world access happens here, so no epoch or tick-thread guard is involved.

---

## 1. Overview

`WidgetLvcBranchActionMenu` is a self-contained floating context menu for branch operations. Litematica's malilib does not provide a context menu, so Gitmatica draws one itself: the panel is anchored below the branch dropdown, clamped inside the scaled screen, and contains one row per `Action` constant. The widget owns only its geometry and the callback; the actual branch prompts and JGit operations belong to `GuiLvcProjectController.handleBranchMenuAction`, which the screen passes in as the consumer.

The design keeps rendering and hit testing on the same row arithmetic. `render` and `getActionAt` both start at `y + PANEL_PADDING` and advance by `ROW_HEIGHT + ROW_GAP` over `Action.values()`, so the visible row and the clickable row cannot drift when constants are added or reordered. The panel height is computed from the enum inside the constructor, which means the widget is laid out once and never re-laid out: language changes affect label text on the next frame but not the panel's width or the button row positions.

Nested types:

- `Action`  -  public enum of the four branch operations, in menu order: `CREATE`, `DELETE`, `RENAME`, `MERGE`. Each constant stores a translation key and exposes it as text through `label()`.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcBranchActionMenu.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcBranchActionMenu.java
skinparam packageStyle rectangle

rectangle "WidgetLvcBranchActionMenu.java" <<FileLevel>> as file_WidgetLvcBranchActionMenu {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_WidgetLvcBranchActionMenu {
    component "WidgetLvcBranchActionMenu.java::<b>WidgetLvcBranchActionMenu()</b>" <<FunctionLevel>> as m_1
    component "WidgetLvcBranchActionMenu.java::<b>createActionButton()</b>" <<FunctionLevel>> as m_2
    component "WidgetLvcBranchActionMenu.java::<b>getActionAt()</b>" <<FunctionLevel>> as m_3
    component "WidgetLvcBranchActionMenu.java::<b>getPanelHeight()</b>" <<FunctionLevel>> as m_4
    component "WidgetLvcBranchActionMenu.java::<b>getPanelY()</b>" <<FunctionLevel>> as m_5
    component "WidgetLvcBranchActionMenu.java::<b>getRequiredWidth()</b>" <<FunctionLevel>> as m_6
    component "WidgetLvcBranchActionMenu.java::<b>label()</b>" <<FunctionLevel>> as m_7
    component "WidgetLvcBranchActionMenu.java::<b>onMouseClickedImpl()</b>" <<FunctionLevel>> as m_8
    component "WidgetLvcBranchActionMenu.java::<b>render()</b>" <<FunctionLevel>> as m_9
  }
}

cloud "accept()" as ext_2
cloud "clamp()" as ext_1
cloud "isMouseOver()" as ext_3

m_1 <--> m_4
m_1 <--> m_6
m_1 --> ext_1
m_1 <--> m_5
m_2 <--> m_7
m_5 --> ext_1
m_6 <--> m_7
m_8 <--> m_3
m_8 --> ext_2
m_9 --> m_9
m_9 <--> m_2
m_9 --> ext_3
@enduml
```

PlantUML sources: [light theme](WidgetLvcBranchActionMenu_decomposition_light.puml) · [dark theme](WidgetLvcBranchActionMenu_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui.widgets;
```

```java
import java.util.function.Consumer;
import net.minecraft.client.input.MouseButtonEvent;
import fi.dy.masa.malilib.gui.button.ButtonGeneric;
import fi.dy.masa.malilib.gui.interfaces.IGuiIcon;
import fi.dy.masa.malilib.gui.widgets.WidgetBase;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.render.RenderUtils;
import fi.dy.masa.malilib.util.StringUtils;
```

- `java.util.function.Consumer`  -  the `actionConsumer` field type.
- `MouseButtonEvent`  -  the click record whose `y()` selects a row.
- `ButtonGeneric`  -  the per-row label button drawn by `render`.
- `IGuiIcon`  -  cast target that selects the `ButtonGeneric` overload taking text plus an optional icon.
- `WidgetBase`  -  base widget supplying bounds, `getStringWidth`, `render` and input plumbing.
- `GuiContext` / `RenderUtils`  -  the render context and the outlined-box helper for the panel background.
- `StringUtils`  -  translation of the `Action` labels.

---

## 3. Class Declaration

```java
public class WidgetLvcBranchActionMenu extends WidgetBase
{
```

A non-final `WidgetBase` subclass with no interfaces. It overrides `onMouseClickedImpl` and `render` from malilib and adds the layout helpers as private methods; the only extension point is the public nested `Action` enum, which the controller switches over.

---

## 4. Instance Fields

```java
private static final int ROW_HEIGHT;
private static final int ROW_GAP;
private static final int PANEL_PADDING;
private static final int BUTTON_TOP_GAP;
private static final int SCREEN_MARGIN;
private static final int MIN_WIDTH;
private final Consumer<Action> actionConsumer;
```

| Field | Type | Description |
|-------|------|-------------|
| `ROW_HEIGHT` | `int` | `22`; height of every action row, shared by rendering and hit testing. |
| `ROW_GAP` | `int` | `4`; vertical spacing between rows. |
| `PANEL_PADDING` | `int` | `4`; border inset and horizontal button inset. |
| `BUTTON_TOP_GAP` | `int` | `4`; vertical offset between the anchor's bottom edge and the panel. |
| `SCREEN_MARGIN` | `int` | `10`; clamping margin against the screen edges. |
| `MIN_WIDTH` | `int` | `132`; minimum panel width before label measurement. |
| `actionConsumer` | `Consumer<Action>` | Screen-supplied callback, assigned once in the constructor and only read by `onMouseClickedImpl`. Never reassigned and never null-checked. |

---

## 5. Constructor

```java
public WidgetLvcBranchActionMenu(int anchorX, int anchorY, int anchorWidth, int anchorHeight, int screenWidth, int screenHeight,
                                 Consumer<Action> actionConsumer)
```

Initialisation is order-sensitive. The `super(0, 0, MIN_WIDTH, getPanelHeight())` call sets the bounds and the final height from the enum count, so `this.height` is available when `getPanelY` later reads it. The consumer is stored next, the width is overwritten with `Math.max(anchorWidth, getRequiredWidth())` (the translation and font metrics used there depend only on `Action`, not on the consumer), and finally `x` and `y` are clamped into the screen. Both clamps use `Math.max(SCREEN_MARGIN, ...)` to build the upper bound, which keeps `min <= max` so `Math.clamp` does not throw on small screens. There are no side effects on the dropdown or the screen, and no validation of the anchor or screen values beyond the clamps.

---

## 6. `getPanelY()`

```java
private int getPanelY(int anchorY, int anchorHeight, int screenHeight)
```

Computes the preferred panel top as `anchorY + anchorHeight + BUTTON_TOP_GAP` and returns `Math.clamp(yBelow, SCREEN_MARGIN, Math.max(SCREEN_MARGIN, screenHeight - this.height - SCREEN_MARGIN))`. The panel is only ever placed below the anchor; when the dropdown sits near the bottom of the screen the clamp pins the panel to the bottom margin, which can overlap the dropdown. The method mutates nothing and reads only `this.height`, so it is a pure function of its arguments and the already-initialised widget height.

---

## 7. `onMouseClickedImpl()`

```java
protected boolean onMouseClickedImpl(MouseButtonEvent click, boolean doubleClick)
```

Casts `click.y()` to `int`, resolves the row through `getActionAt`, and calls `this.actionConsumer.accept(action)` when a row matched. It deliberately ignores `click.x()` and `doubleClick`: the caller has already decided the click belongs to the panel, so horizontal position needs no second check and a double-click is treated as two single clicks. The method always returns `true`, which means clicks on padding, gaps, or the empty area below the rows are swallowed rather than passed on; an exception thrown by the consumer propagates to the screen's input loop.

---

## 8. `render()`

```java
public void render(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

Calls `super.render` first, then paints the panel with `RenderUtils.drawOutlinedBox(ctx, this.x, this.y, this.width, this.height, 0xF0101010, 0xFFE0E0E0)` so rows sit on an opaque fill with a light border. It walks `Action.values()` starting at `this.y + PANEL_PADDING`, builds a button with `createActionButton` for the current row, renders it with `button.isMouseOver(mouseX, mouseY)` as the hover flag, and advances by `ROW_HEIGHT + ROW_GAP`. The buttons are transient: they are allocated per frame, carry no listeners, and are never registered with the screen, so they cannot consume input — the panel's own `onMouseClickedImpl` is the only click path.

---

## 9. `createActionButton()`

```java
private ButtonGeneric createActionButton(Action action, int y)
```

Returns `new ButtonGeneric(this.x + PANEL_PADDING, y, this.width - PANEL_PADDING * 2, ROW_HEIGHT, action.label(), (IGuiIcon) null)`. The `IGuiIcon` cast disambiguates the `ButtonGeneric` overload that takes text plus an optional icon. No action listener is attached because the button is a drawing surface only; a `null` action fails at `action.label()` when the arguments are evaluated. The button's width is derived from the panel width, not from its own label, so long labels are clipped by the button rather than widening the panel.

---

## 10. `getActionAt()`

```java
private Action getActionAt(int mouseY)
```

Starts at `y = this.y + PANEL_PADDING` and iterates `Action.values()` in declaration order, returning the constant when `mouseY >= y && mouseY < y + ROW_HEIGHT` and otherwise advancing `y` by `ROW_HEIGHT + ROW_GAP`. Because it mirrors `render`'s stride exactly, a row cannot be drawn in one place and hit-tested in another. A cursor on a gap, inside the border padding, or below the last row returns `null`; negative y offsets behave the same way because the first comparison simply fails.

---

## 11. `getRequiredWidth()`

```java
private int getRequiredWidth()
```

Accumulates the widest `getStringWidth(action.label()) + PANEL_PADDING * 2 + 12` over all `Action` constants, seeded with `MIN_WIDTH`. The `12` pixels cover the button's internal label padding so the translated text is not clipped once the panel width is used to size the buttons. The measurement uses the widget's font metrics at construction time and is not repeated, so a later language change can leave the panel narrower than the new labels.

---

## 12. `getPanelHeight()`

```java
private static int getPanelHeight()
```

Returns `PANEL_PADDING * 2 + Action.values().length * ROW_HEIGHT + (Action.values().length - 1) * ROW_GAP`: `8 + 4 * 22 + 3 * 4 = 108` pixels today. Being static, it can be evaluated before the instance exists, which is exactly how it is used as the `super(...)` height argument. Adding an `Action` constant automatically grows the panel; nothing else in the class hard-codes the row count.

---

## 13. `Action` (enum)

```java
public enum Action
{
    CREATE("gitmatica.gui.button.lvc_project.branch_action_create"),
    DELETE("gitmatica.gui.button.lvc_project.branch_action_delete"),
    RENAME("gitmatica.gui.button.lvc_project.branch_action_rename"),
    MERGE("gitmatica.gui.button.lvc_project.branch_action_merge");
}
```

Public nested enum of the four branch operations. Declaration order is menu order and therefore also the order used by `render`, `getActionAt`, `getRequiredWidth`, and `getPanelHeight`, so reordering the constants reorders the menu. The constructor `Action(String translationKey)` stores the key in the private `translationKey` field; there is no default and no lookup table, so each constant's key is the literal shown above.

| Constant | Translation key |
|----------|-----------------|
| `CREATE` | `gitmatica.gui.button.lvc_project.branch_action_create` |
| `DELETE` | `gitmatica.gui.button.lvc_project.branch_action_delete` |
| `RENAME` | `gitmatica.gui.button.lvc_project.branch_action_rename` |
| `MERGE` | `gitmatica.gui.button.lvc_project.branch_action_merge` |

---

## 14. `label()` (Action)

```java
public String label()
```

Returns `StringUtils.translate(this.translationKey)` through malilib's active language table. It is the only reader of `translationKey` and is called from `createActionButton` during every frame's render pass and from `getRequiredWidth` once at construction. Because the panel width was frozen from the construction-time measurement, a language switch changes the drawn text immediately but not the layout.
