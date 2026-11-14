# WidgetLvcBranchActionMenu

> **Software Detailed Documentation:** [WidgetLvcBranchActionMenu_SDD.md](./WidgetLvcBranchActionMenu_SDD.md)  
> **Source File:** [WidgetLvcBranchActionMenu.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcBranchActionMenu.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [WidgetLvcBranchActionMenu (Constructor)](#widgetlvcbranchactionmenu-constructor)
- [getPanelY](#getpanely)
- [onMouseClickedImpl](#onmouseclickedimpl)
- [render](#render)
- [createActionButton](#createactionbutton)
- [getActionAt](#getactionat)
- [getRequiredWidth](#getrequiredwidth)
- [getPanelHeight](#getpanelheight)
- [Action (Enum)](#action-enum)
- [label](#label)
- [See Also](#see-also)


## Usage

`WidgetLvcBranchActionMenu` is the small floating panel of branch operations (create, delete, rename, merge) that the LVC project manager opens when the player right-clicks the branch dropdown. [`GuiLvcProjectManager`](../GuiLvcProjectManager.md) constructs it in `openBranchActionMenuFromDropdown` from the dropdown's bounds and the scaled screen size, keeps it in a nullable field, renders it from `drawTextFields`, and drops it as soon as an action is chosen or the player clicks elsewhere. The constructor requires a non-null `Consumer<Action>` that receives the clicked row and forwards it to `GuiLvcProjectController.handleBranchMenuAction`; the widget itself holds no repository state and performs no Git work. Callers must pass the scaled screen dimensions, because the constructor clamps the panel into that rectangle.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcBranchActionMenu.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `ROW_HEIGHT` (`int`)  -  Height of one action row, `22` pixels.
- `ROW_GAP` (`int`)  -  Vertical gap between two rows, `4` pixels.
- `PANEL_PADDING` (`int`)  -  Inset between the panel border and its rows, `4` pixels; also used on both sides of a row button.
- `BUTTON_TOP_GAP` (`int`)  -  Gap between the bottom edge of the anchor and the top of the panel, `4` pixels.
- `SCREEN_MARGIN` (`int`)  -  Minimum distance the panel keeps from the screen edges when clamped, `10` pixels.
- `MIN_WIDTH` (`int`)  -  Lower bound for the panel width, `132` pixels; the constructor widens the panel when a translated label does not fit.
- `actionConsumer` (`Consumer<Action>`)  -  Callback invoked with the clicked `Action`. Stored as given; it is dereferenced only from `onMouseClickedImpl`, so a null consumer fails with `NullPointerException` on the first accepted click instead of at construction.

---

## WidgetLvcBranchActionMenu (Constructor)

### Signature
```java
public WidgetLvcBranchActionMenu(int anchorX, int anchorY, int anchorWidth, int anchorHeight, int screenWidth, int screenHeight,
                                 Consumer<Action> actionConsumer)
```

### Description
Calls `super(0, 0, MIN_WIDTH, getPanelHeight())`, so the widget height is fixed at the height of four `Action` rows (`108` pixels) before any anchor is known, then stores the consumer. It replaces the width with `Math.max(anchorWidth, getRequiredWidth())`, clamps `x` into `[SCREEN_MARGIN, max(SCREEN_MARGIN, screenWidth - width - SCREEN_MARGIN)]`, and delegates `y` to `getPanelY`. The `Math.max` guards keep the clamp bounds ordered for screens narrower than the panel, so `Math.clamp` never sees `min > max`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `anchorX` | `int` | Left edge of the dropdown the menu is anchored to, in GUI-scaled coordinates; the panel's preferred left edge. |
| `anchorY` | `int` | Top edge of the dropdown; the panel is placed below it. |
| `anchorWidth` | `int` | Width of the dropdown; the panel is at least this wide and wider when a label needs it. |
| `anchorHeight` | `int` | Height of the dropdown, used to offset the panel downwards. |
| `screenWidth` | `int` | Scaled screen width used for horizontal clamping. |
| `screenHeight` | `int` | Scaled screen height used for vertical clamping. |
| `actionConsumer` | `Consumer<Action>` | Receiver of the chosen `Action`; must be non-null. |

### Returns
`WidgetLvcBranchActionMenu` instance.

---

## getPanelY

### Signature
```java
private int getPanelY(int anchorY, int anchorHeight, int screenHeight)
```

### Description
Computes the preferred top edge `anchorY + anchorHeight + BUTTON_TOP_GAP` and clamps it into `[SCREEN_MARGIN, max(SCREEN_MARGIN, screenHeight - height - SCREEN_MARGIN)]`. The panel never flips above the anchor: when there is no room below the dropdown, it is pinned to the bottom margin instead. It reads `this.height`, so it must run after `super(...)` has set the height.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `anchorY` | `int` | Top edge of the dropdown. |
| `anchorHeight` | `int` | Height of the dropdown. |
| `screenHeight` | `int` | Scaled screen height used as the clamping range. |

### Returns
`int`  -  the clamped top edge of the panel.

---

## onMouseClickedImpl

### Signature
```java
protected boolean onMouseClickedImpl(MouseButtonEvent click, boolean doubleClick)
```

### Description
Resolves the row under `click.y()` with `getActionAt` and, when a row was hit, passes that `Action` to `actionConsumer`. The x coordinate is ignored because the screen routes only clicks that are already inside the panel; clicks on the padding, on a gap, or below the last row are still consumed. Always returns `true`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Click event; only its `y()` is used, and it is truncated to `int`. |
| `doubleClick` | `boolean` | Ignored; every click on a row selects that row. |

### Returns
`boolean`  -  always `true`, marking the click as handled.

---

## render

### Signature
```java
public void render(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

### Description
Calls `super.render`, draws the panel background and border (`0xF0101010` fill, `0xFFE0E0E0` outline) over the widget rectangle, then walks `Action.values()` and draws one `ButtonGeneric` per row, advancing `y` by `ROW_HEIGHT + ROW_GAP`. The buttons are recreated on every frame and have no action listeners, so their hover highlight is visual only and hit testing is done by `getActionAt`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context forwarded to the base widget, the box and the buttons. |
| `mouseX` | `int` | Cursor x, used for each button's hover state. |
| `mouseY` | `int` | Cursor y, used for each button's hover state. |
| `selected` | `boolean` | Passed to `super.render`; the panel does not use it. |

### Returns
`void`

---

## createActionButton

### Signature
```java
private ButtonGeneric createActionButton(Action action, int y)
```

### Description
Builds the display-only button for one row at `x + PANEL_PADDING` with width `width - PANEL_PADDING * 2`, height `ROW_HEIGHT`, the translated `action.label()` as text, and a `null` `IGuiIcon`. The icon argument is cast to `IGuiIcon` to select the overload that takes text plus an optional icon, and no listener is attached because the panel resolves clicks itself.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `action` | `Action` | Row whose label is drawn. |
| `y` | `int` | Vertical position of the button, in GUI-scaled coordinates. |

### Returns
`ButtonGeneric`  -  a button positioned for that row, created fresh on each call.

---

## getActionAt

### Signature
```java
private Action getActionAt(int mouseY)
```

### Description
Walks `Action.values()` in declaration order using the same `ROW_HEIGHT`/`ROW_GAP` stride as `render` and returns the action whose row satisfies `mouseY >= y && mouseY < y + ROW_HEIGHT`. Only the vertical axis is considered; a cursor in a gap, on the padding, or below the last row yields `null`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mouseY` | `int` | Cursor y in GUI-scaled coordinates, already truncated to `int` by the caller. |

### Returns
`Action`  -  the row under the cursor, or `null` when the cursor is not on a row.

---

## getRequiredWidth

### Signature
```java
private int getRequiredWidth()
```

### Description
Starts from `MIN_WIDTH` and takes the maximum of `getStringWidth(action.label()) + PANEL_PADDING * 2 + 12` over every `Action`. The extra `12` pixels reserve room for the button's internal label padding, so a translated label is not clipped by the panel border. The result is measured once, in the constructor, and is not recomputed when the language changes.

### Parameters
None.

### Returns
`int`  -  the narrowest width that fits every action label.

---

## getPanelHeight

### Signature
```java
private static int getPanelHeight()
```

### Description
Returns `PANEL_PADDING * 2 + Action.values().length * ROW_HEIGHT + (Action.values().length - 1) * ROW_GAP`, which is `108` pixels for the current four constants. It is static and reads only the enum, so it is evaluated before any instance state exists and is called from the constructor's `super(...)` argument.

### Parameters
None.

### Returns
`int`  -  the fixed panel height for all `Action` constants.

---

## Action (Enum)

### Signature
```java
public enum Action
```

### Description
The set of branch operations the menu offers, one constant per row. Each constant carries the translation key returned by `label()`; the keys follow the `gitmatica.gui.button.lvc_project.branch_action_*` scheme and are resolved by malilib. `GuiLvcProjectController.handleBranchMenuAction` switches over these constants to prompt for the corresponding branch operation.

| Constant | Translation key |
|----------|-----------------|
| `CREATE` | `gitmatica.gui.button.lvc_project.branch_action_create` |
| `DELETE` | `gitmatica.gui.button.lvc_project.branch_action_delete` |
| `RENAME` | `gitmatica.gui.button.lvc_project.branch_action_rename` |
| `MERGE` | `gitmatica.gui.button.lvc_project.branch_action_merge` |

### Parameters
None.

### Returns
`Action`  -  the enum type; the enum's declared `Action(String translationKey)` constructor stores the key supplied by each constant.

---

## label

### Signature
```java
public String label()
```

### Description
Returns `StringUtils.translate(translationKey)`, resolving the constant's key through malilib's active language table. It is called by `createActionButton` on every frame and by `getRequiredWidth` at construction, so the rendered text and the measured width can differ if the language changes after the panel was built.

### Parameters
None.

### Returns
`String`  -  the translated action label.

---

## See Also

- **Software Detailed Design:** [WidgetLvcBranchActionMenu_SDD.md](./WidgetLvcBranchActionMenu_SDD.md)
