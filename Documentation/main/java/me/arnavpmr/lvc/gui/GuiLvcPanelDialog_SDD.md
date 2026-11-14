# GuiLvcPanelDialog — Software Detailed Design

> **API Documentation:** [GuiLvcPanelDialog.md](./GuiLvcPanelDialog.md)  
> **Source File:** [GuiLvcPanelDialog.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcPanelDialog.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `drawWidgets()`](#6-drawwidgets)
- [7. `drawButtons()`](#7-drawbuttons)
- [8. `drawTitle()`](#8-drawtitle)
- [9. `drawContents()`](#9-drawcontents)
- [10. `onMouseClicked()`](#10-onmouseclicked)
- [11. `titleOffsetY()`](#11-titleoffsety)
- [12. `buttonMouseX()`](#12-buttonmousex)
- [13. `buttonMouseY()`](#13-buttonmousey)
- [14. `addPopup()`](#14-addpopup)
- [15. `handlePopupClick()`](#15-handlepopupclick)
- [16. `isPopupOpen()`](#16-ispopupopen)
- [17. `drawPanelContents()`](#17-drawpanelcontents)
- [18. `drawPanelWidgets()`](#18-drawpanelwidgets)
- [19. `drawPanelForeground()`](#19-drawpanelforeground)


## Usage

The small confirmation, notice, merge-resolution, recovery, and branch/version dialogs extend `GuiLvcPanelDialog`, and each one is opened with `GuiBase.openGui(...)` from the GUI thread after a workflow decides that a prompt is required. The base class supplies the lifecycle-independent parts: backdrop rendering of the parent screen, the outlined panel and title, the popup hook, and extension points that subclasses fill in `initGui` and the `drawPanel*` methods. It holds no repository state and does not schedule tasks; subclasses keep their own callbacks and close themselves with `closeGui(true)`.

---

## 1. Overview

`GuiLvcPanelDialog` exists so that the mod's dialogs look and behave identically without each one re-implementing malilib's rendering pipeline. `GuiDialogBase` normally draws the title, widgets, and buttons from separate hooks; the panel dialog makes those hooks `final` and empty and instead sequences the whole frame inside `drawContents`. That gives subclasses a stable order: parent backdrop, panel box, title, subclass contents, malilib widgets, subclass widget decorations, buttons, subclass foreground, and finally the optional dropdown popup.

The second responsibility is modal popup handling. `addPopup` wraps a `WidgetLvcSearchableListDropdown` in a `WidgetLvcPopupHost` and registers it as a single widget; while the dropdown is open, `handlePopupClick` routes clicks to it and `buttonMouseX`/`buttonMouseY` feed `Integer.MIN_VALUE` into the button pass so underlying buttons do not highlight, and a click outside the dropdown closes it. The class also protects the parent screen: the backdrop is rendered with `BACKGROUND_MOUSE` coordinates so its widgets never receive hover from the real cursor.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcPanelDialog.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import net.minecraft.client.gui.screens.Screen;
import net.minecraft.client.input.MouseButtonEvent;
import javax.annotation.Nullable;

import me.arnavpmr.lvc.gui.widgets.WidgetLvcPopupHost;
import me.arnavpmr.lvc.gui.widgets.WidgetLvcSearchableListDropdown;

import fi.dy.masa.malilib.gui.GuiDialogBase;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.render.RenderUtils;
import fi.dy.masa.malilib.util.StringUtils;
```

- Minecraft screen/input (`Screen`, `MouseButtonEvent`)  -  parent screen type and click payload.
- `javax.annotation.Nullable`  -  marks the optional popup host field.
- LVC widgets (`WidgetLvcPopupHost`, `WidgetLvcSearchableListDropdown`)  -  the modal dropdown wrapper and its interface bound.
- malilib (`GuiDialogBase`, `GuiContext`, `RenderUtils`, `StringUtils`)  -  base dialog, render context, outlined-box drawing, and title translation.

---

## 3. Class Declaration

```java
abstract class GuiLvcPanelDialog extends GuiDialogBase
{
```

Package-private and abstract: it is not a screen in its own right and is only extendable by dialogs in `me.arnavpmr.lvc.gui`, while inheriting malilib's screen lifecycle, element lists, button helpers, and `closeGui` from `GuiDialogBase`.

---

## 4. Instance Fields

```java
protected static final int BACKGROUND_MOUSE;
protected static final int PANEL_BACKGROUND_COLOR;
protected final int panelPadding;
@Nullable private WidgetLvcPopupHost popupHost;
```

| Field | Type | Description |
|-------|------|-------------|
| `BACKGROUND_MOUSE` | `int` | `Integer.MIN_VALUE` sentinel; used for the parent backdrop render state and for button hover suppression while a popup is open. |
| `PANEL_BACKGROUND_COLOR` | `int` | `0xE0000000`, the translucent panel fill passed to `drawOutlinedBox`. |
| `panelPadding` | `int` | Content inset assigned once by the constructor from the `padding` argument; read by the title draw and by subclasses. |
| `popupHost` | `@Nullable WidgetLvcPopupHost` | The single modal popup wrapper, created by `addPopup` and `null` until then. |

---

## 5. Constructor

```java
protected GuiLvcPanelDialog(Screen parent, String titleKey, int width, int height, int padding)
```

Assigns `panelPadding` first, then registers the parent with `setParent`, resolves the title through `StringUtils.translate(titleKey)` into the inherited `title` field, sets `useTitleHierarchy = false` so no breadcrumb is appended, and applies the size with `setWidthAndHeight`. It performs no validation of `parent` or `padding`; subclasses are responsible for passing a sane minimum height because `initGui` typically recomputes it.

---

## 6. `drawWidgets()`

```java
protected final void drawWidgets(GuiContext ctx, int mouseX, int mouseY)
```

A no-op `final` override. Suppressing this hook prevents malilib from rendering the dialog's widgets before the panel box; the same widgets are rendered inside `drawContents` with `super.drawWidgets(ctx, mouseX, mouseY)`, guaranteeing they appear above the panel background and title.

---

## 7. `drawButtons()`

```java
protected final void drawButtons(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

A no-op `final` override. Buttons are instead drawn from `drawContents` with `super.drawButtons`, which lets the base class substitute popup-neutralized mouse coordinates and draw the button row after widgets and subclass decorations.

---

## 8. `drawTitle()`

```java
protected final void drawTitle(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

A no-op `final` override. The panel draws its title itself at `dialogLeft + panelPadding`, `dialogTop + titleOffsetY()`, in `COLOR_WHITE`, so the default malilib title placement (which assumes a different chrome) is disabled.

---

## 9. `drawContents()`

```java
protected final void drawContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

The frame composer. It resolves `getParent()`; when non-null it calls `parent.extractRenderState(ctx.getGuiGraphics(), BACKGROUND_MOUSE, BACKGROUND_MOUSE, partialTicks)` to paint the parent screen behind the dialog without cursor hover. It then draws the outlined box at `dialogLeft`/`dialogTop`/`dialogWidth`/`dialogHeight` with `PANEL_BACKGROUND_COLOR` and `COLOR_HORIZONTAL_BAR`, draws the title string, and runs the hooks in order: `drawPanelContents`, `super.drawWidgets`, `drawPanelWidgets`, `super.drawButtons` with `buttonMouseX`/`buttonMouseY`, `drawPanelForeground`, and finally `popupHost.renderPopup` when a host exists.

---

## 10. `onMouseClicked()`

```java
public boolean onMouseClicked(MouseButtonEvent click, boolean doubleClick)
```

Calls `handlePopupClick(click, doubleClick)` first and returns `true` when it consumed the click; otherwise defers to `super.onMouseClicked`. This ordering makes an open dropdown modal for clicks: inside the dropdown the click is forwarded, outside it the dropdown closes and the click is swallowed so it cannot trigger the button underneath.

---

## 11. `titleOffsetY()`

```java
protected int titleOffsetY()
```

Returns `6`, the distance from `dialogTop` to the title draw position. Subclasses override it to move the title when their layout needs a different header height; the value is read by `drawContents` when it places the title.

---

## 12. `buttonMouseX()`

```java
protected int buttonMouseX(int mouseX)
```

Returns `BACKGROUND_MOUSE` when `isPopupOpen()` is `true`, otherwise the supplied `mouseX`. The value is forwarded to the button render pass, so all buttons render un-hovered while the dropdown is open.

---

## 13. `buttonMouseY()`

```java
protected int buttonMouseY(int mouseY)
```

Returns `BACKGROUND_MOUSE` when `isPopupOpen()` is `true`, otherwise the supplied `mouseY`; the vertical counterpart of `buttonMouseX`.

---

## 14. `addPopup()`

```java
protected final <T extends WidgetLvcSearchableListDropdown<?>> T addPopup(T popup)
```

Wraps the dropdown in a new `WidgetLvcPopupHost`, registers that wrapper with `addWidget`, stores it in `popupHost`, and returns the original dropdown so the caller keeps a typed reference. Only one host is supported: a second call replaces the field while the earlier wrapper remains registered as a widget. The wrapper mirrors the dropdown's bounds and forwards render, key, character, mouse, drag, scroll, and hover calls to it.

---

## 15. `handlePopupClick()`

```java
protected final boolean handlePopupClick(MouseButtonEvent click, boolean doubleClick)
```

Returns `false` when no host is registered. Otherwise it delegates to `WidgetLvcPopupHost.handleModalClick`, which returns `false` for a closed dropdown, forwards the click when the cursor is inside the dropdown, and closes the dropdown and reports `true` for an outside click.

---

## 16. `isPopupOpen()`

```java
protected final boolean isPopupOpen()
```

Returns `popupHost != null && popupHost.isOpen()`; used by `buttonMouseX` and `buttonMouseY` and available to subclasses that need to suppress their own hover behavior while the dropdown is open.

---

## 17. `drawPanelContents()`

```java
protected void drawPanelContents(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

Empty by default. Called after the panel box and title and before the widget pass, which is where subclasses draw message text that should sit under interactive widgets.

---

## 18. `drawPanelWidgets()`

```java
protected void drawPanelWidgets(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

Empty by default. Called after `super.drawWidgets` and before the button pass, for subclass decorations that must overlay widgets but stay below buttons.

---

## 19. `drawPanelForeground()`

```java
protected void drawPanelForeground(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

Empty by default. Called after the button pass and before the popup, for content that must overlay every other panel element.
