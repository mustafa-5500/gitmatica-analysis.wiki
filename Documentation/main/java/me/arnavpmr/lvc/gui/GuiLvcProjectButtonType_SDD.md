# GuiLvcProjectButtonType — Software Detailed Design

> **API Documentation:** [GuiLvcProjectButtonType.md](./GuiLvcProjectButtonType.md)  
> **Source File:** [GuiLvcProjectButtonType.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcProjectButtonType.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `getLabel()`](#6-getlabel)
- [7. `icon()`](#7-icon)


## Usage

`GuiLvcProjectManager` iterates the constants to build the project screen's action rows and sidebar, asking each one for its label (`getLabel(checkoutBranchName)`) and optional icon (`icon()`). A click is wrapped by `GuiLvcProjectCommandListeners.ButtonListener`, which forwards the constant to `GuiLvcProjectController.handleButton`; `LvcHotkeyActions` reaches the same dispatcher from keybinds. The enum itself has no lifecycle and holds only immutable constant data, so it is safe to reference from the render thread and from hotkey handling.

---

## 1. Overview

The enum is the single place where a project-screen action is tied to its translation key and its optional icon. Without it, `GuiLvcProjectManager` would repeat string literals for every label, icon selection, and button identity, and the controller and hotkey code would need their own parallel action list; as an enum, the constants double as the dispatch identifiers in `handleButton(GuiLvcProjectButtonType type)` and in the top/bottom action arrays. The `BRANCH_SELECTOR` constant is special because its label is the current branch name rather than a fixed phrase: its translation key is the bare format string `%s`, and `getLabel` supplies the branch name as the format argument.

The constants fall into three groups by how the manager presents them: primary actions in the top and bottom rows (`SAVE_VERSION`, `DISCARD_CHANGES`, `VIEW_CHANGES`, `CLEAR_AREA`, `CHECKOUT_VERSION`, `VIEW_DIFFS`, `REVERT_CHANGES`, `EXPORT`, `LITEMATICA_MENU`), sidebar navigation (`PROJECT_EDITOR`, `PROJECT_SETTINGS`, `CLOSE_PROJECT`), and `PUSH`/`PULL`/`BRANCH_SELECTOR`, whose widgets are supplied by `WidgetLvcBranchControls` using the labels from `getLabel`. The manager additionally dulls `PUSH`, `PULL`, `VIEW_DIFFS`, and `REVERT_CHANGES` and right-aligns `LITEMATICA_MENU`, but those policies live in the manager, not in this enum.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcProjectButtonType.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/GuiLvcProjectButtonType.java
skinparam packageStyle rectangle

rectangle "GuiLvcProjectButtonType.java" <<FileLevel>> as file_GuiLvcProjectButtonType {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GuiLvcProjectButtonType {
    component "GuiLvcProjectButtonType.java::<b>getLabel()</b>" <<FunctionLevel>> as m_1
    component "GuiLvcProjectButtonType.java::<b>icon()</b>" <<FunctionLevel>> as m_2
  }
}

@enduml
```

PlantUML sources: [light theme](GuiLvcProjectButtonType_decomposition_light.puml) · [dark theme](GuiLvcProjectButtonType_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import javax.annotation.Nullable;
import fi.dy.masa.litematica.gui.ButtonIcons;
import fi.dy.masa.malilib.gui.interfaces.IGuiIcon;
import fi.dy.masa.malilib.util.StringUtils;
```

- `javax.annotation.Nullable`  -  documents that the `icon` field, constructor parameter, and accessor may be null.
- `ButtonIcons` (Litematica)  -  supplies the three icons reused from the schematic/area/config UIs.
- `IGuiIcon` (malilib)  -  the icon type expected by `ButtonGeneric`.
- `StringUtils` (malilib)  -  translation lookup for `getLabel`.

There is no Minecraft import and no Gitmatica import; the enum depends only on the two mod APIs.

---

## 3. Class Declaration

```java
enum GuiLvcProjectButtonType
{
```

Package-private enum with no implemented interfaces and no method overrides: it is an immutable constant table plus two accessors. Java makes it implicitly `final` and a subtype of `Enum<GuiLvcProjectButtonType>`; its constructor is implicitly private and is only invoked by the constant declarations.

---

## 4. Instance Fields

```java
private final String translationKey;
@Nullable private final IGuiIcon icon;
```

| Field | Type | Description |
|-------|------|-------------|
| `SAVE_VERSION` | `GuiLvcProjectButtonType` | `gitmatica.gui.button.lvc_project.save_version`, no icon. |
| `DISCARD_CHANGES` | `GuiLvcProjectButtonType` | `gitmatica.gui.button.lvc_project.discard_changes`, no icon. |
| `CLEAR_AREA` | `GuiLvcProjectButtonType` | `gitmatica.gui.button.lvc_project.clear_area`, no icon. |
| `EXPORT` | `GuiLvcProjectButtonType` | `gitmatica.gui.button.lvc_project.export`, no icon. |
| `PUSH` | `GuiLvcProjectButtonType` | `gitmatica.gui.button.lvc_project.push`, no icon. |
| `PULL` | `GuiLvcProjectButtonType` | `gitmatica.gui.button.lvc_project.pull`, no icon. |
| `BRANCH_SELECTOR` | `GuiLvcProjectButtonType` | `gitmatica.gui.button.lvc_project.branch` (a bare `%s`), icon `ButtonIcons.SCHEMATIC_PROJECTS`. |
| `CHECKOUT_VERSION` | `GuiLvcProjectButtonType` | `gitmatica.gui.button.lvc_project.load`, no icon. |
| `VIEW_CHANGES` | `GuiLvcProjectButtonType` | `gitmatica.gui.button.lvc_project.view_changes`, no icon. |
| `VIEW_DIFFS` | `GuiLvcProjectButtonType` | `gitmatica.gui.button.lvc_project.view_diffs`, no icon. |
| `REVERT_CHANGES` | `GuiLvcProjectButtonType` | `gitmatica.gui.button.lvc_project.revert_changes`, no icon. |
| `PROJECT_EDITOR` | `GuiLvcProjectButtonType` | `gitmatica.gui.button.lvc_project.project_editor`, icon `ButtonIcons.AREA_EDITOR`. |
| `PROJECT_SETTINGS` | `GuiLvcProjectButtonType` | `gitmatica.gui.button.lvc_project.project_settings`, icon `ButtonIcons.CONFIGURATION`. |
| `CLOSE_PROJECT` | `GuiLvcProjectButtonType` | `gitmatica.gui.button.lvc_project.close_project`, no icon. |
| `LITEMATICA_MENU` | `GuiLvcProjectButtonType` | `gitmatica.gui.button.lvc_project.litematica_menu`, no icon. |
| `translationKey` | `String` | Final, non-null key handed to `StringUtils.translate`; set once by the constructor. |
| `icon` | `@Nullable IGuiIcon` | Final; `null` unless the constant passed one of the Litematica `ButtonIcons` values. |

The constant declaration order has no effect on layout: `GuiLvcProjectManager` defines its `TOP_ACTIONS` and `BOTTOM_ACTIONS` arrays explicitly and never iterates `values()`, and the sidebar buttons are added one by one.

---

## 5. Constructor

```java
GuiLvcProjectButtonType(String translationKey, @Nullable IGuiIcon icon)
```

Assigns both arguments directly to the fields; there is no validation, trimming, or icon lookup. The `@Nullable` annotation is documentation only, so a constant could pass a null icon without complaint. Because the constructor is private to the enum, the only arguments ever supplied are the ones in the constant list.

---

## 6. `getLabel()`

```java
String getLabel(String checkoutBranchName)
```

If `this` is `BRANCH_SELECTOR`, returns `StringUtils.translate(translationKey, checkoutBranchName)`, filling the `%s` of `gitmatica.gui.button.lvc_project.branch` with the branch name. Every other constant returns `StringUtils.translate(translationKey)` and ignores the argument entirely, even though callers pass it unconditionally. Translation resolution is delegated to malilib; the enum does no caching of the returned string.

---

## 7. `icon()`

```java
@Nullable
IGuiIcon icon()
```

Returns the stored `icon` field, which may be `null`. `GuiLvcProjectManager.createButtonWidget` calls it once per widget creation and selects between the `ButtonGeneric` constructor that takes an icon and the one that does not. No defensive copy or fallback icon is applied.
