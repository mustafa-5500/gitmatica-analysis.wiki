# LvcSemanticTaskContext — Software Detailed Design

> **API Documentation:** [LvcSemanticTaskContext.md](./LvcSemanticTaskContext.md)  
> **Source File:** [LvcSemanticTaskContext.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcSemanticTaskContext.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `readActiveProject()`](#5-readactiveproject)
- [6. `validatePlacementDimension()`](#6-validateplacementdimension)
- [7. `ActiveProject`](#7-activeproject)


## Usage

Semantic tasks call `readActiveProject` once, at the start of their work: `LvcSemanticClearTask` does it in `init()` and uses the result immediately, while `LvcSemanticScanTask` and `LvcSemanticCommitTask` keep it in a nullable field for later ticks and unwrap it with `Objects.requireNonNull`; tasks that already hold a placement, such as `LvcSemanticDiscardTask`, only call `validatePlacementDimension`. Both methods are invoked on the tick thread from `init()` or `step()`, and both perform small synchronous reads (the manifest file and Litematica's placement list), which fits inside the task's tick budget. Nothing is cached across calls, so a manifest or placement changed between tasks is observed by the next one.

---

## 1. Overview

The class exists so "what project is the player working on, and does the world match it" has one implementation instead of one per task. It is a static facade over three collaborators: `LvcSemanticRepository` (project detection, manifest read, default site selection), `LvcTrackingOverlayService` (placement resolution) and `LvcMinecraftWorldReader` (dimension identifier of a live `Level`). It returns a small immutable record, `ActiveProject`, which callers read field by field.

The invariants it protects are that every semantic task works against the *default* site of a project that actually is semantic, that the site has tracked regions, and that the site's placement dimension equals the current world's dimension before any block is read or written. Expected failures are reported as `IOException` or its `LvcUserActionException` subtype so the task framework routes them to the failure callback, while the null guard and the two `IllegalArgumentException` paths inherited from manifest parsing remain unchecked programming/data errors.

Nested types: `ActiveProject` - record with `manifest`, `siteId`, `site` and `placement`; used as a field type by scan/commit tasks and as a component of `LvcClientServerStaleScanTask.Result`.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticTaskContext.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcSemanticTaskContext.java
skinparam packageStyle rectangle

rectangle "LvcSemanticTaskContext.java" <<FileLevel>> as file_LvcSemanticTaskContext {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticTaskContext {
    component "LvcSemanticTaskContext.java::<b>ActiveProject()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticTaskContext.java::<b>LvcSemanticTaskContext()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticTaskContext.java::<b>readActiveProject()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticTaskContext.java::<b>validatePlacementDimension()</b>" <<FunctionLevel>> as m_4
  }
}

cloud "LvcUserActionException()" as ext_7
cloud "defaultSiteId()" as ext_3
cloud "dimensionId()" as ext_6
cloud "isSemanticProject()" as ext_1
cloud "readManifest()" as ext_2
cloud "requireSitePlacement()" as ext_5
cloud "site()" as ext_4

m_3 --> ext_1
m_3 --> ext_2
m_3 --> ext_3
m_3 --> ext_4
m_3 --> ext_5
m_3 --> m_1
m_4 --> ext_6
m_4 --> ext_7
@enduml
```

PlantUML sources: [light theme](LvcSemanticTaskContext_decomposition_light.puml) · [dark theme](LvcSemanticTaskContext_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayService;
import java.io.IOException;
import java.nio.file.Path;
import java.util.Objects;
import net.minecraft.world.level.Level;
import me.arnavpmr.lvc.LvcUserActionException;
import me.arnavpmr.lvc.capture.LvcMinecraftWorldReader;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.model.LvcSitePlacement;
```

- [`LvcSemanticRepository`](../storage/LvcSemanticRepository.md)  -  semantic-project detection, manifest loading and default site selection.
- [`LvcTrackingOverlayService`](../overlay/LvcTrackingOverlayService.md)  -  resolves the loaded tracking placement for a site and raises `MISSING_PLACEMENT` when absent.
- `java.io.IOException`  -  error type of both methods and of the underlying storage calls.
- `java.nio.file.Path`  -  repository root parameter.
- `java.util.Objects`  -  `requireNonNull` guard on the repository root.
- `net.minecraft.world.level.Level`  -  current client or server level in the dimension check.
- [`LvcUserActionException`](../LvcUserActionException.md)  -  typed, user-facing failure raised with `WRONG_DIMENSION`.
- [`LvcMinecraftWorldReader`](../capture/LvcMinecraftWorldReader.md)  -  maps a `Level` to its dimension identifier string.
- [`LvcManifest`](../model/LvcManifest.md)  -  parsed project manifest plus its nested `Site` type.
- [`LvcSitePlacement`](../model/LvcSitePlacement.md)  -  dimension and origin of the site's current placement.

---

## 3. Class Declaration

```java
final class LvcSemanticTaskContext
{
```

Package-private and `final`, with a private constructor: a facade used only by other classes in `me.arnavpmr.lvc.task`, deliberately not part of the mod's wider API. It implements no interface and extends nothing, and every member is static, so it carries no lifecycle of its own.

---

## 4. Constructor

```java
private LvcSemanticTaskContext()
```

Empty private constructor that keeps the facade non-instantiable; no initialization is required because all state lives in the collaborators.

---

## 5. `readActiveProject()`

```java
static ActiveProject readActiveProject(Path repositoryDirectory) throws IOException
```

Steps in order. First `Objects.requireNonNull(repositoryDirectory, "repositoryDirectory")`. Then `LvcSemanticRepository.isSemanticProject`, which only checks that the manifest file exists; when it is missing the method throws `IOException("This LVC operation requires a semantic LVC project")`. Next `readManifest` parses the manifest (its own `IOException` propagates) and `defaultSiteId` selects `"main"` if present, otherwise the first site, throwing `IllegalArgumentException` for a manifest with no sites. The site is then looked up with `manifest.site(siteId)`, which throws `IllegalArgumentException` for an unknown id, a case that cannot occur for the manifest just read because `defaultSiteId` returns one of its site ids. `LvcTrackingOverlayService.requireSitePlacement` resolves the live placement and throws `LvcUserActionException(MISSING_PLACEMENT)` when the player has no tracking placement loaded. Only after that does the method check `site.regions().isEmpty()` and throw `IOException("LVC project has no tracked sub-regions")`; a project with neither placement nor regions therefore reports the placement problem. The four values are returned as a new `ActiveProject`.

---

## 6. `validatePlacementDimension()`

```java
static void validatePlacementDimension(LvcSitePlacement placement, Level world) throws IOException
```

Converts the current level to a dimension identifier with `LvcMinecraftWorldReader.dimensionId(world)` (which returns `world.dimension().identifier().toString()`) and compares it to `placement.dimension()` with `equals`. On mismatch it throws `new LvcUserActionException(LvcUserActionException.Reason.WRONG_DIMENSION, "Active LVC site is in " + placement.dimension() + " but current world is " + worldDimension)`. Both values are interpolated so the player sees which site dimension was expected. The method is purely a guard: no state is read from the repository and nothing is mutated, so it can run before the first chunk is loaded and from either the client or server thread.

---

## 7. `ActiveProject`

```java
record ActiveProject(LvcManifest manifest, String siteId,
                     LvcManifest.Site site, LvcSitePlacement placement)
```

A plain carrier with no compact constructor, so it performs no validation and simply exposes the four values produced by `readActiveProject`. `LvcSemanticScanTask` and `LvcSemanticCommitTask` store it nullable and unwrap with `Objects.requireNonNull` when a later step needs it, which keeps "project not resolved yet" representable without a sentinel. Because the record is package-private, it never leaks outside the task package; `LvcClientServerStaleScanTask.Result` embeds it as a component.
