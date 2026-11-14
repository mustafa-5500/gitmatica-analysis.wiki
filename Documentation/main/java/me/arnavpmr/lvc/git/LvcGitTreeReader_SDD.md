# LvcGitTreeReader — Software Detailed Design

> **API Documentation:** [LvcGitTreeReader.md](./LvcGitTreeReader.md)  
> **Source File:** [LvcGitTreeReader.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcGitTreeReader.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `readCommitTextFile()`](#5-readcommittextfile)
- [6. `readCommitFile()`](#6-readcommitfile)
- [7. `resolveCommit()`](#7-resolvecommit)


## Usage

Every code path that reads LVC content out of Git history goes through this class: history listing, semantic checkout, discard, export, overlay, merge resolution, and the remote-apply task all call `resolveCommit` to obtain a `RevCommit` and then `readCommitFile`/`readCommitTextFile` to obtain the manifest, hash indexes, and chunk objects from it. The caller owns the JGit `Repository` and `RevWalk` and is the only one who closes them; this class opens just a short-lived `TreeWalk` per read. Calls happen on whatever thread the caller runs on - synchronous GUI paths and asynchronous task threads alike - and the class itself is stateless, so the only threading requirement is that the caller's `Repository` and `RevWalk` are confined to that thread.

---

## 1. Overview

`LvcGitTreeReader` centralizes the "read a file from a commit's tree" operation so no caller has to hand-assemble a `TreeWalk`, and so missing content is consistently reported as `null` rather than being confused with an I/O error. It also owns the one revision-resolution rule in the codebase: a commit id can be supplied as a short SHA-1, a full SHA-1, a branch or tag name, or `HEAD`, and it is peeled to a commit the same way everywhere. That matters because commit ids cross a persistence boundary - the operation journal, refresh markers, overlay descriptors, and the remote protocol all store the id as a string and hand it back later.

The read methods are deliberately thin. `readCommitFile` uses `TreeWalk.forPath`, which both locates the entry in the commit's tree and reports absence by returning `null`; the object itself is opened from the repository and its bytes are copied into a new array. `readCommitTextFile` is a UTF-8 decode on top of that. Neither method validates content, decodes formats, or checks size - format handling belongs to the codecs (`LvcManifestJsonCodec`, `LvcHashIndexCodec`, `LvcChunkCodec`) and the callers that use them.

The invariant the class protects is ownership: it never closes or mutates the supplied `Repository` or `RevWalk`, and it never returns a JGit handle that outlives its scope. Only the `TreeWalk` it creates is closed, by try-with-resources. The returned `RevCommit` stays attached to the caller's walk, so the caller must keep that walk open while reading; the returned byte arrays and strings are independent copies.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcGitTreeReader.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcGitTreeReader.java
skinparam packageStyle rectangle

rectangle "LvcGitTreeReader.java" <<FileLevel>> as file_LvcGitTreeReader {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcGitTreeReader {
    component "LvcGitTreeReader.java::<b>LvcGitTreeReader()</b>" <<FunctionLevel>> as m_1
    component "LvcGitTreeReader.java::<b>readCommitFile()</b>" <<FunctionLevel>> as m_2
    component "LvcGitTreeReader.java::<b>readCommitTextFile()</b>" <<FunctionLevel>> as m_3
    component "LvcGitTreeReader.java::<b>resolveCommit()</b>" <<FunctionLevel>> as m_4
  }
}

cloud "resolve()" as ext_1

m_3 <--> m_2
m_4 --> ext_1
@enduml
```

PlantUML sources: [light theme](LvcGitTreeReader_decomposition_light.puml) · [dark theme](LvcGitTreeReader_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.git;
```

```java
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.util.Objects;
import javax.annotation.Nullable;
import org.eclipse.jgit.lib.ObjectId;
import org.eclipse.jgit.lib.Repository;
import org.eclipse.jgit.revwalk.RevCommit;
import org.eclipse.jgit.revwalk.RevWalk;
import org.eclipse.jgit.treewalk.TreeWalk;
```

- `java.io.IOException` - declared by all three methods and used for the blank and unknown-commit failures.
- `java.nio.charset.StandardCharsets` - supplies UTF-8 when decoding a file read as text.
- `java.util.Objects` - `requireNonNull` guard on `commitId`.
- `javax.annotation.Nullable` - documents that the two read methods return `null` for an absent path.
- `org.eclipse.jgit.lib.ObjectId` / `org.eclipse.jgit.lib.Repository` - revision resolution and object access.
- `org.eclipse.jgit.revwalk.RevCommit` / `org.eclipse.jgit.revwalk.RevWalk` - the commit being read and its parser.
- `org.eclipse.jgit.treewalk.TreeWalk` - path lookup inside the commit tree.

---

## 3. Class Declaration

```java
public final class LvcGitTreeReader
{
```

`final` with a private constructor and only static methods: a stateless utility class with no extension point and no instance state.

---

## 4. Constructor

```java
private LvcGitTreeReader()
```

Empty private constructor that makes the utility class non-instantiable. It performs no initialization because there is no state.

---

## 5. `readCommitTextFile()`

```java
@Nullable
public static String readCommitTextFile(Repository repository, RevCommit commit, String path) throws IOException
```

Reads the bytes via `readCommitFile` and returns `null` immediately when they are `null`; otherwise it constructs `new String(bytes, StandardCharsets.UTF_8)`. Decoding never throws, so malformed UTF-8 surfaces as `U+FFFD` replacement characters instead of an `IOException` - the caller still has to validate the JSON or binary format it expects. No trimming, BOM handling, or newline normalization is applied. This is the path used for `lvc.json`, both by `LvcSemanticRepository.readCommitManifest` and by the history code that counts sub-regions at a commit.

---

## 6. `readCommitFile()`

```java
@Nullable
public static byte[] readCommitFile(Repository repository, RevCommit commit, String path) throws IOException
```

Opens `TreeWalk.forPath(repository, path, commit.getTree())` inside try-with-resources. A `null` walk means the commit tree has no entry at `path`, and the method returns `null` without opening any object. Otherwise it takes the entry's object id via `treeWalk.getObjectId(0)`, opens that object from the repository, and returns `ObjectLoader.getBytes()`; this loads the entire blob into a single byte array, so the method is not suitable for streaming very large objects. No object-type check is performed, so a tree entry that names a tree or a gitlink yields that object's raw bytes. A missing or corrupt object fails with JGit's `MissingObjectException` or `IncorrectObjectTypeException`, both `IOException`. Callers such as `LvcMergeObjectResolver` and `LvcSemanticRepository` treat a `null` return as their own error condition and throw messages such as `"Commit ... is missing LVC object: ..."`.

---

## 7. `resolveCommit()`

```java
public static RevCommit resolveCommit(Repository repository, RevWalk revWalk, String commitId) throws IOException
```

The method trims the argument after `Objects.requireNonNull(commitId, "commitId")`, rejects an empty result with `IOException("LVC commit id must not be blank")`, then tries `repository.resolve(trimmed + "^{commit}")` so a tag or branch expression is peeled to the commit it ultimately points at. If that returns `null` it retries `repository.resolve(trimmed)`; the plain result may name a non-commit object, and `revWalk.parseCommit` then fails with `IncorrectObjectTypeException`. When both resolutions return `null` the method throws `IOException("Unknown LVC commit: " + commitId)`, deliberately echoing the original, untrimmed argument so the log shows what the user or journal supplied. JGit's `RevisionSyntaxException` for a malformed expression and `AmbiguousObjectException` for an abbreviated id that matches several objects are `IOException` subclasses and propagate before the unknown-commit check. The returned commit is parsed into the caller's `RevWalk`, so the walk must stay open while the commit is in use.
