# LvcGuiText — Software Detailed Design

> **API Documentation:** [LvcGuiText.md](./LvcGuiText.md)  
> **Source File:** [LvcGuiText.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcGuiText.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `ellipsizeToWidth()`](#5-ellipsizetowidth)
- [6. `wrapTextToWidth()`](#6-wraptexttowidth)
- [7. `wrapTextToWidths()`](#7-wraptexttowidths)
- [8. `wrapParagraphToWidths()`](#8-wrapparagraphtowidths)
- [9. `wrapLongWordToWidth()`](#9-wraplongwordtowidth)


## Usage

`LvcGuiText` is called from the drawing and layout code of the Gitmatica screens, for example `GuiLvcProjectEditor`, `GuiLvcNoticeDialog`, `GuiLvcMergeConflictDialog`, `GuiLvcWarningConfirmDialog`, the change-viewer widgets, and the searchable dropdown, whenever a label must be clipped or a message wrapped to the available pixel width. All methods are static and stateless, so they carry no tick-thread or task-scheduler expectations: callers invoke them during layout (`initGui`) or rendering, passing a width function bound to the active font renderer. The class never touches worlds, repositories, or configuration.

---

## 1. Overview

`LvcGuiText` centralizes the geometry-sensitive parts of LVC screen text handling. Gitmatica renders translated labels whose width depends on the active language and the Minecraft font, so clipping and wrapping must be driven by a caller-supplied `ToIntFunction<String>` instead of a fixed character count. The class provides two primitives: single-line ellipsizing (`ellipsizeToWidth`) for fixed-height rows, and paragraph-aware word wrapping (`wrapTextToWidth` / `wrapTextToWidths`) for dialog messages whose height the dialog then derives from the line count.

The implementation is deliberately dependency-free apart from `java.util` and treats every input as read-only: it allocates an `ArrayList` for wrapped output, never caches measurements, and never mutates the supplied strings. Widths are measured repeatedly on growing prefixes, which is acceptable because the inputs are short labels and dialog messages.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcGuiText.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/LvcGuiText.java
skinparam packageStyle rectangle

rectangle "LvcGuiText.java" <<FileLevel>> as file_LvcGuiText {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcGuiText {
    component "LvcGuiText.java::<b>LvcGuiText()</b>" <<FunctionLevel>> as m_1
    component "LvcGuiText.java::<b>ellipsizeToWidth()</b>" <<FunctionLevel>> as m_2
    component "LvcGuiText.java::<b>wrapLongWordToWidth()</b>" <<FunctionLevel>> as m_3
    component "LvcGuiText.java::<b>wrapParagraphToWidths()</b>" <<FunctionLevel>> as m_4
    component "LvcGuiText.java::<b>wrapTextToWidth()</b>" <<FunctionLevel>> as m_5
    component "LvcGuiText.java::<b>wrapTextToWidths()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "of()" as ext_1

m_4 <--> m_3
m_5 <--> m_6
m_6 --> m_4
m_6 --> ext_1
@enduml
```

PlantUML sources: [light theme](LvcGuiText_decomposition_light.puml) · [dark theme](LvcGuiText_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import java.util.ArrayList;
import java.util.List;
import java.util.function.ToIntFunction;
```

- `java.util.ArrayList`  -  mutable accumulator for wrapped lines.
- `java.util.List`  -  return type and accumulator parameter of the wrapping methods.
- `java.util.function.ToIntFunction`  -  caller-supplied text width measurement (`String` to pixel width).

The class has no Minecraft, malilib, or Litematica imports so it is usable from any screen or widget without pulling in GUI base classes.

---

## 3. Class Declaration

```java
public final class LvcGuiText
{
```

`final` with only static members and a private constructor: a non-instantiable helper holder, visible to the whole mod so widget code outside the `gui` package can reuse the same fitting rules.

---

## 4. Constructor

```java
private LvcGuiText()
```

Empty private constructor that documents and enforces the non-instantiable utility design.

---

## 5. `ellipsizeToWidth()`

```java
public static String ellipsizeToWidth(String text, int maxWidth, ToIntFunction<String> width)
```

Returns `""` immediately when `maxWidth <= 0`, then returns `text` untouched when it already measures within the budget. Otherwise it builds the suffix `"..."`; if the suffix itself is too wide, it walks the suffix from `suffix.length() - 1` down to `1` and returns the first prefix that fits, falling back to `""` when none does. In the normal case it walks `text.substring(0, length)` from the full length down and returns the first `candidate + "..."` whose combined width fits, falling back to the bare suffix. No exception path exists; measurement cost is one call per candidate prefix.

---

## 6. `wrapTextToWidth()`

```java
public static List<String> wrapTextToWidth(String text, int maxWidth, ToIntFunction<String> width)
```

Thin convenience overload that forwards to `wrapTextToWidths(text, maxWidth, maxWidth, width)`, so callers that do not need a narrower first line (inline text, tooltips, notice bodies) express the common case with one budget.

---

## 7. `wrapTextToWidths()`

```java
public static List<String> wrapTextToWidths(String text, int firstLineWidth, int subsequentLineWidth, ToIntFunction<String> width)
```

Splits the message with `text.split("\\R", -1)`; the `-1` limit keeps a trailing empty paragraph, which is how trailing blank lines survive. Each paragraph is handed to `wrapParagraphToWidths` with the still-growing shared output list, so the first-line budget is consumed by the first paragraph only. The method returns `List.of("")` for an empty result so callers can always draw at least one line and compute a non-zero message height.

---

## 8. `wrapParagraphToWidths()`

```java
private static void wrapParagraphToWidths(String paragraph, int firstLineWidth, int subsequentLineWidth, ToIntFunction<String> width, List<String> lines)
```

A blank paragraph appends `""` and returns, preserving explicit empty lines. Otherwise the paragraph is trimmed and split on `\s+`, and words are packed greedily: the current budget is `firstLineWidth` while `lines` is still empty and `subsequentLineWidth` afterwards, a candidate is the current line plus one space plus the word, and a fitting candidate replaces the current line. When the candidate does not fit, the non-empty current line is flushed, the budget switches to `subsequentLineWidth`, and the word starts a new line if it fits or goes through `wrapLongWordToWidth` if it does not. The final non-empty line is appended after the loop.

---

## 9. `wrapLongWordToWidth()`

```java
private static String wrapLongWordToWidth(String word, int maxWidth, ToIntFunction<String> width, List<String> lines)
```

Walks the word character by character, building a candidate of `builder + char`. When the candidate exceeds the budget and the builder is non-empty, the builder's content is flushed to `lines` and reset before the character is appended; an over-wide character is therefore appended to an empty builder and emitted on an over-wide line rather than looping. The remaining builder is returned to the caller, which installs it as the current line.
