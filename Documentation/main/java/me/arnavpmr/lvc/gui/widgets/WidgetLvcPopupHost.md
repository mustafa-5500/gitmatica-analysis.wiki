# WidgetLvcPopupHost

> **Software Detailed Documentation:** [WidgetLvcPopupHost_SDD.md](./WidgetLvcPopupHost_SDD.md)  
> **Source File:** [WidgetLvcPopupHost.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcPopupHost.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [WidgetLvcPopupHost (Constructor)](#widgetlvcpopuphost-constructor)
- [isOpen](#isopen)
- [close](#close)
- [handleModalClick](#handlemodalclick)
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
- [See Also](#see-also)


## Usage

`WidgetLvcPopupHost` is a thin `WidgetBase` adapter that gives a [`WidgetLvcSearchableListDropdown`](WidgetLvcSearchableListDropdown.md) a normal widget identity, so a screen can register it as a child widget, route input to it, and let it swallow clicks while its popup panel is open. `GuiLvcPanelDialog.addPopup` and `WidgetLvcBranchControls` construct it around a dropdown they already own; all state stays in the dropdown, and every method here is a direct delegation. Callers must supply a non-null dropdown, because the constructor immediately reads its bounds in the `super(...)` call.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcPopupHost.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `dropdown` (`WidgetLvcSearchableListDropdown<?>`)  -  The wrapped dropdown. Assigned in the constructor, never reassigned or null-checked afterwards; the host owns no other state and does not dispose of it.

---

## WidgetLvcPopupHost (Constructor)

### Signature
```java
public WidgetLvcPopupHost(WidgetLvcSearchableListDropdown<?> dropdown)
```

### Description
Initialises the base widget with the dropdown's current bounds (`dropdown.getX()`, `getY()`, `getWidth()`, `getHeight()`) and stores the reference. The host therefore starts exactly over the closed dropdown; the open panel still draws below those bounds, which is why `isMouseOver` and `renderPopup` are overridden. A null dropdown fails with `NullPointerException` while the `super(...)` arguments are evaluated.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `dropdown` | `WidgetLvcSearchableListDropdown<?>` | Dropdown to forward to; must be non-null and already positioned. |

### Returns
`WidgetLvcPopupHost` instance.

---

## isOpen

### Signature
```java
public boolean isOpen()
```

### Description
Returns the wrapped dropdown's `isOpen()`. The flag is owned by the dropdown and flips when its field is clicked, an item is chosen, escape is pressed, or `close()` runs; the host never changes it directly.

### Parameters
None.

### Returns
`boolean`  -  `true` while the dropdown's popup panel is showing.

---

## close

### Signature
```java
public void close()
```

### Description
Calls `dropdown.close()`, which clears the dropdown's open flag and resets its dragging state and search text. It does not reposition or unregister the host; a closed popup simply renders nothing until reopened.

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
The modal click gate used by host screens. When the dropdown is closed it returns `false` without side effects, leaving the click to the normal widget chain. When it is open and the click lies inside the dropdown's hit box (closed field plus open panel), the click is forwarded to `dropdown.onMouseClicked` and that result is returned. When it is open and the click is outside, the popup is closed and the method returns `true`, so the click dismisses the popup instead of activating whatever is behind it.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Click event; `x()` and `y()` are truncated to `int` for the hit test. |
| `doubleClick` | `boolean` | Forwarded unchanged to the dropdown. |

### Returns
`boolean`  -  `false` only when the popup is closed; otherwise `true`, meaning the click was consumed.

---

## renderPopup

### Signature
```java
public void renderPopup(GuiContext ctx, int mouseX, int mouseY)
```

### Description
Forwards to `dropdown.renderPopup`, which paints the open list panel below the field only while the dropdown is open. Host screens call this after their normal widget rendering so the popup overlays other widgets.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context. |
| `mouseX` | `int` | Cursor x for row hover feedback. |
| `mouseY` | `int` | Cursor y for row hover feedback. |

### Returns
`void`

---

## setPosition

### Signature
```java
public void setPosition(int x, int y)
```

### Description
Moves the host with `super.setPosition` and then moves the dropdown to the same coordinates, keeping the two in sync when a screen repositions its widgets. The dropdown's internal search field is repositioned by its own `setPosition` override.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | New left edge, in GUI-scaled coordinates. |
| `y` | `int` | New top edge, in GUI-scaled coordinates. |

### Returns
`void`

---

## isMouseOver

### Signature
```java
public boolean isMouseOver(int mouseX, int mouseY)
```

### Description
Delegates to `dropdown.isMouseOver`, which extends the hit box past the field's bottom edge while the popup is open. This is what makes hover highlighting and the screen's widget routing cover the open panel even though the host's own stored bounds are only the closed field.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mouseX` | `int` | Cursor x. |
| `mouseY` | `int` | Cursor y. |

### Returns
`boolean`  -  `true` when the cursor is over the field or, while open, over the panel.

---

## onMouseClickedImpl

### Signature
```java
protected boolean onMouseClickedImpl(MouseButtonEvent click, boolean doubleClick)
```

### Description
Returns `dropdown.onMouseClicked(click, doubleClick)` without any local logic, so opening the panel, clicking the search field, selecting a row, and starting a scrollbar drag all behave exactly as they do on the dropdown. The dropdown returns `false` for clicks it does not use, and that value is passed straight through.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Click event forwarded verbatim. |
| `doubleClick` | `boolean` | Forwarded verbatim. |

### Returns
`boolean`  -  the dropdown's handled flag.

---

## onMouseDragged

### Signature
```java
public boolean onMouseDragged(MouseButtonEvent click, double dragXAmount, double dragYAmount)
```

### Description
Forwards the drag to `dropdown.onMouseDragged`, which keeps a scrollbar drag alive after the button was pressed inside the popup. Other drags fall through to the dropdown's own superclass behaviour.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Current drag position. |
| `dragXAmount` | `double` | Horizontal drag delta. |
| `dragYAmount` | `double` | Vertical drag delta. |

### Returns
`boolean`  -  `true` when the dropdown consumed the drag.

---

## onMouseReleasedImpl

### Signature
```java
public void onMouseReleasedImpl(MouseButtonEvent click)
```

### Description
Forwards the release to `dropdown.onMouseReleased`, which ends a scrollbar drag when the left button is released. The host itself has nothing to reset.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Release event; only its button index matters to the dropdown. |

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
Forwards wheel input to `dropdown.onMouseScrolled`, which scrolls the open list by one row and clamps the offset. A closed dropdown returns `false`, so a wheel scroll over a closed field is not consumed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mouseX` | `double` | Cursor x, unused by the dropdown's scroll logic. |
| `mouseY` | `double` | Cursor y, unused by the dropdown's scroll logic. |
| `horizontalAmount` | `double` | Horizontal scroll amount, ignored. |
| `verticalAmount` | `double` | Vertical scroll amount; positive scrolls up, negative down. |

### Returns
`boolean`  -  `true` when the popup consumed the scroll.

---

## onKeyTypedImpl

### Signature
```java
protected boolean onKeyTypedImpl(KeyEvent input)
```

### Description
Forwards the key event to `dropdown.onKeyTyped`, which closes the popup on escape and otherwise routes the key into the dropdown's search field. A closed dropdown returns `false`, leaving the key for the host screen.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `input` | `KeyEvent` | Key event with the key code and modifiers. |

### Returns
`boolean`  -  `true` when the dropdown handled the key.

---

## onCharTypedImpl

### Signature
```java
protected boolean onCharTypedImpl(CharacterEvent input)
```

### Description
Forwards the character to `dropdown.onCharTyped`, which appends it to the search field and refreshes the filtered list. A closed dropdown returns `false`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `input` | `CharacterEvent` | Typed character event. |

### Returns
`boolean`  -  `true` when the dropdown consumed the character.

---

## render

### Signature
```java
public void render(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

### Description
Draws the dropdown by calling `dropdown.render(ctx, mouseX, mouseY, selected)` and does not call `super.render`. The host itself paints nothing; its own bounds exist only so screens can position and route it.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context. |
| `mouseX` | `int` | Cursor x for hover feedback. |
| `mouseY` | `int` | Cursor y for hover feedback. |
| `selected` | `boolean` | Forwarded to the dropdown; the closed field ignores it. |

### Returns
`void`

---

## postRenderHovered

### Signature
```java
public void postRenderHovered(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

### Description
Forwards the post-render pass to `dropdown.postRenderHovered`, which draws the closed field's tooltip when the cursor hovers the button. Nothing is drawn when the popup is open or when the dropdown supplies no tooltip lines.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context. |
| `mouseX` | `int` | Cursor x. |
| `mouseY` | `int` | Cursor y. |
| `selected` | `boolean` | Forwarded to the dropdown. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [WidgetLvcPopupHost_SDD.md](./WidgetLvcPopupHost_SDD.md)
