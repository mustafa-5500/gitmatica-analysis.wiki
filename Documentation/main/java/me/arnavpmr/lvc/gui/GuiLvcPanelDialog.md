# GuiLvcPanelDialog

> **Software Detailed Documentation:** [GuiLvcPanelDialog_SDD.md](./GuiLvcPanelDialog_SDD.md)  
> **Source File:** [GuiLvcPanelDialog.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcPanelDialog.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [GuiLvcPanelDialog (Constructor)](#guilvcpaneldialog-constructor)
- [drawWidgets](#drawwidgets)
- [drawButtons](#drawbuttons)
- [drawTitle](#drawtitle)
- [drawContents](#drawcontents)
- [onMouseClicked](#onmouseclicked)
- [titleOffsetY](#titleoffsety)
- [buttonMouseX](#buttonmousex)
- [buttonMouseY](#buttonmousey)
- [addPopup](#addpopup)
- [handlePopupClick](#handlepopupclick)
- [isPopupOpen](#ispopupopen)
- [drawPanelContents](#drawpanelcontents)
- [drawPanelWidgets](#drawpanelwidgets)
- [drawPanelForeground](#drawpanelforeground)
- [See Also](#see-also)


## Usage

`GuiLvcPanelDialog` is the common base for the small Gitmatica dialogs that render one outlined, centred panel over a dimmed copy of their parent screen: notices, warning confirmations, merge-conflict choices, recovery prompts, and the branch/version dialogs. Subclasses are constructed with the parent `Screen`, a translation key for the title, and a width/height/padding triple, then populate the panel from `initGui` using `addButton`, `addWidget`, and `addPopup`. Subclasses cannot override `drawWidgets`, `drawButtons`, or `drawTitle` because they are `final` and intentionally empty; the render order is owned by `drawContents`.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcPanelDialog.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/GuiLvcPanelDialog.java
skinparam packageStyle rectangle

rectangle "GuiLvcPanelDialog.java" <<FileLevel>> as file_GuiLvcPanelDialog {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GuiLvcPanelDialog {
    component "GuiLvcPanelDialog.java::<b>GuiLvcPanelDialog()</b>" <<FunctionLevel>> as m_1
    component "GuiLvcPanelDialog.java::<b>addPopup()</b>" <<FunctionLevel>> as m_2
    component "GuiLvcPanelDialog.java::<b>buttonMouseX()</b>" <<FunctionLevel>> as m_3
    component "GuiLvcPanelDialog.java::<b>buttonMouseY()</b>" <<FunctionLevel>> as m_4
    component "GuiLvcPanelDialog.java::<b>drawButtons()</b>" <<FunctionLevel>> as m_5
    component "GuiLvcPanelDialog.java::<b>drawContents()</b>" <<FunctionLevel>> as m_6
    component "GuiLvcPanelDialog.java::<b>drawPanelContents()</b>" <<FunctionLevel>> as m_7
    component "GuiLvcPanelDialog.java::<b>drawPanelForeground()</b>" <<FunctionLevel>> as m_8
    component "GuiLvcPanelDialog.java::<b>drawPanelWidgets()</b>" <<FunctionLevel>> as m_9
    component "GuiLvcPanelDialog.java::<b>drawTitle()</b>" <<FunctionLevel>> as m_10
    component "GuiLvcPanelDialog.java::<b>drawWidgets()</b>" <<FunctionLevel>> as m_11
    component "GuiLvcPanelDialog.java::<b>handlePopupClick()</b>" <<FunctionLevel>> as m_12
    component "GuiLvcPanelDialog.java::<b>isPopupOpen()</b>" <<FunctionLevel>> as m_13
    component "GuiLvcPanelDialog.java::<b>onMouseClicked()</b>" <<FunctionLevel>> as m_14
    component "GuiLvcPanelDialog.java::<b>titleOffsetY()</b>" <<FunctionLevel>> as m_15
  }
}

cloud "WidgetLvcPopupHost()" as ext_1
cloud "handleModalClick()" as ext_3
cloud "isOpen()" as ext_4
cloud "renderPopup()" as ext_2

m_2 --> ext_1
m_3 <--> m_13
m_4 <--> m_13
m_6 <--> m_15
m_6 --> m_7
m_6 --> m_11
m_6 --> m_9
m_6 --> m_5
m_6 <--> m_3
m_6 <--> m_4
m_6 --> m_8
m_6 --> ext_2
m_12 --> ext_3
m_13 --> ext_4
m_14 <--> m_12
m_14 <--> m_14
@enduml
```

PlantUML sources: [light theme](GuiLvcPanelDialog_decomposition_light.puml) · [dark theme](GuiLvcPanelDialog_decomposition_dark.puml)

---

## Fields

- `BACKGROUND_MOUSE` (`int`)  -  `Integer.MIN_VALUE`; sentinel mouse coordinate passed to the parent screen's render-state extraction and to button hover checks while a popup is open, so no widget reacts to the real cursor.
- `PANEL_BACKGROUND_COLOR` (`int`)  -  `0xE0000000`; translucent black fill of the dialog panel.
- `panelPadding` (`int`)  -  Horizontal and vertical inset, in pixels, used for the title and exposed to subclasses for their own content.
- `popupHost` (`@Nullable WidgetLvcPopupHost`)  -  Widget wrapper that renders and routes input to an embedded searchable-list dropdown; `null` until `addPopup` is called.

---

## GuiLvcPanelDialog (Constructor)

### Signature
```java
protected GuiLvcPanelDialog(Screen parent, String titleKey, int width, int height, int padding)
```

### Description
Stores `padding` in `panelPadding`, sets the parent screen, resolves the title through `StringUtils.translate(titleKey)`, disables the title hierarchy, and applies the requested size with `setWidthAndHeight`. Position defaults are not set here; subclasses normally call `centerOnScreen()` from `initGui` after they know the wrapped message height.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `parent` | `Screen` | Screen rendered behind the panel; may be `null`, in which case no backdrop is drawn. |
| `titleKey` | `String` | Translation key resolved once in the constructor. |
| `width` | `int` | Initial panel width in pixels. |
| `height` | `int` | Initial panel height in pixels, typically a minimum that `initGui` grows. |
| `padding` | `int` | Content inset in pixels, retained in `panelPadding`. |

### Returns
`GuiLvcPanelDialog` instance.

---

## drawWidgets

### Signature
```java
protected final void drawWidgets(GuiContext ctx, int mouseX, int mouseY)
```

### Description
Empty `final` override that suppresses malilib's standalone widget pass. Widget rendering is performed inside `drawContents` via the `super.drawWidgets` call, which keeps the dialog's widgets behind its foreground decorations and inside the panel geometry.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context supplied by malilib. |
| `mouseX` | `int` | Cursor X in screen space. |
| `mouseY` | `int` | Cursor Y in screen space. |

### Returns
`void`

---

## drawButtons

### Signature
```java
protected final void drawButtons(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

### Description
Empty `final` override that suppresses the default button pass; buttons added with `addButton` are drawn by `drawContents` through `super.drawButtons`, using coordinates that are neutralized while a popup is open.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context supplied by malilib. |
| `mouseX` | `int` | Cursor X in screen space. |
| `mouseY` | `int` | Cursor Y in screen space. |
| `partialTicks` | `float` | Frame interpolation factor. |

### Returns
`void`

---

## drawTitle

### Signature
```java
protected final void drawTitle(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

### Description
Empty `final` override; panel dialogs draw their title themselves inside the outlined popup in `drawContents`, so the default malilib title is suppressed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context supplied by malilib. |
| `mouseX` | `int` | Cursor X in screen space. |
| `mouseY` | `int` | Cursor Y in screen space. |
| `partialTicks` | `float` | Frame interpolation factor. |

### Returns
`void`

---

## drawContents

### Signature
```java
protected final void drawContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

### Description
Owns the complete panel render order: it asks the parent screen to extract its render state into `ctx.getGuiGraphics()` with `BACKGROUND_MOUSE` coordinates when a parent exists, draws the outlined box with `PANEL_BACKGROUND_COLOR` and `COLOR_HORIZONTAL_BAR`, draws the title in `COLOR_WHITE` at `dialogLeft + panelPadding`, then calls `drawPanelContents`, `super.drawWidgets`, `drawPanelWidgets`, `super.drawButtons` (with popup-aware mouse coordinates), and `drawPanelForeground`. If a popup host exists, its popup is rendered last so it overlays the panel.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context supplied by malilib. |
| `mouseX` | `int` | Cursor X in screen space. |
| `mouseY` | `int` | Cursor Y in screen space. |
| `partialTicks` | `float` | Frame interpolation factor. |

### Returns
`void`

---

## onMouseClicked

### Signature
```java
public boolean onMouseClicked(MouseButtonEvent click, boolean doubleClick)
```

### Description
Gives the popup host first refusal on the click; when a popup is open, a click inside the dropdown is routed to it and a click outside closes it and is reported as handled. Otherwise the click falls through to the normal malilib handling.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Button, position, and modifiers of the click. |
| `doubleClick` | `boolean` | Whether malilib classified the click as part of a double click. |

### Returns
`boolean`  -  `true` when the popup consumed the click or the base class handled it.

---

## titleOffsetY

### Signature
```java
protected int titleOffsetY()
```

### Description
Returns the vertical offset of the title draw position from `dialogTop`; the default is `6` and subclasses override it when their panel needs extra room above the title.

### Parameters
None.

### Returns
`int`  -  title offset in pixels.

---

## buttonMouseX

### Signature
```java
protected int buttonMouseX(int mouseX)
```

### Description
Returns `BACKGROUND_MOUSE` while a popup is open so buttons do not highlight under the cursor, otherwise the real X coordinate. Overridable for dialogs that need a different hit-test policy.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mouseX` | `int` | Real cursor X in screen space. |

### Returns
`int`  -  X coordinate passed to the button render pass.

---

## buttonMouseY

### Signature
```java
protected int buttonMouseY(int mouseY)
```

### Description
Returns `BACKGROUND_MOUSE` while a popup is open so buttons do not highlight under the cursor, otherwise the real Y coordinate.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `mouseY` | `int` | Real cursor Y in screen space. |

### Returns
`int`  -  Y coordinate passed to the button render pass.

---

## addPopup

### Signature
```java
protected final <T extends WidgetLvcSearchableListDropdown<?>> T addPopup(T popup)
```

### Description
Registers a searchable-list dropdown as the dialog's modal popup by wrapping it in a `WidgetLvcPopupHost` and adding that wrapper as a widget. The host is stored in `popupHost`, so calling it twice replaces the previous host rather than supporting multiple popups.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `popup` | `T` | Dropdown to host; already positioned and sized by the caller. |

### Returns
`T`  -  the same popup instance, for chaining.

---

## handlePopupClick

### Signature
```java
protected final boolean handlePopupClick(MouseButtonEvent click, boolean doubleClick)
```

### Description
Delegates to `WidgetLvcPopupHost.handleModalClick` when a popup host exists; returns `false` when no host is registered so the caller can continue with normal click handling.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Button, position, and modifiers of the click. |
| `doubleClick` | `boolean` | Whether malilib classified the click as part of a double click. |

### Returns
`boolean`  -  `true` when the popup processed the click or was closed by it.

---

## isPopupOpen

### Signature
```java
protected final boolean isPopupOpen()
```

### Description
Reports whether the registered popup host's dropdown is currently open; used by `buttonMouseX` and `buttonMouseY` to suspend button hover.

### Parameters
None.

### Returns
`boolean`  -  `true` when a host exists and its dropdown is open.

---

## drawPanelContents

### Signature
```java
protected void drawPanelContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

### Description
Extension hook invoked after the panel background and title, before widgets and buttons; the base implementation is empty. Subclasses draw their message text here.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context supplied by malilib. |
| `mouseX` | `int` | Cursor X in screen space. |
| `mouseY` | `int` | Cursor Y in screen space. |
| `partialTicks` | `float` | Frame interpolation factor. |

### Returns
`void`

---

## drawPanelWidgets

### Signature
```java
protected void drawPanelWidgets(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

### Description
Extension hook invoked after the standard widget pass, before buttons; the base implementation is empty. Subclasses use it for decorations that must sit above widgets but below buttons.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context supplied by malilib. |
| `mouseX` | `int` | Cursor X in screen space. |
| `mouseY` | `int` | Cursor Y in screen space. |
| `partialTicks` | `float` | Frame interpolation factor. |

### Returns
`void`

---

## drawPanelForeground

### Signature
```java
protected void drawPanelForeground(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

### Description
Extension hook invoked after buttons and before the popup; the base implementation is empty. Subclasses use it for content that must overlay every other panel element.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context supplied by malilib. |
| `mouseX` | `int` | Cursor X in screen space. |
| `mouseY` | `int` | Cursor Y in screen space. |
| `partialTicks` | `float` | Frame interpolation factor. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [GuiLvcPanelDialog_SDD.md](./GuiLvcPanelDialog_SDD.md)
