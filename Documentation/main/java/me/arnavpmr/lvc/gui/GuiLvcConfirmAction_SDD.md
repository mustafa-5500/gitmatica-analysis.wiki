# GuiLvcConfirmAction — Software Detailed Design

> **API Documentation:** [GuiLvcConfirmAction.md](./GuiLvcConfirmAction.md)  
> **Source File:** [GuiLvcConfirmAction.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcConfirmAction.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `initGui()`](#5-initgui)
- [6. `onKeyTyped()`](#6-onkeytyped)
- [7. `drawTitle()`](#7-drawtitle)


## Usage

The dialog is constructed on demand on the client thread and immediately passed to `GuiBase.openGui`, which replaces the current screen; the caller's `IConfirmationListener` runs only after the user confirms, cancels, or presses Escape. `GuiLvcProjectController.updateAreas` opens it with the update-areas listener and `GuiLvcProjectBrowser.confirmDeleteSelectedProject` opens it with a `ProjectDeleter`. The class holds no state of its own beyond what the superclass stores, so its lifetime is exactly the lifetime of the open screen.

---

## 1. Overview

malilib already provides a working confirm dialog (`GuiConfirmAction`), so this subclass only closes three gaps that matter for Gitmatica's project screens. First, the dialog is rebuilt whenever the screen is re-initialized, so `initGui` clears the element list before delegating, preventing duplicated message text and buttons. Second, Escape must behave like the CANCEL button: the override calls `listener.onActionCancelled()` explicitly before closing, so workflows that depend on a cancel callback are notified even when the user dismisses with the keyboard. Third, both `GuiConfirmAction` and `GuiBase` draw a title, so the empty `drawTitle` override suppresses the second render.

The dialog is used for confirmations that gate a concrete repository operation (updating the tracked areas, deleting a project); it never performs that operation itself. The work stays in the `IConfirmationListener` implementations (`GuiLvcProjectCommandListeners.UpdateAreasConfirmListener` and `GuiLvcProjectBrowser.ProjectDeleter`), which run after the dialog closes and may open another screen or report a message.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcConfirmAction.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/GuiLvcConfirmAction.java
skinparam packageStyle rectangle

rectangle "GuiLvcConfirmAction.java" <<FileLevel>> as file_GuiLvcConfirmAction {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GuiLvcConfirmAction {
    component "GuiLvcConfirmAction.java::<b>drawTitle()</b>" <<FunctionLevel>> as m_1
    component "GuiLvcConfirmAction.java::<b>initGui()</b>" <<FunctionLevel>> as m_2
    component "GuiLvcConfirmAction.java::<b>onKeyTyped()</b>" <<FunctionLevel>> as m_3
  }
}

cloud "debug()" as ext_2
cloud "key()" as ext_1
cloud "onActionCancelled()" as ext_3

m_2 --> m_2
m_3 --> ext_1
m_3 --> ext_2
m_3 --> ext_3
m_3 <--> m_3
@enduml
```

PlantUML sources: [light theme](GuiLvcConfirmAction_decomposition_light.puml) · [dark theme](GuiLvcConfirmAction_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import javax.annotation.Nullable;
import net.minecraft.client.input.KeyEvent;
import net.minecraft.client.gui.screens.Screen;
import me.arnavpmr.lvc.LvcDiagnostics;
import fi.dy.masa.malilib.gui.GuiConfirmAction;
import fi.dy.masa.malilib.interfaces.IConfirmationListener;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.util.KeyCodes;
```

- `javax.annotation.Nullable`  -  marks the optional parent screen parameter.
- `KeyEvent`, `Screen` (Minecraft)  -  the key input handled by `onKeyTyped` and the parent screen type.
- `LvcDiagnostics`  -  debug logging when Escape cancels the dialog.
- `GuiConfirmAction`, `IConfirmationListener` (malilib)  -  base dialog implementation and the callback contract it invokes.
- `GuiContext` (malilib)  -  render context parameter of the suppressed `drawTitle`.
- `KeyCodes` (malilib)  -  `KEY_ESCAPE` comparison.

---

## 3. Class Declaration

```java
final class GuiLvcConfirmAction extends GuiConfirmAction
{
```

Package-private `final` subclass with no interfaces of its own; it inherits the `ICompletionListener` implementation and all dialog behavior from `GuiConfirmAction`. The class deliberately exposes no public API: it is a construction-time convenience for Gitmatica's GUI package.

---

## 4. Constructor

```java
GuiLvcConfirmAction(int width, String titleKey, IConfirmationListener listener, @Nullable Screen parent,
                    String messageKey, Object... args)
```

The constructor body is a single `super(width, titleKey, listener, parent, messageKey, args)` call, so initialization order and all validation are owned by `GuiConfirmAction`: it stores the listener in its protected `listener` field (used later by the Escape path), translates `messageKey` with `args` into its message lines, and builds the OK/CANCEL buttons in `initGui`. Nothing is trimmed or validated here, and a null listener or key would fail inside the superclass rather than at this constructor.

---

## 5. `initGui()`

```java
public void initGui()
```

Runs before the dialog is drawn and on every re-initialization (window resize, screen reopening, or an explicit call from a workflow). It calls `clearElements()` to remove the widgets created by the previous run, `centerOnScreen()` to re-centre the dialog against the current screen dimensions, and then `super.initGui()`, which recomputes the message layout and adds the OK/CANCEL buttons. Without the clear step, each re-initialization would append another set of buttons and message widgets to malilib's element list, and clicks could hit stale widgets.

---

## 6. `onKeyTyped()`

```java
public boolean onKeyTyped(KeyEvent input)
```

Intercepts `KeyCodes.KEY_ESCAPE` before any superclass handling. On Escape it logs a debug line through `LvcDiagnostics.debug` containing `this.getTitleString()` (so the log identifies which confirmation was dismissed), invokes `listener.onActionCancelled()`, and closes the screen with `closeGui(input.hasShiftDown() == false)`  -  malilib's `showParent` flag, meaning the parent screen is restored unless Shift is held. It returns `true` so the key is consumed; every other key code falls through to `super.onKeyTyped(input)` and keeps the inherited behavior.

---

## 7. `drawTitle()`

```java
protected void drawTitle(GuiContext ctx, int mouseX, int mouseY, float partialTicks)
```

Empty override, documented by the source comment `GuiConfirmAction already draws the title inside the dialog box.` The inherited `GuiBase.drawTitle` would paint the same title at the top-left of the screen in addition to the one inside the dialog, so the override suppresses that second render by not calling `super`. Nothing is drawn and no state is touched.
