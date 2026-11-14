# LvcRepository — Software Detailed Design

> **API Documentation:** [LvcRepository.md](./LvcRepository.md)  
> **Source File:** [LvcRepository.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/storage/LvcRepository.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `resolveHead()`](#6-resolvehead)
- [7. `commitFilePatterns()` (HEAD parent)](#7-commitfilepatterns-head-parent)
- [8. `commitFilePatternsWithParents()`](#8-commitfilepatternswithparents)
- [9. `commitFilePatterns()` (explicit parents)](#9-commitfilepatterns-explicit-parents)
- [10. `requireCommittableHead()`](#10-requirecommittablehead)
- [11. `openOrCreateGit()`](#11-openorcreategit)
- [12. `createCommit()`](#12-createcommit)
- [13. `createCommitBytes()`](#13-createcommitbytes)
- [14. `updateHead()`](#14-updatehead)


## Usage

[`LvcSemanticRepository`](./LvcSemanticRepository.md) uses the package-private `commitFilePatterns` overload to create the initial project commit and every semantic save commit, and [`LvcBranchMergeOps`](../git/LvcBranchMergeOps.md) uses `commitFilePatternsWithParents` to record a merge commit with the current tip and the merged tip as parents. Checkout, overlay, delete-version, and recovery code call `resolveHead` to distinguish an unborn project from one with history. The class is static and synchronous: it neither schedules work nor synchronizes repository access, so the task layer must not run two commits against the same project concurrently.

---

## 1. Overview

`LvcRepository` is the only place where Git commits for an LVC project are written. It does not use JGit's high-level `CommitCommand`; an LVC commit needs two custom headers (`lvc-version` and `x-created-by`), an arbitrary parent list for merges, and explicit control over when an unchanged change set becomes a commit. The class therefore stages files with `Git.add`, writes the tree from the repository index with `DirCache.writeTree`, inserts a hand-built commit object with `ObjectInserter`, and advances the branch with a compare-and-set `RefUpdate`.

The invariants are: commits are refused while `HEAD` is detached and already resolves to a commit; the ref update only succeeds if the ref still points at the expected first parent; and `allowEmpty=false` returns `null` instead of creating a commit when staging produces no changes. The commit tree is the whole Git index, not a tree filtered by the LVC pathspecs, so any unrelated staged content in the repository would also be committed. All JGit handles are closed with try-with-resources, and the class keeps no state between calls.

---

## Decomposition Diagram

Function-level call decomposition for `LvcRepository.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/storage/LvcRepository.java
skinparam packageStyle rectangle

rectangle "LvcRepository.java" <<FileLevel>> as file_LvcRepository {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcRepository {
    component "LvcRepository.java::<b>LvcRepository()</b>" <<FunctionLevel>> as m_1
    component "LvcRepository.java::<b>commitFilePatterns()</b>" <<FunctionLevel>> as m_2
    component "LvcRepository.java::<b>commitFilePatternsWithParents()</b>" <<FunctionLevel>> as m_3
    component "LvcRepository.java::<b>createCommit()</b>" <<FunctionLevel>> as m_4
    component "LvcRepository.java::<b>createCommitBytes()</b>" <<FunctionLevel>> as m_5
    component "LvcRepository.java::<b>openOrCreateGit()</b>" <<FunctionLevel>> as m_6
    component "LvcRepository.java::<b>requireCommittableHead()</b>" <<FunctionLevel>> as m_7
    component "LvcRepository.java::<b>resolveHead()</b>" <<FunctionLevel>> as m_8
    component "LvcRepository.java::<b>updateHead()</b>" <<FunctionLevel>> as m_9
  }
}

cloud "create()" as ext_4
cloud "init()" as ext_3
cloud "resolve()" as ext_2
cloud "toPersonIdent()" as ext_1

m_2 --> m_7
m_2 <--> m_4
m_3 <--> m_6
m_3 <--> m_2
m_4 --> ext_1
m_4 <--> m_5
m_4 --> m_9
m_6 --> ext_2
m_6 --> ext_3
m_7 --> ext_2
m_8 --> ext_4
m_8 --> ext_2
@enduml
```

PlantUML sources: [light theme](LvcRepository_decomposition_light.puml) · [dark theme](LvcRepository_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.storage;
```

```java
import me.arnavpmr.lvc.git.LvcGitBranchOps;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;
import javax.annotation.Nullable;
import org.eclipse.jgit.api.Git;
import org.eclipse.jgit.api.Status;
import org.eclipse.jgit.api.errors.GitAPIException;
import org.eclipse.jgit.dircache.DirCache;
import org.eclipse.jgit.lib.Constants;
import org.eclipse.jgit.lib.ObjectId;
import org.eclipse.jgit.lib.ObjectInserter;
import org.eclipse.jgit.lib.PersonIdent;
import org.eclipse.jgit.lib.RefUpdate;
import org.eclipse.jgit.lib.Repository;
import org.eclipse.jgit.revwalk.RevCommit;
import org.eclipse.jgit.revwalk.RevWalk;
import me.arnavpmr.lvc.LvcPlayerIdentity;
```

- JGit (`Git`, `Status`, `GitAPIException`, `DirCache`, `Constants`, `ObjectId`, `ObjectInserter`, `PersonIdent`, `RefUpdate`, `Repository`, `RevCommit`, `RevWalk`) — repository opening/initialization, staging, index tree writing, commit insertion, ref updates, and commit parsing.
- `java.io.IOException` and `java.nio.charset.StandardCharsets` — I/O failure propagation and UTF-8 commit payloads.
- `java.nio.file` (`Files`, `Path`) — locating `.git` and opening the repository directory.
- `java.util` (`ArrayList`, `List`, `Objects`) — defensive parent-list copy and null checks.
- `javax.annotation.Nullable` — marks optional return values and the optional expected parent id.
- `LvcGitBranchOps` — supplies `DEFAULT_BRANCH` (`"main"`) for initialization and the detached-`HEAD` error message.
- `LvcPlayerIdentity` — converts the player identity into the JGit `PersonIdent` used for author, committer, and reflog.

---

## 3. Class Declaration

```java
public final class LvcRepository
{
```

`final` with a private constructor and only static members: a non-instantiable namespace that centralizes commit mechanics; extension is neither needed nor allowed.

---

## 4. Instance Fields

```java
public static final int LVC_VERSION;
```

| Field | Type | Description |
|-------|------|-------------|
| `LVC_VERSION` | `int` | Commit layout version `1`, written into every commit as the `lvc-version` header so future readers can recognize the format. |

---

## 5. Constructor

```java
private LvcRepository()
```

Empty private constructor that prevents instantiation of the static helper. No repository handle or configuration is stored on an instance.

---

## 6. `resolveHead()`

```java
@Nullable
public static ObjectId resolveHead(Path directory) throws IOException
```

Opens `directory/.git` with `org.eclipse.jgit.storage.file.FileRepositoryBuilder.create` inside try-with-resources and returns `repository.resolve(Constants.HEAD)`. The call is read-only: it does not initialize a repository, write refs, or create directories. `HEAD` resolves to `null` whenever it cannot be resolved — an unborn branch or a directory with no repository metadata — while a malformed repository configuration or a failing ref read propagates as `IOException`. Because the whole `Repository` is closed after resolution, the returned `ObjectId` is a detached immutable value.

---

## 7. `commitFilePatterns()` (HEAD parent)

```java
@Nullable
static RevCommit commitFilePatterns(Path directory, LvcPlayerIdentity player, String message,
                                    List<String> filePatterns, boolean allowEmpty)
        throws IOException, GitAPIException
```

Package-private convenience form for ordinary commits. It calls `openOrCreateGit` and resolves `HEAD`; the parent list passed to the core routine is empty when `HEAD` is unborn and otherwise contains that single id. It then delegates with the same message, patterns, and `allowEmpty` value and returns the core result unchanged, including `null` for a skipped empty commit. This is the overload [`LvcSemanticRepository`](./LvcSemanticRepository.md) uses after writing `lvc.json`, `indexes`, and `objects`.

---

## 8. `commitFilePatternsWithParents()`

```java
@Nullable
public static RevCommit commitFilePatternsWithParents(Path directory, LvcPlayerIdentity player, String message,
                                                      List<String> filePatterns, List<ObjectId> parents,
                                                      boolean allowEmpty) throws IOException, GitAPIException
```

Public form for callers that control the parent list. It null-checks `directory`, opens or initializes the repository, and delegates to the core routine; unlike the HEAD-parent overload it does not resolve or substitute `HEAD`, so the caller supplies exactly the ids that should appear in the commit header. [`LvcBranchMergeOps`](../git/LvcBranchMergeOps.md) passes the current tip first and the merged tip second, with `allowEmpty=true`, so a semantic merge always produces a merge commit. The return value is the parsed `RevCommit`, or `null` when the core routine skips an empty commit.

---

## 9. `commitFilePatterns()` (explicit parents)

```java
@Nullable
private static RevCommit commitFilePatterns(Git git, LvcPlayerIdentity player, String message,
                                            List<String> filePatterns, List<ObjectId> parents,
                                            boolean allowEmpty) throws IOException, GitAPIException
```

This is the shared commit pipeline:

1. Require non-null `player`, `message`, `filePatterns`, and `parents`.
2. Call `requireCommittableHead` on the open repository; this runs before staging.
3. Copy `parents` into an `ArrayList` so the caller's list cannot change mid-operation.
4. Run `git.add()` once per pattern to stage new and modified files.
5. Run `git.add().setUpdate(true)` once per pattern to stage modifications and deletions of already tracked files, which is how removed object or index files enter the commit.
6. If `allowEmpty` is `false`, call `git.status().call()`; a clean status means there is nothing to record, so the method returns `null` without creating a commit.
7. Otherwise call `createCommit`, then parse the returned id with `RevWalk.parseCommit` and return that `RevCommit`.

`Status.isClean()` is evaluated on the whole work tree, including untracked paths outside the supplied patterns; in a dedicated LVC repository those paths normally do not exist. Empty commits are written when `allowEmpty=true` even if the index tree equals the first parent's tree.

---

## 10. `requireCommittableHead()`

```java
private static void requireCommittableHead(Repository repository) throws IOException
```

Reads `repository.getFullBranch()` and returns immediately when it starts with `Constants.R_HEADS`, which covers both an unborn `refs/heads/<branch>` and a branch with commits. If the name is not a local branch, it returns when `HEAD` cannot be resolved, covering a repository whose `HEAD` is not yet usable. The remaining case — `HEAD` resolves to a commit but is not on a local branch, i.e. a detached checkout — throws `IOException("LVC commit is disabled while HEAD is detached. Checkout " + LvcGitBranchOps.DEFAULT_BRANCH + " before committing.")`. Placing this check first means a detached repository is rejected even when the commit would otherwise have been skipped as empty.

---

## 11. `openOrCreateGit()`

```java
private static Git openOrCreateGit(Path directory) throws GitAPIException, IOException
```

If `directory/.git` is a directory, it returns `Git.open(directory.toFile())`; otherwise it runs `Git.init().setDirectory(directory.toFile()).setInitialBranch(LvcGitBranchOps.DEFAULT_BRANCH).call()`, creating a repository whose initial branch is `main`. The existence test uses `Files.isDirectory`, so a `.git` indirection file used by linked worktrees or submodule checkouts is not recognized and falls through to initialization. The caller owns the returned `Git` and closes it.

---

## 12. `createCommit()`

```java
private static ObjectId createCommit(Repository repository, LvcPlayerIdentity player, List<ObjectId> parents, String message) throws IOException
```

Converts the player with `player.toPersonIdent()` and opens an `ObjectInserter`. It reads the repository's `DirCache`, writes that index as a tree with `dirCache.writeTree(inserter)`, and inserts a commit object whose bytes come from `createCommitBytes`. After `inserter.flush()` it calls `updateHead`, passing the first parent (or `null` for a root commit) as the expected old ref value, and returns the commit id. The commit object is already in the object database when `updateHead` runs, so a rejected ref update leaves a valid but unreachable object behind; the method does not attempt to remove it.

---

## 13. `createCommitBytes()`

```java
private static byte[] createCommitBytes(ObjectId treeId, PersonIdent identity, List<ObjectId> parents, String message)
```

Builds the commit payload with a `StringBuilder` in this exact order: `tree <id>`, one `parent <id>` line per parent, `author <PersonIdent.toExternalString()>`, `committer <PersonIdent.toExternalString()>`, `lvc-version <LVC_VERSION>`, `x-created-by lvc`, an empty line, and `message` followed by a newline. The author and committer are the same identity and both use the string form produced by JGit, which includes the timestamp and timezone. The result is encoded as UTF-8. The method performs no message validation and no newline normalization; the semantic layer is responsible for rejecting blank messages.

---

## 14. `updateHead()`

```java
private static void updateHead(Repository repository, ObjectId commitId, PersonIdent identity, @Nullable ObjectId parent, String message) throws IOException
```

Chooses the ref to update: the current branch when `getFullBranch()` starts with `refs/heads`, otherwise `Constants.HEAD`. It obtains a `RefUpdate`, sets the new object id, sets the expected old id to `parent` or `ObjectId.zeroId()` for a root commit, sets the reflog identity, and sets the reflog message `commit: <message>` with `appendStatus` disabled, so JGit does not append the fast-forward/forced-update marker. The update is a compare-and-set: if the ref has moved, the expected-old-id check fails and the method throws `IOException("Failed to update HEAD for LVC commit: " + result)`. Only `RefUpdate.Result.NEW` and `FAST_FORWARD` are treated as success.
