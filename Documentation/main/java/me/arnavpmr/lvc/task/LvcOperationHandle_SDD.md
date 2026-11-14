# LvcOperationHandle — Software Detailed Design

> **API Documentation:** [LvcOperationHandle.md](./LvcOperationHandle.md)  
> **Source File:** [LvcOperationHandle.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcOperationHandle.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)


## Usage

Handles are normally created on the client thread by `LvcTaskRegistry.tryAcquire` or `LvcTaskRegistry.tryAcquireBackground` at the moment a GUI action claims the operation lock, and they live until the task's terminal callback releases them through `LvcTaskRegistry.release`. Each task engine copies the handle into a final field and uses it for tagged diagnostics, for the operation's staging directory, and as the value it later returns to the registry. The record is immutable, so the same instance can be read from the server-thread or client-thread task that owns the operation without synchronization; its components are only labels and an id, never live resources.

---

## 1. Overview

`LvcOperationHandle` is the token that ties together the four things that must agree for one LVC operation: the registry slot that makes the operation exclusive, the task that performs it, the diagnostic log lines it emits, and the temporary staging directory it uses. The registry creates the id with `UUID.randomUUID()`, records the caller's operation name (the GUI convention is a leading `"LVC "`, for example `"LVC Checkout"` or `"LVC Load Overlay"`), and normalizes the repository path with `toAbsolutePath().normalize()` before constructing the record. The handle carries no active/inactive bit: whether it still owns the lock is known only to `LvcTaskRegistry`, which compares `id()` against its active foreground operation or its background map.

Each component has a distinct consumer. `LvcDiagnostics.operationTag` renders the first eight characters of `id()`, the name, and a freshly normalized repository path for every tagged log line; `LvcOperationJournal.stagingDirectory` appends `id().toString()` as the final segment under `lvc-staging` (inside `.git` when that directory exists, otherwise in the repository root); `LvcTaskRegistry.release`, `isActive`, and `setAbortCleanup` compare only `id()`. Because the record's generated `equals` compares all three components, two handles for the same operation built with differently spelled paths are not equal even though the registry would treat them as the same operation by id. Tests that exercise recovery construct a handle directly with `new LvcOperationHandle(UUID.randomUUID(), "LVC Crash Test", repoDir)`; production code should always obtain one from the registry so that the id and path normalization rules are applied.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcOperationHandle.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcOperationHandle.java
skinparam packageStyle rectangle

rectangle "LvcOperationHandle.java" <<FileLevel>> as file_LvcOperationHandle {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcOperationHandle {
    component "LvcOperationHandle.java::<b>LvcOperationHandle()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcOperationHandle_decomposition_light.puml) · [dark theme](LvcOperationHandle_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import java.nio.file.Path;
import java.util.Objects;
import java.util.UUID;
```

- `java.nio.file.Path`  -  the repository working-tree component.
- `java.util.Objects`  -  `requireNonNull` guards in the compact constructor.
- `java.util.UUID`  -  the operation identifier component.

No Minecraft, Litematica, or JGit type appears here, which is what lets the record be constructed and compared in headless integration tests.

---

## 3. Class Declaration

```java
public record LvcOperationHandle(UUID id, String name, Path repositoryDirectory)
{
```

A public record with three components: it is implicitly final, and the compiler generates private final fields, the `id()`, `name()`, and `repositoryDirectory()` accessors, and value-based `equals`, `hashCode`, and `toString`. Only a compact constructor is declared, so all behavior is the null validation. The opening brace is on its own line, unlike the header-line style used by some other records in the code base; this is only a formatting difference.

---

## 4. Instance Fields

```java
private final UUID id;
private final String name;
private final Path repositoryDirectory;
```

| Field | Type | Description |
|-------|------|-------------|
| `id` | `UUID` | Operation identifier created by the registry with `UUID.randomUUID()`; determines registry identity and the staging-directory name, never mutated. |
| `name` | `String` | Caller-supplied operation label used in diagnostics and user messages; stored verbatim, never mutated. |
| `repositoryDirectory` | `Path` | Repository working tree supplied by the registry, already absolute and normalized there; stored as given, never mutated. |

The three fields are the record components; there is no derived state, and the record does not validate that the path exists.

---

## 5. Constructor

```java
public LvcOperationHandle(UUID id, String name, Path repositoryDirectory)
```

The compact constructor performs `Objects.requireNonNull` for `id`, `name`, and `repositoryDirectory` in that order, with the component names as messages, and then leaves the implicit assignments to store the references exactly as passed. It does not generate a UUID, trim or prefix the name, call `toAbsolutePath()` or `normalize()` on the path, or check that the directory is a Git or LVC repository; a blank name and a relative path are both accepted. Any null component throws `NullPointerException` before the instance exists.
