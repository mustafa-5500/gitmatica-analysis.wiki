# LvcTrackingOverlayRevisionResolver — Software Detailed Design

> **API Documentation:** [LvcTrackingOverlayRevisionResolver.md](./LvcTrackingOverlayRevisionResolver.md)  
> **Source File:** [LvcTrackingOverlayRevisionResolver.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayRevisionResolver.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `resolve()`](#5-resolve)
- [6. `displayName()`](#6-displayname)
- [7. `shortCommit()`](#7-shortcommit)


## Usage

`LvcSemanticOverlayTask.init()` calls `resolve` once per overlay build when the user requested a specific revision, then uses the returned target to pick the manifest and schematic source and to derive the overlay name through `displayName`. `resolve` performs blocking JGit work (repository open, rev walk) on the task thread, so it is never called from a render hook. The resolver keeps no state: every call reopens the repository and returns an immutable `LvcTrackingOverlayRevisionTarget`.

---

## 1. Overview

The resolver translates the user-facing revision choice into Git object ids. `CURRENT` means "show what HEAD contains"; `PARENT` means "show the first parent of HEAD", the commit before the current tip. A repository whose HEAD is a root commit has no parent, so the resolver reports an air schematic instead: the overlay then renders an empty baseline, which still lets the tracker show every block as added.

Invariants: `headCommitId` is always the resolved HEAD; `sourceCommitId` is `null` exactly when `airSchematic` is `true`; `airSchematic` is `true` only for `PARENT` on a root commit. `displayName` encodes that distinction with the `"^ (air)"` suffix, and otherwise uses the same eight-character short commit token as `LvcTrackingOverlayService.trackingOverlayDisplayName`, so the two naming paths stay consistent.

Collaborators: JGit's `Git`, `RevWalk` and `RevCommit` for repository access; [`LvcGitTreeReader`](../git/LvcGitTreeReader.md) for resolving the `"HEAD"` revision expression; the [`LvcTrackingOverlayRevision`](LvcTrackingOverlayRevision.md) enum as input and the `LvcTrackingOverlayRevisionTarget` record as output.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTrackingOverlayRevisionResolver.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayRevisionResolver.java
skinparam packageStyle rectangle

rectangle "LvcTrackingOverlayRevisionResolver.java" <<FileLevel>> as file_LvcTrackingOverlayRevisionResolver {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTrackingOverlayRevisionResolver {
    component "LvcTrackingOverlayRevisionResolver.java::<b>LvcTrackingOverlayRevisionResolver()</b>" <<FunctionLevel>> as m_1
    component "LvcTrackingOverlayRevisionResolver.java::<b>displayName()</b>" <<FunctionLevel>> as m_2
    component "LvcTrackingOverlayRevisionResolver.java::<b>resolve()</b>" <<FunctionLevel>> as m_3
    component "LvcTrackingOverlayRevisionResolver.java::<b>shortCommit()</b>" <<FunctionLevel>> as m_4
  }
}

cloud "LvcTrackingOverlayRevisionTarget()" as ext_2
cloud "resolveCommit()" as ext_1

m_2 <--> m_4
m_3 --> ext_1
m_3 --> ext_2
@enduml
```

PlantUML sources: [light theme](LvcTrackingOverlayRevisionResolver_decomposition_light.puml) · [dark theme](LvcTrackingOverlayRevisionResolver_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.overlay;
```

```java
import java.io.IOException;
import java.nio.file.Path;
import java.util.Objects;
import org.eclipse.jgit.api.Git;
import org.eclipse.jgit.revwalk.RevCommit;
import org.eclipse.jgit.revwalk.RevWalk;
import me.arnavpmr.lvc.git.LvcGitTreeReader;
```

- `java.io.IOException`  -  declared failure of `resolve` when the repository cannot be opened or a commit cannot be resolved or parsed.
- `java.nio.file.Path`  -  repository location handed to `Git.open`.
- `java.util.Objects`  -  null guards on `resolve` and `displayName` inputs.
- `org.eclipse.jgit.api.Git`, `org.eclipse.jgit.revwalk.RevWalk`, `org.eclipse.jgit.revwalk.RevCommit`  -  repository handle, commit traversal and the commit objects whose ids become the target.
- [`LvcGitTreeReader`](../git/LvcGitTreeReader.md)  -  resolves the `"HEAD"` revision expression to a `RevCommit`.

---

## 3. Class Declaration

```java
public final class LvcTrackingOverlayRevisionResolver
{
```

`public` because `me.arnavpmr.lvc.task` calls it, but `final` with a private constructor: a stateless utility with no extension point and no instances.

---

## 4. Constructor

```java
private LvcTrackingOverlayRevisionResolver()
```

Empty private constructor; the resolver only exposes static methods and must not be instantiated.

---

## 5. `resolve()`

```java
public static LvcTrackingOverlayRevisionTarget resolve(Path repositoryDirectory,
                                                           LvcTrackingOverlayRevision revision) throws IOException
```

The method first null-checks `repositoryDirectory` and `revision`, then opens the repository with `Git.open(repositoryDirectory.toFile())` and a `RevWalk` over `git.getRepository()` in one try-with-resources block, so both are closed even when resolution fails. It resolves `"HEAD"` through `LvcGitTreeReader.resolveCommit(repository, revWalk, "HEAD")`, which throws `IOException` for a blank or unknown revision. For `CURRENT` it returns a target with the HEAD id as both `headCommitId` and `sourceCommitId` and `airSchematic == false`. For `PARENT` it checks `head.getParentCount()`: zero parents yields `new LvcTrackingOverlayRevisionTarget(head.getName(), null, true)`, otherwise `revWalk.parseCommit(head.getParent(0).getId())` supplies the parent id and the target is returned with `airSchematic == false`. `IOException` from opening, resolving or parsing propagates to the caller, which fails the overlay task.

---

## 6. `displayName()`

```java
public static String displayName(String projectName, LvcTrackingOverlayRevisionTarget target)
```

Null-checks both arguments, then branches on `target.airSchematic()`. Air targets return `projectName + " @ " + shortCommit(target.headCommitId()) + "^ (air)"`; the caret denotes "the parent of HEAD", which is the empty baseline being shown. All other targets return `projectName + " @ " + shortCommit(Objects.requireNonNull(target.sourceCommitId(), "sourceCommitId"))`, so a normal `PARENT` overlay is named after the parent commit and a `CURRENT` overlay after HEAD. The name is also what `LvcSemanticOverlayTask` passes to `LvcTrackingOverlayService.addSemanticTrackingOverlayForRevision`, so it is the `overlayName` persisted in the descriptor.

---

## 7. `shortCommit()`

```java
private static String shortCommit(String commitId)
```

Returns `commitId.substring(0, Math.min(8, commitId.length()))`, the eight-character token used in overlay names. The helper does not null-check and does not validate hex characters; callers pass ids taken from `RevCommit.getName()`, so any id shorter than eight characters is simply returned whole.
