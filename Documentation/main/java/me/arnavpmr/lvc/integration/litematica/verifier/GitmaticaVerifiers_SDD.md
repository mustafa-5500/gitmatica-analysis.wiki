# GitmaticaVerifiers — Software Detailed Design

> **API Documentation:** [GitmaticaVerifiers.md](./GitmaticaVerifiers.md)  
> **Source File:** [GitmaticaVerifiers.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/verifier/GitmaticaVerifiers.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `extension()`](#5-extension)


## Usage

The class is called from the client thread wherever Gitmatica needs the verifier's additive state - `GuiLvcChangeViewer`, `LvcVerifierDiffGroups`, `LvcVerifierStartWorkflow`, and the schematic world/chunk render mixins. It has no lifecycle: the one static method performs an `instanceof` check and either returns the same object or fails fast. Because mixins are applied at class load, the check's outcome is fixed for the running client.

---

## 1. Overview

Litematica's `SchematicVerifier` is extended by `MixinSchematicVerifier`, which declares the `GitmaticaVerifier` interface on the target and implements its `gitmatica$...` members. Gitmatica code in other packages cannot call those members directly - they are not in `SchematicVerifier`'s source - so every consumer would otherwise write `((GitmaticaVerifier) verifier)`. `GitmaticaVerifiers` centralizes that widening and turns a missing mixin into a clear `IllegalStateException` instead of an opaque `ClassCastException` at an arbitrary call site.

The invariant is that a non-null `SchematicVerifier` in a running Gitmatica client is always mixin-transformed; a failure therefore indicates a broken mixin application or a verifier instance created before transformation, both of which are programming/installation errors rather than user errors. The class holds no state and performs no caching.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaVerifiers.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/litematica/verifier/GitmaticaVerifiers.java
skinparam packageStyle rectangle

rectangle "GitmaticaVerifiers.java" <<FileLevel>> as file_GitmaticaVerifiers {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GitmaticaVerifiers {
    component "GitmaticaVerifiers.java::<b>GitmaticaVerifiers()</b>" <<FunctionLevel>> as m_1
    component "GitmaticaVerifiers.java::<b>extension()</b>" <<FunctionLevel>> as m_2
  }
}

@enduml
```

PlantUML sources: [light theme](GitmaticaVerifiers_decomposition_light.puml) · [dark theme](GitmaticaVerifiers_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.integration.litematica.verifier;
```

```java
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier;
```

- Litematica (`SchematicVerifier`)  -  the target type that the extension interface is mixed into.

`GitmaticaVerifier` is in the same package, so it needs no import.

---

## 3. Class Declaration

```java
public final class GitmaticaVerifiers
{
```

`public final` with a private constructor: a pure static accessor with no extension point and no instances. It is public because it is the addon-facing bridge between Litematica's verifier and Gitmatica's extension contract.

---

## 4. Constructor

```java
private GitmaticaVerifiers()
```

Empty private constructor that prevents instantiation of the utility class; there is no initialization work and no static state to set up.

---

## 5. `extension()`

```java
public static GitmaticaVerifier extension(SchematicVerifier verifier)
```

Tests the argument with a pattern-matching `instanceof GitmaticaVerifier`: on success the matched binding is returned unchanged, preserving object identity so callers can mutate verifier state through it. On failure the method throws `IllegalStateException` with the literal message `"Gitmatica verifier mixin was not applied"`; a `null` argument fails the same way because `instanceof` is false for null. There is no logging, caching, or fallback object.
