# LvcGitHeadSnapshot — Software Detailed Design

> **API Documentation:** [LvcGitHeadSnapshot.md](./LvcGitHeadSnapshot.md)  
> **Source File:** [LvcGitHeadSnapshot.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcGitHeadSnapshot.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. `capture()`](#5-capture)
- [6. `restore()`](#6-restore)


## Usage

The record is a save-and-replay pair for the HEAD pointer: capture the branch and commit before an operation that moves HEAD, and restore them if the operation has to be abandoned. It performs its own JGit open/close cycle around the repository directory in both methods, so it can be used from a synchronous GUI action or an asynchronous task without passing a `Repository` across threads. No in-tree code calls it at this revision - `LvcGitBranchOps` and `LvcGitUndoOps` work on already-open `Repository` instances instead - but it remains the only helper that records branch plus commit as a self-contained, path-restorable value. Instances are immutable strings and carry no thread affinity once captured.

---

## 1. Overview

The type exists to make a HEAD position storable. JGit hands out a `Repository`-bound view of HEAD, and the branch-vs-detached distinction is encoded in the same string: `getFullBranch()` returns `refs/heads/<name>` for a local branch and the commit id for a detached HEAD. Capturing both that string and the resolved commit id lets `restore` pick the right operation later without any additional flag.

`capture` reads two values through a short-lived `Git`: the full branch name, and `repository.resolve(Constants.HEAD)` converted with `ObjectId.getName()`. Both are stored as plain `String`s, so the record holds no reference to the repository and cannot be invalidated by closing it. The nullable components reflect the two ways HEAD can be absent: an unborn branch resolves to `null` (nothing committed yet), and a repository that cannot report a ref gives a `null` branch name.

`restore` reopens the repository and prefers the branch: only a `fullBranch` starting with `Constants.R_HEADS` triggers a checkout by short branch name. Anything else - most importantly the commit id recorded for a detached HEAD - is skipped, and the `commitId` component is checked out instead, which reproduces the detached state. Because the branch is stored by name rather than by commit id, restoring a branch returns HEAD to that branch's *current* tip, not necessarily to the commit it pointed at during capture; only the detached path is pinned to an exact object. With both components `null` the method opens and closes the repository and returns without moving HEAD, so a snapshot taken from an unborn repository restores silently rather than throwing.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcGitHeadSnapshot.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcGitHeadSnapshot.java
skinparam packageStyle rectangle

rectangle "LvcGitHeadSnapshot.java" <<FileLevel>> as file_LvcGitHeadSnapshot {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcGitHeadSnapshot {
    component "LvcGitHeadSnapshot.java::<b>LvcGitHeadSnapshot()</b>" <<FunctionLevel>> as m_1
    component "LvcGitHeadSnapshot.java::<b>capture()</b>" <<FunctionLevel>> as m_2
    component "LvcGitHeadSnapshot.java::<b>restore()</b>" <<FunctionLevel>> as m_3
  }
}

cloud "checkout()" as ext_2
cloud "resolve()" as ext_1

m_1 <--> m_2
m_1 --> ext_1
m_1 <--> m_1
m_1 --> m_3
m_1 --> ext_2
m_2 --> ext_1
m_2 <--> m_1
m_3 --> ext_2
@enduml
```

PlantUML sources: [light theme](LvcGitHeadSnapshot_decomposition_light.puml) · [dark theme](LvcGitHeadSnapshot_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.git;
```

```java
import java.io.IOException;
import java.nio.file.Path;
import javax.annotation.Nullable;
import org.eclipse.jgit.api.Git;
import org.eclipse.jgit.api.errors.GitAPIException;
import org.eclipse.jgit.lib.Constants;
import org.eclipse.jgit.lib.ObjectId;
```

- `java.io.IOException` - thrown by `capture` and by `Git.open` in `restore`.
- `java.nio.file.Path` - the repository directory both methods operate on.
- `javax.annotation.Nullable` - both record components may be absent.
- `org.eclipse.jgit.api.Git` - opens, reads, and closes the repository in each method.
- `org.eclipse.jgit.api.errors.GitAPIException` - declared by `restore` for checkout failures.
- `org.eclipse.jgit.lib.Constants` - supplies `HEAD` and the `refs/heads/` prefix.
- `org.eclipse.jgit.lib.ObjectId` - the resolved HEAD object whose name is stored.

---

## 3. Class Declaration

```java
public record LvcGitHeadSnapshot(@Nullable String fullBranch, @Nullable String commitId)
{
```

A public record, so it is implicitly final and gets private final fields, canonical accessors, value-based `equals`/`hashCode`/`toString`, and an implicit canonical constructor. There is no explicit constructor, so the components are stored exactly as passed and nothing is validated or trimmed - the nullable annotations are documentation, not checks.

---

## 4. Instance Fields

```java
private final @Nullable String fullBranch;
private final @Nullable String commitId;
```

| Field | Type | Description |
|-------|------|-------------|
| `fullBranch` | `@Nullable String` | Full ref name (or detached commit id) reported by `Repository.getFullBranch()`; drives the branch-checkout case in `restore`. |
| `commitId` | `@Nullable String` | 40-character hex object name of the resolved `HEAD`; drives the detached checkout in `restore`. |

Both fields are assigned once by the canonical constructor and never mutated.

---

## 5. `capture()`

```java
public static LvcGitHeadSnapshot capture(Path repositoryDirectory) throws IOException
```

Opens the repository with `Git.open(repositoryDirectory.toFile())` in try-with-resources, reads `getFullBranch()` into a local, then resolves `Constants.HEAD` and converts the result with `ObjectId.getName()`, substituting `null` when the resolution returned `null`. It returns `new LvcGitHeadSnapshot(fullBranch, head == null ? null : head.getName())` before the `Git` instance is closed, so the snapshot never holds an open handle. No validation is performed on the directory beyond what `Git.open` does, so a missing or non-repository path surfaces as `IOException`; the branch name is not checked against `refs/heads/` here - that decision is deferred to `restore`.

---

## 6. `restore()`

```java
public void restore(Path repositoryDirectory) throws GitAPIException, IOException
```

Opens the repository, then branches on the captured values. A non-null `fullBranch` starting with `Constants.R_HEADS` is checked out by name after `substring(Constants.R_HEADS.length())`, and the method returns immediately; the short name keeps `git checkout` on the branch (attached HEAD) rather than detaching it. Otherwise a non-null `commitId` is checked out directly, which JGit performs as a detached checkout of that commit. If neither condition holds the method closes the repository and does nothing, without reporting an error. The checkout is not forced, so a working tree with conflicting local modifications throws `CheckoutConflictException`, a branch deleted or renamed after capture throws `RefNotFoundException`, and both propagate as `GitAPIException`; JGit's unchecked `JGitInternalException` is not caught either.
