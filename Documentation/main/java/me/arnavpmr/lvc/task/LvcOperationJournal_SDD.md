# LvcOperationJournal — Software Detailed Design

> **API Documentation:** [LvcOperationJournal.md](./LvcOperationJournal.md)  
> **Source File:** [LvcOperationJournal.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcOperationJournal.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `write()` (target commit)](#6-write-target-commit)
- [7. `write()` (target branch)](#7-write-target-branch)
- [8. `write()` (previous head)](#8-write-previous-head)
- [9. `writeCheckout()`](#9-writecheckout)
- [10. `writeDeleteVersion()`](#10-writedeleteversion)
- [11. `write()` (core)](#11-write-core)
- [12. `read()`](#12-read)
- [13. `delete()`](#13-delete)
- [14. `quarantineCorruptJournals()`](#14-quarantinecorruptjournals)
- [15. `stagingDirectory()`](#15-stagingdirectory)
- [16. `gitLocalDirectory()`](#16-gitlocaldirectory)
- [17. `journalPath()`](#17-journalpath)
- [18. `plainRootJournalPath()`](#18-plainrootjournalpath)
- [19. `hiddenRootJournalPath()`](#19-hiddenrootjournalpath)
- [20. `journalCandidatePaths()`](#20-journalcandidatepaths)
- [21. `journalCleanupPaths()`](#21-journalcleanuppaths)
- [22. `readJournalFile()`](#22-readjournalfile)
- [23. `validateEntry()`](#23-validateentry)
- [24. `writeAtomic()`](#24-writeatomic)
- [25. `rotateBackups()`](#25-rotatebackups)
- [26. `backupPath()`](#26-backuppath)
- [27. `tempPath()`](#27-temppath)
- [28. `checksum()`](#28-checksum)
- [29. `updateChecksum()`](#29-updatechecksum)
- [30. `CorruptJournalException` (class)](#30-corruptjournalexception-class)
- [31. `CorruptJournalException()` (constructor)](#31-corruptjournalexception-constructor)
- [32. `repositoryDirectory()`](#32-repositorydirectory)
- [33. `corruptPaths()`](#33-corruptpaths)
- [34. `Operation` (enum)](#34-operation-enum)
- [35. `Entry` (record)](#35-entry-record)
- [36. `withChecksum()`](#36-withchecksum)


## Usage

`LvcOperationJournal` sits between the task engines that plan a durable change and the recovery UI that inspects a repository when a world is joined. Nothing constructs it: `write` is called on the client thread inside a task tick slice (`LvcSemanticInitProjectTask`, `LvcSemanticCommitTask`, `LvcSemanticClearTask`, `LvcSemanticDiscardTask`, `LvcSemanticCheckoutTask`, `LvcRemoteServerApplyTask`) or inside a Git workflow (`LvcBranchMergeOps`), while `read` and `quarantineCorruptJournals` are called from the world-join path (`LvcInterruptedOperationPrompts`, `LvcProjectRecoveryWorkflow`). Every method performs blocking file I/O on the caller's thread and the class keeps no state. A repository has at most one journal at a time, so a new `write` replaces the previous entry and only a completed or cancelled operation deletes it; there is no lock or epoch counter, the ordering guarantee comes from the single-threaded callers and from the atomic replace in `writeAtomic`.

---

## 1. Overview

The class exists because a Gitmatica operation has two halves that cannot be committed together: the Git state (HEAD, branch refs, the index/working tree) and the Minecraft world. A crash or disconnection between them leaves the repository claiming one version and the world showing another. The journal records the intent of the in-flight operation - which operation it is, which commit and branches it targets, what HEAD and its branch were before it started, and which coarse phase it reached - in a single small JSON file next to the repository metadata. Recovery code reads that file on the next session, decides whether the operation was world-mutating, and either resumes it from the recorded target or rolls the recorded `previousHead`/`previousBranch` back.

The file format is Gson-serialized `Entry` (pretty printed), stored as `JOURNAL_FILE` inside `gitLocalDirectory` - `.git` when it exists, otherwise the repository root, which is what makes the init operation journalable before `git init` runs. Three properties make the file trustworthy enough to act on: the entry carries a SHA-256 checksum over its identifying fields, every write goes through a temp file plus a forced atomic replace with a rotating three-generation backup, and reads walk a fixed list of twelve candidate paths (Git-dir primary and backups, root primary and backups, hidden root primary and backups) taking the first file that parses and validates. Corrupt candidates that cannot be recovered are reported together through `CorruptJournalException` and can be renamed aside by `quarantineCorruptJournals` so the repository stops being blocked.

Nested types:
- `CorruptJournalException`  -  public static checked exception raised by `read` when candidates exist but none validates; carries `repositoryDirectory` and the immutable `corruptPaths` list, and has a private constructor.
- `Operation`  -  public enum naming the guarded operation; constants `INIT`, `SAVE`, `UPDATE_AREAS`, `CHECKOUT`, `DISCARD`, `CLEAR`, `MERGE`, `DELETE_VERSION`.
- `Entry`  -  public record that is the on-disk payload, with components `schemaVersion`, `operation`, `repositoryDirectory`, `targetCommit`, `targetBranch`, `sourceBranch`, `previousHead`, `previousBranch`, `phase`, `startedAt`, `checksum`; it declares the private copy helper `withChecksum`.

---

## Decomposition Diagram

Function-level call decomposition for `LvcOperationJournal.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcOperationJournal.java
skinparam packageStyle rectangle

rectangle "LvcOperationJournal.java" <<FileLevel>> as file_LvcOperationJournal {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcOperationJournal {
    component "LvcOperationJournal.java::<b>CorruptJournalException()</b>" <<FunctionLevel>> as m_1
    component "LvcOperationJournal.java::<b>Entry()</b>" <<FunctionLevel>> as m_2
    component "LvcOperationJournal.java::<b>LvcOperationJournal()</b>" <<FunctionLevel>> as m_3
    component "LvcOperationJournal.java::<b>backupPath()</b>" <<FunctionLevel>> as m_4
    component "LvcOperationJournal.java::<b>checksum()</b>" <<FunctionLevel>> as m_5
    component "LvcOperationJournal.java::<b>corruptPaths()</b>" <<FunctionLevel>> as m_6
    component "LvcOperationJournal.java::<b>delete()</b>" <<FunctionLevel>> as m_7
    component "LvcOperationJournal.java::<b>gitLocalDirectory()</b>" <<FunctionLevel>> as m_8
    component "LvcOperationJournal.java::<b>hiddenRootJournalPath()</b>" <<FunctionLevel>> as m_9
    component "LvcOperationJournal.java::<b>journalCandidatePaths()</b>" <<FunctionLevel>> as m_10
    component "LvcOperationJournal.java::<b>journalCleanupPaths()</b>" <<FunctionLevel>> as m_11
    component "LvcOperationJournal.java::<b>journalPath()</b>" <<FunctionLevel>> as m_12
    component "LvcOperationJournal.java::<b>plainRootJournalPath()</b>" <<FunctionLevel>> as m_13
    component "LvcOperationJournal.java::<b>quarantineCorruptJournals()</b>" <<FunctionLevel>> as m_14
    component "LvcOperationJournal.java::<b>read()</b>" <<FunctionLevel>> as m_15
    component "LvcOperationJournal.java::<b>readJournalFile()</b>" <<FunctionLevel>> as m_16
    component "LvcOperationJournal.java::<b>repositoryDirectory()</b>" <<FunctionLevel>> as m_17
    component "LvcOperationJournal.java::<b>rotateBackups()</b>" <<FunctionLevel>> as m_18
    component "LvcOperationJournal.java::<b>stagingDirectory()</b>" <<FunctionLevel>> as m_19
    component "LvcOperationJournal.java::<b>tempPath()</b>" <<FunctionLevel>> as m_20
    component "LvcOperationJournal.java::<b>updateChecksum()</b>" <<FunctionLevel>> as m_21
    component "LvcOperationJournal.java::<b>validateEntry()</b>" <<FunctionLevel>> as m_22
    component "LvcOperationJournal.java::<b>withChecksum()</b>" <<FunctionLevel>> as m_23
    component "LvcOperationJournal.java::<b>write()</b>" <<FunctionLevel>> as m_24
    component "LvcOperationJournal.java::<b>writeAtomic()</b>" <<FunctionLevel>> as m_25
    component "LvcOperationJournal.java::<b>writeCheckout()</b>" <<FunctionLevel>> as m_26
    component "LvcOperationJournal.java::<b>writeDeleteVersion()</b>" <<FunctionLevel>> as m_27
  }
}

cloud "exists()" as ext_5
cloud "forceDirectory()" as ext_12
cloud "forceFile()" as ext_8
cloud "getInstance()" as ext_1
cloud "id()" as ext_9
cloud "moveReplacing()" as ext_7
cloud "normalize()" as ext_10
cloud "of()" as ext_3
cloud "operation()" as ext_2
cloud "readString()" as ext_6
cloud "resolve()" as ext_4
cloud "wrap()" as ext_11

m_2 <--> m_23
m_2 <--> m_2
m_5 --> ext_1
m_5 --> m_21
m_5 --> ext_2
m_5 <--> m_17
m_5 --> ext_3
m_7 <--> m_11
m_8 --> ext_4
m_9 --> ext_4
m_10 <--> m_12
m_10 <--> m_13
m_10 <--> m_9
m_10 --> ext_3
m_10 <--> m_4
m_11 <--> m_12
m_11 <--> m_13
m_11 <--> m_9
m_11 --> ext_3
m_11 <--> m_4
m_11 <--> m_20
m_12 <--> m_8
m_12 --> ext_4
m_13 --> ext_4
m_14 --> ext_5
m_14 <--> m_11
m_15 <--> m_10
m_15 <--> m_16
m_15 --> m_1
m_16 --> ext_6
m_16 --> m_22
m_18 <--> m_4
m_18 --> ext_5
m_18 --> ext_7
m_18 --> ext_8
m_19 <--> m_8
m_19 --> ext_4
m_19 --> ext_9
m_22 --> ext_2
m_22 <--> m_5
m_22 <--> m_23
m_23 <--> m_2
m_24 <--> m_2
m_24 --> ext_10
m_24 <--> m_23
m_24 <--> m_5
m_24 <--> m_12
m_24 --> m_25
m_25 <--> m_20
m_25 <--> m_4
m_25 <--> m_24
m_25 --> ext_11
m_25 --> m_18
m_25 --> ext_7
m_25 --> ext_8
m_25 --> ext_12
m_26 <--> m_24
m_27 <--> m_24
@enduml
```

PlantUML sources: [light theme](LvcOperationJournal_decomposition_light.puml) · [dark theme](LvcOperationJournal_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import java.io.IOException;
import java.nio.ByteBuffer;
import java.nio.charset.StandardCharsets;
import java.nio.channels.FileChannel;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardCopyOption;
import java.nio.file.StandardOpenOption;
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;
import java.time.Instant;
import java.util.ArrayList;
import java.util.HexFormat;
import java.util.List;
import java.util.Objects;
import javax.annotation.Nullable;
import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
import com.google.gson.JsonParseException;
import me.arnavpmr.lvc.storage.LvcAtomicFiles;
```

- `java.io.IOException`  -  the checked failure type of `write`, `read`, `delete`, `quarantineCorruptJournals`, `readJournalFile`, `writeAtomic` and `rotateBackups`.
- `java.nio.ByteBuffer`, `java.nio.channels.FileChannel`, `java.nio.file.StandardOpenOption`  -  the explicit temp-file write in `writeAtomic`, including the `force(true)` flush.
- `java.nio.charset.StandardCharsets`  -  UTF-8 for the journal text and for checksum input.
- `java.nio.file.Files`, `java.nio.file.Path`, `java.nio.file.StandardCopyOption`  -  existence and regular-file checks, directory creation, deletion, attribute-preserving copies and the quarantine rename.
- `java.security.MessageDigest`, `java.security.NoSuchAlgorithmException`, `java.util.HexFormat`  -  the SHA-256 digest and its lowercase hex rendering in `checksum`.
- `java.time.Instant`  -  the `startedAt` timestamp and the epoch-millisecond suffix used for quarantine names.
- `java.util.ArrayList`, `java.util.List`, `java.util.Objects`  -  accumulation of corrupt candidates in `read`, the fixed candidate/cleanup path lists, and the two argument null checks in the core writer.
- `javax.annotation.Nullable`  -  documents which `Entry` components and `write` parameters may be null.
- `com.google.gson.Gson`, `com.google.gson.GsonBuilder`, `com.google.gson.JsonParseException`  -  JSON serialization and parsing, and the parse-failure branch of `readJournalFile`.
- [`LvcAtomicFiles`](../storage/LvcAtomicFiles.md)  -  `moveReplacing`, `forceFile` and `forceDirectory`, which supply the atomic replace and the fsync calls `writeAtomic` and `rotateBackups` need.

---

## 3. Class Declaration

```java
public final class LvcOperationJournal
{
```

`final` with a private constructor: the class is a namespace over file-system conventions, not a service. It has no instance state, no superclass and no interface; the only polymorphism is the checked exception and the two data types nested inside it.

---

## 4. Instance Fields

```java
public static final String JOURNAL_FILE;
public static final String STAGING_DIRECTORY;
public static final int CURRENT_SCHEMA_VERSION;
public static final String PHASE_MERGE_GIT;
private static final String BACKUP_SUFFIX;
private static final String TEMP_SUFFIX;
private static final String CORRUPT_SUFFIX;
private static final int BACKUP_GENERATIONS;
private static final Gson GSON;
```

| Field | Type | Description |
|-------|------|-------------|
| `JOURNAL_FILE` | `String` | File name `"lvc-operation.json"`. Public so tests and recovery code can locate a legacy root journal without rebuilding the name. |
| `STAGING_DIRECTORY` | `String` | Directory name `"lvc-staging"`, resolved under `gitLocalDirectory` by `stagingDirectory` and shared with `LvcRefreshMarker`, which also stores its metadata there. |
| `CURRENT_SCHEMA_VERSION` | `int` | `3`, stamped into every entry written by `write` and compared against parsed entries in `validateEntry`; a higher version is rejected rather than downgraded. |
| `PHASE_MERGE_GIT` | `String` | `"merge_git"`, the phase `LvcBranchMergeOps` records while a merge is between its Git reset and its merge commit, and the value `LvcProjectRecoveryWorkflow` inspects before deciding a merge can be rolled back. |
| `BACKUP_SUFFIX` | `String` | `".bak"`, used by `backupPath` for generation 1 and as the prefix for numbered generations. |
| `TEMP_SUFFIX` | `String` | `".tmp"`, used by `tempPath` and matched by `quarantineCorruptJournals` when it deletes leftover temp files. |
| `CORRUPT_SUFFIX` | `String` | `".corrupt-"`, the prefix `quarantineCorruptJournals` appends the epoch millisecond to. |
| `BACKUP_GENERATIONS` | `int` | `3`, the number of backup generations written, read and deleted; it also bounds the loop in `rotateBackups`. |
| `GSON` | `Gson` | Shared `new GsonBuilder().setPrettyPrinting().create()` instance. Stateless and thread-safe for this usage; using one instance keeps read and write field names identical. |

---

## 5. Constructor

```java
private LvcOperationJournal()
```

Empty private constructor that documents and enforces the non-instantiable design: every member is static, so an instance would carry nothing.

---

## 6. `write()` (target commit)

```java
public static Entry write(Path repositoryDirectory, Operation operation, @Nullable String targetCommit,
                          @Nullable String phase) throws IOException
```

Convenience overload for operations without branch context. It calls the five-parameter overload with a `null` target branch, so the call chain runs through the four-, five- and seven-parameter overloads before reaching the private core, each step filling one more group of optional fields with `null`. The caller gets back the entry that was persisted, including the checksum computed inside the core. `LvcSemanticInitProjectTask`, `LvcSemanticCommitTask`, `LvcSemanticClearTask` and `LvcSemanticDiscardTask` use this shape for their `"capture"`, `"clear"` and lower-cased operation phases.

---

## 7. `write()` (target branch)

```java
public static Entry write(Path repositoryDirectory, Operation operation, @Nullable String targetCommit,
                          @Nullable String targetBranch, @Nullable String phase) throws IOException
```

Adds the destination branch and delegates to the seven-parameter overload with `null` source branch and previous head, so the resulting entry carries no rollback state at all. That is only sufficient for an operation whose Git side is recovered from the branch itself. No production caller uses this overload today; `LvcOperationRecoveryIntegrationTest` uses it to seed a merge journal whose fields it then asserts.

---

## 8. `write()` (previous head)

```java
public static Entry write(Path repositoryDirectory, Operation operation, @Nullable String targetCommit,
                          @Nullable String targetBranch, @Nullable String sourceBranch,
                          @Nullable String previousHead, @Nullable String phase) throws IOException
```

The longest public overload: it records the destination branch, the merged source branch and the commit HEAD pointed at before the operation, which is the minimum a merge rollback needs. It adds the last `null` (`previousBranch`) when forwarding to the private core. `LvcBranchMergeOps` writes it around each of a merge's two Git mutations - once with `PHASE_MERGE_GIT` while the Git side is in flux, then with `"restore"` once the reset or the merge commit is in place - which is what lets recovery distinguish a merge whose Git move started from one that finished. `LvcRemoteServerApplyTask` and `LvcProjectRecoveryWorkflow` use it for the same purpose on their merge paths.

---

## 9. `writeCheckout()`

```java
public static Entry writeCheckout(Path repositoryDirectory, @Nullable String targetCommit,
                                  @Nullable String targetBranch, @Nullable String previousHead,
                                  @Nullable String previousBranch, @Nullable String phase) throws IOException
```

A one-line delegation to the core with `Operation.CHECKOUT` and a `null` source branch, recording both previous-HEAD fields. Fixing the operation here keeps every checkout journal consistent: recovery can tell that HEAD has to be moved back and the world reapplied, without inspecting the caller. `LvcSemanticCheckoutTask` writes it with phase `"restore"` before it mutates the world, `LvcRemoteServerApplyTask` writes it in its `WRITE_JOURNAL` phase, and `LvcProjectRecoveryWorkflow` rewrites it when restarting or aborting an interrupted checkout.

---

## 10. `writeDeleteVersion()`

```java
public static Entry writeDeleteVersion(Path repositoryDirectory, @Nullable String targetCommit,
                                       @Nullable String targetBranch, @Nullable String previousHead,
                                       @Nullable String previousBranch, @Nullable String phase) throws IOException
```

Same shape as `writeCheckout`, but the entry records `Operation.DELETE_VERSION`, which tells recovery that the target branch must be reset to `targetCommit` instead of merely checking HEAD out. `LvcSemanticCheckoutTask` selects it when its `journalOperation` is `DELETE_VERSION`, and the abort path in `LvcProjectRecoveryWorkflow` writes a rollback entry of the same type before restarting the operation against the pre-delete commit.

---

## 11. `write()` (core)

```java
private static Entry write(Path repositoryDirectory, Operation operation, @Nullable String targetCommit,
                           @Nullable String targetBranch, @Nullable String sourceBranch,
                           @Nullable String previousHead, @Nullable String previousBranch,
                           @Nullable String phase) throws IOException
```

The only writer. It requires both mandatory arguments with `Objects.requireNonNull` (messages `"repositoryDirectory"` and `"operation"`), then builds an unsigned `Entry` from `CURRENT_SCHEMA_VERSION`, `operation.name()`, `repositoryDirectory.toAbsolutePath().normalize().toString()`, the five optional fields, `Instant.now().toString()` and a `null` checksum. It stamps `checksum(unsigned)` onto a copy and resolves the destination with `journalPath(repositoryDirectory)`, which means the physical location depends on whether `.git` exists at write time: before `git init` the journal lands at the repository root, afterwards inside `.git`. It creates the parent directory and serializes the entry with `GSON.toJson`, so the returned entry and the bytes on disk are the same document.

---

## 12. `read()`

```java
@Nullable
public static Entry read(Path repositoryDirectory) throws IOException
```

Iterates `journalCandidatePaths(repositoryDirectory)` in order. Non-regular files (missing paths, and directories) are skipped with `Files.isRegularFile`, so a `.tmp` leftover is never treated as committed intent; each remaining candidate goes through `readJournalFile`, and the first success is returned immediately. Failures are accumulated rather than thrown, so a corrupt primary silently falls back to a valid backup and the caller sees the recovered entry. Only when the loop ends with at least one failure and no success does it throw `CorruptJournalException` carrying that path list; with no candidate files at all it returns `null`, which callers interpret as "no interrupted operation".

---

## 13. `delete()`

```java
public static void delete(Path repositoryDirectory) throws IOException
```

Deletes every path returned by `journalCleanupPaths` with `Files.deleteIfExists`: the Git-directory primary, its three backups and its temp file, then the same five paths for the root location and again for the hidden-root location. Idempotence matters because the method runs both at the end of a successful operation and when cancelling interrupted work that may have only partially existed. It deliberately does not recurse, so the `lvc-staging` tree is cleaned separately by `LvcChunkStagingStore.deleteRecursivelyIfExists` in the callers.

---

## 14. `quarantineCorruptJournals()`

```java
public static void quarantineCorruptJournals(Path repositoryDirectory, List<Path> corruptPaths) throws IOException
```

Computes one suffix for the whole batch, `CORRUPT_SUFFIX + Instant.now().toEpochMilli()`, then renames every listed path that still exists to `<name>.corrupt-<millis>` in the same directory with `REPLACE_EXISTING`, preserving the file for diagnosis while freeing the journal names. It afterwards walks `journalCleanupPaths` a second time and deletes only the entries whose file name ends with `TEMP_SUFFIX`, because leftover temp files are garbage regardless of journal corruption. Missing paths are skipped by `Files.exists`, so a partially cleaned repository does not fail the operation. `LvcInterruptedOperationPrompts` and `LvcProjectRecoveryWorkflow` call it with `CorruptJournalException.corruptPaths()` and then let `read` return `null`.

---

## 15. `stagingDirectory()`

```java
public static Path stagingDirectory(Path repositoryDirectory, LvcOperationHandle handle)
```

Builds `<gitLocalDirectory>/lvc-staging/<handle id>` by resolving `STAGING_DIRECTORY` and then the handle's UUID string; it does not create anything. The UUID level is what keeps two concurrent tasks from sharing staged objects, and it lets an interrupted operation's partial objects be deleted by removing just that subdirectory or the whole `lvc-staging` tree without ever touching `objects/`, where published immutable objects live. `LvcSemanticInitProjectTask`, `LvcSemanticCommitTask` and the tests feed the result to `LvcChunkStagingStore`, which creates the directory on the first `writeObject`.

---

## 16. `gitLocalDirectory()`

```java
public static Path gitLocalDirectory(Path repositoryDirectory)
```

Returns `repositoryDirectory.resolve(".git")` when `Files.isDirectory` confirms it exists, otherwise `repositoryDirectory` itself. This one conditional is the compatibility hinge of the whole class: Gitmatica creates the repository before `git init` has necessarily run, so the journal, the refresh marker (`LvcRefreshMarker`) and the staging directory all have to live somewhere writable in that window. `Files.isDirectory` returns `false` for missing and unreadable paths instead of throwing, so the method has no checked failure and a null argument fails later in `Path.resolve` with a `NullPointerException`.

---

## 17. `journalPath()`

```java
private static Path journalPath(Path repositoryDirectory)
```

Returns `gitLocalDirectory(repositoryDirectory).resolve(JOURNAL_FILE)`: the primary write target used by `write` and the first read candidate. Nothing is written or checked here, and the result changes meaning over the life of a repository when `.git` appears, which is exactly why `read` keeps the root paths as fallbacks.

---

## 18. `plainRootJournalPath()`

```java
private static Path plainRootJournalPath(Path repositoryDirectory)
```

Returns `repositoryDirectory.resolve(JOURNAL_FILE)`, the location `write` used before `.git` existed and the second group of read candidates. It exists so an init journal written pre-`git init` remains readable after the repository is initialized.

---

## 19. `hiddenRootJournalPath()`

```java
private static Path hiddenRootJournalPath(Path repositoryDirectory)
```

Returns `repositoryDirectory.resolve("." + JOURNAL_FILE)`, i.e. `.lvc-operation.json`. It is the last fallback group: still read and still deleted, but no current code writes it. Keeping it in both lists means an older repository that used the hidden name cannot be blocked by a stale journal.

---

## 20. `journalCandidatePaths()`

```java
private static List<Path> journalCandidatePaths(Path repositoryDirectory)
```

Materializes the twelve read candidates in a fixed, deliberately ordered list: Git-directory primary, `.bak`, `.bak2`, `.bak3`; root primary and its three backups; hidden-root primary and its three backups. Ordering is the integrity policy - a fresh Git-directory journal always wins over a stale root or backup copy, and within one location the primary wins over its backups, which is what makes a missing or corrupt primary fall back to the previous generation. The list is rebuilt per call, contains no existence checks, and is never truncated, so callers may see paths that do not exist.

---

## 21. `journalCleanupPaths()`

```java
private static List<Path> journalCleanupPaths(Path repositoryDirectory)
```

Returns the fifteen paths that deletion and quarantine operate on: for each of the three locations the primary, three backups and the temp file, in the same order as the candidate list with the temp file inserted after the last backup. It is a strict superset of `journalCandidatePaths` - it adds the temp files - and it covers everything `writeAtomic` and `rotateBackups` can create, so `delete` cannot leave a generated artifact behind.

---

## 22. `readJournalFile()`

```java
private static Entry readJournalFile(Path path) throws IOException
```

Reads the file as UTF-8, deserializes it into `Entry` with `GSON`, and validates it with `validateEntry`. Gson failures (`JsonParseException`), validation failures (`IllegalArgumentException`) and unexpected nulls (`NullPointerException`) are all wrapped in `IOException("Invalid LVC operation journal: " + path)` with the original as cause, so the caller in `read` has a single exception type to catch per candidate and still learns which path failed. Truncated files, empty files, invalid JSON, unknown operation names and checksum mismatches all take this one path; a syntactically valid `null` document also does, because it reaches `validateEntry` as a null entry.

---

## 23. `validateEntry()`

```java
private static void validateEntry(Path path, @Nullable Entry entry)
```

Applies four checks in order. First, a null entry or a null/blank `operation` is rejected as `"Missing operation in " + path`. Second, `Operation.valueOf(entry.operation())` must succeed, which also rejects an operation name that differs only by case or whitespace because the string is not trimmed. Third, a non-null `schemaVersion` greater than `CURRENT_SCHEMA_VERSION` is rejected as `"Unsupported LVC operation journal schema ..."`; older versions and a null version are accepted without migration. Fourth, when `checksum` is non-null and non-blank, the digest is recomputed over `entry.withChecksum(null)` and compared with `equals`, failing with `"Invalid LVC operation journal checksum in " + path`. No other component is validated, so a structurally valid but semantically odd entry (null `repositoryDirectory`, null `startedAt`) passes - recovery code therefore treats the entry as a hint, not as authority.

---

## 24. `writeAtomic()`

```java
private static void writeAtomic(Path path, String json) throws IOException
```

Implements the durability protocol. The JSON is encoded to UTF-8 and written in one `FileChannel.write` to `tempPath(path)` opened with `CREATE`, `TRUNCATE_EXISTING` and `WRITE`, then flushed with `channel.force(true)`; the parent directory is created first. `rotateBackups(path)` shifts the older generations while the primary is still intact, then `LvcAtomicFiles.moveReplacing(temp, path)` swaps the temp file into place (atomic move, falling back to a plain `REPLACE_EXISTING` move when the file system rejects `ATOMIC_MOVE`). The last block copies the new primary onto `.bak` with `COPY_ATTRIBUTES` and forces the backup file and the parent directory, so the backup chain is durable as well as the primary. If the process dies between the temp write and the move, only a `.tmp` file remains, and no reader considers it.

---

## 25. `rotateBackups()`

```java
private static void rotateBackups(Path path) throws IOException
```

Walks generations downward from `BACKUP_GENERATIONS` to 2: `.bak2` is moved to `.bak3` and `.bak` to `.bak2`, each only when the source exists, using the atomic replace helper. It then copies the existing primary to `.bak` and forces it, so the journal that is about to disappear from the primary name survives as the first backup. `writeAtomic` overwrites `.bak` again after the swap, which leaves the settled chain `.bak` = current, `.bak2` = previous, `.bak3` = the one before - two recoverable generations plus a mirror of the current file.

---

## 26. `backupPath()`

```java
private static Path backupPath(Path path, int generation)
```

Builds a sibling path by appending `BACKUP_SUFFIX` plus the generation number for values above 1, and the bare suffix for generation 1 or anything lower. It is a pure naming function shared by the writers and by the candidate and cleanup path builders that `read`, `delete` and `quarantineCorruptJournals` use, so the lists cannot drift apart; it performs no I/O and accepts out-of-range generations without validation, which the callers never pass.

---

## 27. `tempPath()`

```java
private static Path tempPath(Path path)
```

Returns the sibling named `<journal file name>.tmp`, the write-ahead staging location. Only `writeAtomic` writes it and only `delete` and `quarantineCorruptJournals` remove it; it is intentionally excluded from `journalCandidatePaths`, so a crash mid-write can never be mistaken for committed recovery intent.

---

## 28. `checksum()`

```java
private static String checksum(Entry entry)
```

Creates a SHA-256 `MessageDigest`, folds in ten components in a fixed order - `schemaVersion` (rendered `""` when null), `operation`, `repositoryDirectory`, `targetCommit`, `targetBranch`, `sourceBranch`, `previousHead`, `previousBranch`, `phase`, `startedAt` - and returns `HexFormat.of().formatHex(digest.digest())`. `checksum` itself is excluded, so `write` can digest the unsigned entry and `validateEntry` can digest a copy with the field cleared and compare. The only escape is `NoSuchAlgorithmException`, rethrown as `IllegalStateException("SHA-256 is unavailable")`, which every conforming JRE makes unreachable.

---

## 29. `updateChecksum()`

```java
private static void updateChecksum(MessageDigest digest, @Nullable String value)
```

Feeds one component into the digest with explicit framing: a null value becomes the empty string, the byte length is written as four big-endian bytes, and the UTF-8 bytes follow. The length prefix is what makes the digest unambiguous - without it, moving characters between adjacent fields would not change the hash. A consequence of the null-to-empty rule is that an absent component and an empty-string component are indistinguishable in the digest.

---

## 30. `CorruptJournalException` (class)

```java
public static final class CorruptJournalException extends IOException
```

The checked failure that separates "no journal" (`read` returning `null`) from "unreadable journal" (`read` throwing). Extending `IOException` lets every caller keep one `catch (IOException)` path, while the concrete type and its two accessors give recovery code the exact files to quarantine and the repository to report. The constructor is private, so the only source of instances is `read`.

---

## 31. `CorruptJournalException()` (constructor)

```java
private CorruptJournalException(Path repositoryDirectory, List<Path> corruptPaths)
```

Stores the repository directory, defensively copies the path list with `List.copyOf` (immutable, never null, order preserved from the candidate walk) and builds the message `"LVC operation journal is unreadable: " + corruptPaths` so the paths appear in logs without a custom formatter.

---

## 32. `repositoryDirectory()`

```java
public Path repositoryDirectory()
```

Returns the root the failing `read` was invoked with. Recovery code needs it to log the repository, re-run `write` when restarting an operation, and pass it back to `quarantineCorruptJournals` without carrying the path alongside the exception.

---

## 33. `corruptPaths()`

```java
public List<Path> corruptPaths()
```

Returns the immutable copy of the candidates that existed but failed validation, in candidate order. Temp files are absent by construction because they are not read candidates; a path listed here can still be a non-journal file that happened to occupy a journal name.

---

## 34. `Operation` (enum)

```java
public enum Operation
```

The vocabulary of journaled work, persisted as `name()` and parsed back through `valueOf` in `validateEntry`. The enum itself carries no data and no behavior; its meaning is entirely in how the callers and the recovery UI classify the constants. `LvcInterruptedOperationPrompts.isNonWorldMutatingOperation` treats `INIT`, `SAVE` and `UPDATE_AREAS` as safe to cancel (it deletes the staging tree and the journal), because those operations only publish objects and move Git. `LvcProjectRecoveryWorkflow` treats `CHECKOUT`, `DISCARD`, `CLEAR`, `MERGE` and `DELETE_VERSION` as world-mutating and offers resume or abort, because the world may already be partially changed. Adding a constant therefore requires reviewing both classifiers, not just the writers.

---

## 35. `Entry` (record)

```java
public record Entry(@Nullable Integer schemaVersion, String operation, String repositoryDirectory,
                    @Nullable String targetCommit, @Nullable String targetBranch,
                    @Nullable String sourceBranch, @Nullable String previousHead,
                    @Nullable String previousBranch, @Nullable String phase, String startedAt,
                    @Nullable String checksum)
```

The wire format and the in-memory value at once. Gson serializes each component by name and, on read, invokes the canonical constructor reflectively, so a JSON object missing a member yields null for it rather than a default - which is why `validateEntry` re-checks `operation` and why recovery must tolerate null optional fields. There is no compact constructor and no normalization: `repositoryDirectory` is whatever `write` put there (absolute, normalized) and `startedAt` is whatever `Instant.toString()` produced, so the record is a faithful copy of the file rather than a cleaned-up model. `schemaVersion` is boxed precisely so a hand-written or legacy file without the field can be distinguished from version `0`.

---

## 36. `withChecksum()`

```java
private Entry withChecksum(@Nullable String checksum)
```

Returns a new `Entry` built from all current components with only `checksum` replaced; it is the record's only mutator-like operation and does not modify `this`. `write` uses it to publish the digested copy, and `validateEntry` uses it to produce the unsigned copy that `checksum` is supposed to match. It stays private because a public setter for the digest would let callers forge a valid-looking entry, which is the one property the checksum exists to defend.
