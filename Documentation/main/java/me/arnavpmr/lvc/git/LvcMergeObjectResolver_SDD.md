# LvcMergeObjectResolver — Software Detailed Design

> **API Documentation:** [LvcMergeObjectResolver.md](./LvcMergeObjectResolver.md)  
> **Source File:** [LvcMergeObjectResolver.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcMergeObjectResolver.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `readChunk()`](#5-readchunk)
- [6. `ensureSiteObjects()`](#6-ensuresiteobjects)
- [7. `ensureObject()`](#7-ensureobject)
- [8. `readObjectFromAny()`](#8-readobjectfromany)


## Usage

`LvcMergeObjectResolver` is an internal collaborator of `LvcSemanticMergeEngine`, called while a merge walks the base, current and source manifests. The merge compares chunk contents that live in commit trees which are not checked out, so before it can read a chunk it has to bring the corresponding object file back into the working `objects/` directory; that is what `ensureObject` and `ensureSiteObjects` do, while `readChunk` decodes an object straight from a commit tree for comparison. Everything runs on the client thread as part of `LvcBranchMergeOps.mergeBranch`, before the merged files are written and committed, and the class holds no state between calls.

---

## 1. Overview

Gitmatica stores each chunk as a content-addressed file under `<repo>/objects/sha256/<first two hex chars>/<hex>.lvcchunk`, and a commit only contains the objects that were present when it was created. After checking out a branch, objects referenced by the other branch's commits are typically absent from the working tree, so a merge that resolves a chunk to the other side must first restore that file — otherwise the merged manifest would reference a path that does not exist.

`LvcMergeObjectResolver` encapsulates that restore step and the object lookup behind it. It never writes Git objects: reads go through `LvcGitTreeReader.readCommitFile` against a `RevCommit` tree, and writes go through `LvcChunkStore.writeObjectIfMissing`, which is already idempotent. Invariants: a requested object is either present on disk after the call or an `IOException` is thrown; a `null` site, ref or candidate commit is treated as "not available" rather than an error; and no method mutates the manifest or the repository metadata.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcMergeObjectResolver.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcMergeObjectResolver.java
skinparam packageStyle rectangle

rectangle "LvcMergeObjectResolver.java" <<FileLevel>> as file_LvcMergeObjectResolver {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcMergeObjectResolver {
    component "LvcMergeObjectResolver.java::<b>LvcMergeObjectResolver()</b>" <<FunctionLevel>> as m_1
    component "LvcMergeObjectResolver.java::<b>ensureObject()</b>" <<FunctionLevel>> as m_2
    component "LvcMergeObjectResolver.java::<b>ensureSiteObjects()</b>" <<FunctionLevel>> as m_3
    component "LvcMergeObjectResolver.java::<b>readChunk()</b>" <<FunctionLevel>> as m_4
    component "LvcMergeObjectResolver.java::<b>readObjectFromAny()</b>" <<FunctionLevel>> as m_5
  }
}

cloud "LvcMergeChunkRef()" as ext_4
cloud "decode()" as ext_7
cloud "exists()" as ext_2
cloud "objectPath()" as ext_1
cloud "objectRepositoryPath()" as ext_6
cloud "readCommitFile()" as ext_5
cloud "writeObjectIfMissing()" as ext_3

m_2 --> ext_1
m_2 --> ext_2
m_2 <--> m_5
m_2 --> ext_3
m_3 --> m_2
m_3 --> ext_4
m_4 --> ext_5
m_4 --> ext_6
m_4 --> ext_7
m_5 --> ext_6
m_5 --> ext_5
@enduml
```

PlantUML sources: [light theme](LvcMergeObjectResolver_decomposition_light.puml) · [dark theme](LvcMergeObjectResolver_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.git;
```

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.HashSet;
import javax.annotation.Nullable;
import org.eclipse.jgit.lib.Repository;
import org.eclipse.jgit.revwalk.RevCommit;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.storage.LvcChunkCodec;
import me.arnavpmr.lvc.storage.LvcChunkStore;
```

- JGit (`Repository`, `RevCommit`)  -  reading blobs from a commit tree.
- Gitmatica storage (`LvcChunkStore`, `LvcChunkCodec`)  -  object path layout, the idempotent writer and chunk decoding.
- Gitmatica model (`LvcChunk`, `LvcManifest`)  -  the decoded payload and the site whose hashes drive the restore.
- Java (`IOException`, `Files`, `Path`, `HashSet`, `javax.annotation.Nullable`)  -  checked failures, the existence short-circuit, the object directory, hash de-duplication and nullable collaborators/parameters.

---

## 3. Class Declaration

```java
final class LvcMergeObjectResolver
{
```

Package-private and `final`: the resolver is an implementation detail of the merge package, with a private constructor and only static methods.

---

## 4. Constructor

```java
private LvcMergeObjectResolver()
```

Empty private constructor; the class holds no state and exists only to group the static resolution helpers.

---

## 5. `readChunk()`

```java
static LvcChunk readChunk(Repository repository, RevCommit commit, String objectId) throws IOException
```

Resolves the repository-relative path with `LvcChunkStore.objectRepositoryPath(objectId)` and reads it from `commit`'s tree through `LvcGitTreeReader.readCommitFile`. A `null` byte array means the commit's tree does not contain the object, which is reported as `IOException("Commit " + commit.getName() + " is missing LVC object: " + objectId)`. A present blob is passed to `LvcChunkCodec.decode`, whose own `IOException` propagates when the payload is truncated or has an unexpected format. The method performs no on-disk write; it is the read half used to compare three chunk versions during a semantic merge.

---

## 6. `ensureSiteObjects()`

```java
static void ensureSiteObjects(Path repositoryDirectory, Repository repository, RevCommit commit,
                              @Nullable LvcManifest.Site site) throws IOException
```

Returns immediately for a `null` site, which the merge engine passes when the chosen side of a conflict resolution has no site for that id. Otherwise it copies `site.fullHashes().values()` into a `HashSet` to collapse duplicate ids (several chunk keys can share one full hash) and calls `ensureObject(repositoryDirectory, repository, commit, null, null, new LvcMergeChunkRef(objectId, objectId))` for each. Both commits of the reference are null and the tracked hash equals the full hash, because a site-level restore only needs the object bytes and does not compare tracked versions. The first failing object aborts the merge with its `IOException`.

---

## 7. `ensureObject()`

```java
static void ensureObject(Path repositoryDirectory, Repository repository, @Nullable RevCommit primaryCommit,
                         @Nullable RevCommit secondaryCommit, @Nullable RevCommit fallbackCommit,
                         @Nullable LvcMergeChunkRef ref) throws IOException
```

A null `ref` returns immediately. The target path is computed with `LvcChunkStore.objectPath(repositoryDirectory, ref.fullHash())`, and if `Files.exists` is already true the method returns without opening any Git object — this is the common case once one side has been materialized. Otherwise it reads the bytes from the first commit in `readObjectFromAny` order (primary, secondary, fallback) and calls `LvcChunkStore.writeObjectIfMissing`, which recreates the parent directories and is itself a no-op if another caller wrote the file in the meantime. `ref.trackedHash()` is not used here; only the full hash identifies the stored blob.

---

## 8. `readObjectFromAny()`

```java
private static byte[] readObjectFromAny(Repository repository, String objectId, RevCommit... commits) throws IOException
```

Pre-computes `LvcChunkStore.objectRepositoryPath(objectId)` once, then iterates the varargs in order, skipping `null` entries so the callers can pass optional commits without branching. The first commit whose tree contains the path wins and its bytes are returned; a missing path is signalled by `LvcGitTreeReader.readCommitFile` returning `null`, not by an exception. When every candidate is exhausted the method throws `IOException("Missing LVC object needed for merge: " + objectId)`, because a chunk referenced by a merged manifest but absent from all three trees indicates repository corruption rather than an ordinary merge decision.
