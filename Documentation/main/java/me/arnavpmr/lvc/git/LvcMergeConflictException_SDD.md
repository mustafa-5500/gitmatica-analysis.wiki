# LvcMergeConflictException — Software Detailed Design

> **API Documentation:** [LvcMergeConflictException.md](./LvcMergeConflictException.md)  
> **Source File:** [LvcMergeConflictException.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcMergeConflictException.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. Constructor (Reason)](#6-constructor-reason)
- [7. `reason()`](#7-reason)
- [8. `Reason()`](#8-reason)


## Usage

A merge runs synchronously inside `LvcMergeWorkflow` on the client thread, chaining `LvcBranchMergeOps.mergeBranch` into `LvcSemanticMergeEngine.merge`; this exception is the signal that the three-way merge reached a decision it must not make on its own. The first attempt passes no resolution, so the first conflict aborts the merge with this exception before any commit or ref update is made, and the workflow opens the merge-conflict dialog. Choosing a side re-runs the same merge with a `LvcBranchMergeConflictResolution`, which makes each conflict site select `BASE`, `INCOMING`, or `YOURS` instead of throwing. The type crosses no thread boundary: it is created, caught, and discarded within one merge pass.

---

## 1. Overview

The semantic merge is a three-way merge over manifest metadata, sites, chunks, and individual block payloads. At every ambiguous point the engine has to decide between throwing and choosing a side, and that choice is expressed as one nullable `LvcBranchMergeConflictResolution` threaded through the algorithm. This exception is the throwing branch: each conflict helper first checks whether a resolution is available, and only then constructs an exception with the `Reason` that names the decision point.

Extending `IOException` is what keeps the design cheap. The merge engine, `LvcBranchMergeOps`, and their callers already declare `throws IOException` because they read commit objects and write files, so a conflict needs no signature changes and can be thrown from helpers such as `chooseManifestMetadata` that otherwise only throw I/O failures. `LvcMergeWorkflow` can therefore wrap the whole merge in one `try` and separate this type from unexpected failures, mapping it to the conflict dialog and everything else to `LvcGuiMessages.showTaskError`.

The invariant the type protects is that a conflict is self-describing. The category is final and is accompanied by a message naming the site id, chunk key, or mask index, so a diagnostic log and an integration test can both tell which rule fired without re-running the merge. The message-only constructor exists for call sites that have nothing to categorize and records `UNKNOWN`; the two-argument constructor performs no null check, so a `null` reason is possible in principle and every important throw site in the merge path passes a real constant.

Nested types:

- `Reason` - closed set of conflict decision points: `UNKNOWN`, `NO_MERGE_BASE`, `MANIFEST_METADATA`, `SITE_ADD`, `SITE_DELETE`, `CHUNK_ADD`, `CHUNK_DELETE`, `CHUNK_SHAPE`, `BLOCK_PAYLOAD`.

---

## Decomposition Diagram

Function-level call decomposition for `LvcMergeConflictException.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcMergeConflictException.java
skinparam packageStyle rectangle

rectangle "LvcMergeConflictException.java" <<FileLevel>> as file_LvcMergeConflictException {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcMergeConflictException {
    component "LvcMergeConflictException.java::<b>LvcMergeConflictException()</b>" <<FunctionLevel>> as m_1
    component "LvcMergeConflictException.java::<b>reason()</b>" <<FunctionLevel>> as m_2
  }
}

@enduml
```

PlantUML sources: [light theme](LvcMergeConflictException_decomposition_light.puml) · [dark theme](LvcMergeConflictException_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.git;
```

```java
import java.io.IOException;
```

- `java.io.IOException` - the superclass, chosen so a conflict fits methods whose signatures already declare `throws IOException`.

The file has no other dependencies; the nested enum keeps the category vocabulary inside the exception rather than in a separate type.

---

## 3. Class Declaration

```java
public class LvcMergeConflictException extends IOException
{
```

A public, non-final checked exception that adds one final field to `IOException`. It is not final, so a more specific subtype could be introduced; the nested `Reason` enum is declared first, before the field and constructors, and is the only thing the constructors besides `message` depend on.

---

## 4. Instance Fields

```java
private final Reason reason;
```

| Field | Type | Description |
|-------|------|-------------|
| `reason` | `Reason` | Conflict category; assigned once by the constructor, never mutated, and not checked for null. |

---

## 5. Constructor

```java
public LvcMergeConflictException(String message)
```

Delegates with `this(Reason.UNKNOWN, message)`, so it performs no assignment of its own; the category is always `Reason.UNKNOWN` and the message goes to `IOException(String)`. It exists so a throw site that only has a description - and no clear category - still reports a conflict rather than a plain `IOException`.

---

## 6. Constructor (Reason)

```java
public LvcMergeConflictException(Reason reason, String message)
```

Calls `super(message)` first, then assigns `this.reason = reason`. There is no `Objects.requireNonNull` guard, so a null reason is stored and returned by `reason()`; the class also declares no `serialVersionUID`, and nothing in the codebase serializes it. Both arguments are stored verbatim - no prefixing, trimming, or cause chaining, because conflict categories are not caused by an underlying failure.

---

## 7. `reason()`

```java
public Reason reason()
```

Returns the final field; no lazy computation, mapping, or null handling. It is the only state the class exposes besides the inherited message. Production code reads the type rather than the value - `LvcMergeWorkflow` catches `LvcMergeConflictException` and opens the resolution dialog - while `LvcMergeIntegrationTest` calls this accessor to assert that a same-block or same-inventory conflict is typed `BLOCK_PAYLOAD`.

---

## 8. `Reason()`

```java
public enum Reason
```

Declares the nested enum with nine constants and no explicit constructor, fields, or methods, so each constant is a plain marker. The constants follow the merge algorithm's decision points rather than the user-visible text: `NO_MERGE_BASE` is raised by `LvcBranchMergeOps.mergeBranch` when `mergeBase` returns `null`, `MANIFEST_METADATA` by `chooseManifestMetadata`, `SITE_ADD` and `SITE_DELETE` by the site-level helpers, `CHUNK_ADD`, `CHUNK_DELETE`, and `CHUNK_SHAPE` by `mergeChunkRef` and `mergeChunkContent`, and `BLOCK_PAYLOAD` by `choosePayload` for a tracked block that both branches changed differently. Every one of those throw sites is reached only when no conflict resolution was supplied, which is why the categories name decisions a user can answer.
