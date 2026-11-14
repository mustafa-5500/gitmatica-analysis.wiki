# LvcOperationJournal

> **Software Detailed Documentation:** [LvcOperationJournal_SDD.md](./LvcOperationJournal_SDD.md)  
> **Source File:** [LvcOperationJournal.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcOperationJournal.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcOperationJournal (Constructor)](#lvcoperationjournal-constructor)
- [write (target commit)](#write-target-commit)
- [write (target branch)](#write-target-branch)
- [write (previous head)](#write-previous-head)
- [writeCheckout](#writecheckout)
- [writeDeleteVersion](#writedeleteversion)
- [write (core)](#write-core)
- [read](#read)
- [delete](#delete)
- [quarantineCorruptJournals](#quarantinecorruptjournals)
- [stagingDirectory](#stagingdirectory)
- [gitLocalDirectory](#gitlocaldirectory)
- [journalPath](#journalpath)
- [plainRootJournalPath](#plainrootjournalpath)
- [hiddenRootJournalPath](#hiddenrootjournalpath)
- [journalCandidatePaths](#journalcandidatepaths)
- [journalCleanupPaths](#journalcleanuppaths)
- [readJournalFile](#readjournalfile)
- [validateEntry](#validateentry)
- [writeAtomic](#writeatomic)
- [rotateBackups](#rotatebackups)
- [backupPath](#backuppath)
- [tempPath](#temppath)
- [checksum](#checksum)
- [updateChecksum](#updatechecksum)
- [CorruptJournalException (class)](#corruptjournalexception-class)
- [CorruptJournalException (Constructor)](#corruptjournalexception-constructor)
- [repositoryDirectory](#repositorydirectory)
- [corruptPaths](#corruptpaths)
- [Operation (enum)](#operation-enum)
- [Entry (record)](#entry-record)
- [withChecksum](#withchecksum)
- [See Also](#see-also)


## Usage

`LvcOperationJournal` is the durable record of the one world-mutating operation currently in flight for a repository. Tasks and Git workflows write it before they move HEAD or change the world (`LvcSemanticInitProjectTask`, `LvcSemanticCommitTask`, `LvcSemanticClearTask`, `LvcSemanticDiscardTask`, `LvcSemanticCheckoutTask`, `LvcRemoteServerApplyTask` and `LvcBranchMergeOps`), delete it once the operation has finished, and the recovery paths read it when a world is joined (`LvcInterruptedOperationPrompts`, `LvcProjectRecoveryWorkflow`) so an interrupted checkout, discard, clear, merge or delete-version can be resumed or rolled back. The type is a static utility that is never instantiated; every member takes the repository root and performs blocking file I/O on the calling thread. `write` throws `IOException` when the entry cannot be persisted, and `read` throws `CorruptJournalException` when candidate files exist but none passes validation. Because there is exactly one journal per repository, callers must not start a second operation while one is journaled.

---

## Decomposition Diagram

Function-level call decomposition for `LvcOperationJournal.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `JOURNAL_FILE` (`String`)  -  Journal file name `"lvc-operation.json"`, resolved inside the Git directory when one exists and at the repository root otherwise.
- `STAGING_DIRECTORY` (`String`)  -  Directory name `"lvc-staging"` under the Git directory that holds the per-operation chunk staging areas.
- `CURRENT_SCHEMA_VERSION` (`int`)  -  Schema version `3` stamped into every new entry; `validateEntry` rejects entries that declare a higher version.
- `PHASE_MERGE_GIT` (`String`)  -  Phase string `"merge_git"`, recorded by `LvcBranchMergeOps` while the merge is performing its Git reset; recovery compares against it before rolling a merge back.
- `BACKUP_SUFFIX` (`String`)  -  Private suffix `".bak"` of the first backup generation; generations 2 and 3 append their number (`".bak2"`, `".bak3"`).
- `TEMP_SUFFIX` (`String`)  -  Private suffix `".tmp"` of the staging file used for the atomic replace; temp files are never read as journals.
- `CORRUPT_SUFFIX` (`String`)  -  Private prefix `".corrupt-"` used by `quarantineCorruptJournals`, which appends the current epoch millisecond to it.
- `BACKUP_GENERATIONS` (`int`)  -  Private backup depth `3`; `read` consults generations 1 to 3 and `delete` removes all three.
- `GSON` (`Gson`)  -  Private pretty-printing `Gson` instance shared by serialization and parsing; no custom adapters are registered, so JSON names come from the record components.

---

## LvcOperationJournal (Constructor)

### Signature
```java
private LvcOperationJournal()
```

### Description
Private no-op constructor that keeps the constants-and-statics class non-instantiable.

### Parameters
None.

### Returns
`LvcOperationJournal` instance.

---

## write (target commit)

### Signature
```java
public static Entry write(Path repositoryDirectory, Operation operation, @Nullable String targetCommit,
                          @Nullable String phase) throws IOException
```

### Description
Writes an entry for an operation with no branch context. It delegates to the five-argument overload with a `null` target branch, which reaches the core writer: the two required arguments are null-checked, the entry is stamped with `CURRENT_SCHEMA_VERSION`, the absolute normalized repository path, `Instant.now()` and a computed checksum, and the pretty-printed JSON is persisted atomically. Returns the entry exactly as written.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root whose journal is written; non-null, otherwise `NullPointerException` with message `"repositoryDirectory"`. |
| `operation` | `Operation` | Operation being started; non-null and recorded by `name()`. |
| `targetCommit` | `String` | Commit the operation acts on, or `null` when it acts on none (`INIT`, `SAVE`, `UPDATE_AREAS`, `CLEAR`); stored verbatim without trimming. |
| `phase` | `String` | Short phase label stored in `phase()`, e.g. `"capture"`, `"clear"` or `"discard"`. |

### Returns
`Entry`  -  the persisted entry, including its `checksum`.

---

## write (target branch)

### Signature
```java
public static Entry write(Path repositoryDirectory, Operation operation, @Nullable String targetCommit,
                          @Nullable String targetBranch, @Nullable String phase) throws IOException
```

### Description
Writes an entry that also names the branch being moved, for callers with no previous HEAD to record. It delegates to the seven-argument overload with `null` source branch and previous head, so the entry carries no rollback state. Only `LvcOperationRecoveryIntegrationTest` uses this shape at present, to seed merge journals.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `operation` | `Operation` | Operation being started; non-null. |
| `targetCommit` | `String` | Commit the operation targets, or `null`. |
| `targetBranch` | `String` | Branch the operation acts on, or `null` when none applies. |
| `phase` | `String` | Short phase label stored in `phase()`. |

### Returns
`Entry`  -  the persisted entry, including its `checksum`.

---

## write (previous head)

### Signature
```java
public static Entry write(Path repositoryDirectory, Operation operation, @Nullable String targetCommit,
                          @Nullable String targetBranch, @Nullable String sourceBranch,
                          @Nullable String previousHead, @Nullable String phase) throws IOException
```

### Description
Writes an entry carrying the pre-operation Git state a rollback needs: the destination branch, the merged source branch and the HEAD commit from before the operation. It delegates to the core writer with a `null` previous branch. `LvcBranchMergeOps` writes it twice per merge (with `PHASE_MERGE_GIT` before the Git reset and `"restore"` after the commit), and `LvcRemoteServerApplyTask` and `LvcProjectRecoveryWorkflow` use it for merge entries.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `operation` | `Operation` | Operation being started; non-null, normally `MERGE`. |
| `targetCommit` | `String` | Commit to which the branch will point, or `null` while a merge commit does not exist yet. |
| `targetBranch` | `String` | Branch being moved, or `null`. |
| `sourceBranch` | `String` | Merged source branch, recorded for diagnostics and undo. |
| `previousHead` | `String` | Commit HEAD pointed at before the operation; the rollback target. |
| `phase` | `String` | Phase label, e.g. `PHASE_MERGE_GIT` or `"restore"`. |

### Returns
`Entry`  -  the persisted entry, including its `checksum`.

---

## writeCheckout

### Signature
```java
public static Entry writeCheckout(Path repositoryDirectory, @Nullable String targetCommit,
                                  @Nullable String targetBranch, @Nullable String previousHead,
                                  @Nullable String previousBranch, @Nullable String phase) throws IOException
```

### Description
Writes a `CHECKOUT` entry with both previous-HEAD fields set, which is the state a rollback must restore. It delegates to the core writer with `Operation.CHECKOUT` and a `null` source branch, so recovery knows the world has to be reapplied after the Git rollback. `LvcSemanticCheckoutTask`, `LvcRemoteServerApplyTask` and `LvcProjectRecoveryWorkflow` call it before moving HEAD.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `targetCommit` | `String` | Commit being checked out, or `null` when only the branch moves. |
| `targetBranch` | `String` | Branch being checked out, or `null` for a detached-commit checkout. |
| `previousHead` | `String` | Commit HEAD pointed at before the checkout; the rollback target. |
| `previousBranch` | `String` | Branch HEAD pointed at before the checkout, or `null` for a detached HEAD. |
| `phase` | `String` | Phase label; the semantic checkout task passes `"restore"`. |

### Returns
`Entry`  -  the persisted entry, including its `checksum`.

---

## writeDeleteVersion

### Signature
```java
public static Entry writeDeleteVersion(Path repositoryDirectory, @Nullable String targetCommit,
                                       @Nullable String targetBranch, @Nullable String previousHead,
                                       @Nullable String previousBranch, @Nullable String phase) throws IOException
```

### Description
Writes a `DELETE_VERSION` entry with the same shape as `writeCheckout`, using `Operation.DELETE_VERSION` so recovery resets the branch to the target commit instead of only moving HEAD. `LvcSemanticCheckoutTask` selects it when its journal operation is `DELETE_VERSION`, and the recovery workflow's delete-version path rewrites it before restarting.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `targetCommit` | `String` | Commit the branch is reset to, or `null`. |
| `targetBranch` | `String` | Branch being reset, or `null`. |
| `previousHead` | `String` | Commit HEAD pointed at before the operation; the rollback target. |
| `previousBranch` | `String` | Branch HEAD pointed at before the operation, or `null` for a detached HEAD. |
| `phase` | `String` | Phase label; the recovery paths pass `"restore"`. |

### Returns
`Entry`  -  the persisted entry, including its `checksum`.

---

## write (core)

### Signature
```java
private static Entry write(Path repositoryDirectory, Operation operation, @Nullable String targetCommit,
                           @Nullable String targetBranch, @Nullable String sourceBranch,
                           @Nullable String previousHead, @Nullable String previousBranch,
                           @Nullable String phase) throws IOException
```

### Description
The single writer behind every public overload. It null-checks `repositoryDirectory` and `operation`, builds an `Entry` with all supplied fields plus `Instant.now().toString()`, computes the checksum over a copy whose `checksum` is `null`, and returns the stamped copy. It resolves the destination with `journalPath` (the Git directory when `.git` exists, the repository root otherwise), creates the parent directory, and hands the JSON to `writeAtomic`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null, otherwise `NullPointerException` with message `"repositoryDirectory"`. |
| `operation` | `Operation` | Operation being journaled; non-null, otherwise `NullPointerException` with message `"operation"`. |
| `targetCommit` | `String` | Destination commit, or `null`. |
| `targetBranch` | `String` | Destination branch, or `null`. |
| `sourceBranch` | `String` | Merged source branch, or `null`. |
| `previousHead` | `String` | Commit HEAD pointed at before the operation, or `null`. |
| `previousBranch` | `String` | Branch HEAD pointed at before the operation, or `null`. |
| `phase` | `String` | Phase label, or `null`. |

### Returns
`Entry`  -  the entry that was serialized to disk.

---

## read

### Signature
```java
@Nullable
public static Entry read(Path repositoryDirectory) throws IOException
```

### Description
Returns the journal entry for the repository, or `null` when no candidate file exists. It walks `journalCandidatePaths` in order and skips paths that are not regular files, so a temp-only crash leftover is invisible; the first candidate that parses and validates wins. Candidates that exist but fail validation are collected, and if none succeeds they are raised together as `CorruptJournalException`; a corrupt primary followed by a valid backup is silently ignored in favour of the backup.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root whose journal is read; non-null in practice, since the path builders throw `NullPointerException` on a null root. |

### Returns
`Entry`  -  the recovered entry, or `null` when no journal file is present.

---

## delete

### Signature
```java
public static void delete(Path repositoryDirectory) throws IOException
```

### Description
Removes the journal and every file derived from it: for each of the three locations (Git directory, repository root, hidden root) the primary, its three backups and its temp file, as enumerated by `journalCleanupPaths`. It uses `Files.deleteIfExists`, so it is idempotent and tolerates partially written states. It runs as the last step of every successful operation and when an interrupted non-world-mutating operation is cancelled.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root whose journal artifacts are removed. |

### Returns
`void`

---

## quarantineCorruptJournals

### Signature
```java
public static void quarantineCorruptJournals(Path repositoryDirectory, List<Path> corruptPaths) throws IOException
```

### Description
Moves unreadable journals aside so the repository becomes usable again. Each supplied path that exists is renamed in place with the shared suffix `CORRUPT_SUFFIX + Instant.now().toEpochMilli()`, using `REPLACE_EXISTING`; afterward, leftover `*.tmp` files among the cleanup paths are deleted because a temp file is garbage even when the journals were unreadable. Quarantined files stay on disk for diagnosis.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root, used to enumerate the temp files to delete. |
| `corruptPaths` | `List<Path>` | Candidate paths reported by `CorruptJournalException.corruptPaths()`; non-null, and paths that no longer exist are skipped. |

### Returns
`void`

---

## stagingDirectory

### Signature
```java
public static Path stagingDirectory(Path repositoryDirectory, LvcOperationHandle handle)
```

### Description
Builds the per-operation staging directory `<gitLocalDirectory>/lvc-staging/<handle id>`, a path that is not created here. Each operation gets its own UUID subdirectory, so two operations cannot stage the same object, and the whole `lvc-staging` tree can be deleted when an interrupted operation is cancelled without touching published objects.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root whose Git-local directory holds the staging tree. |
| `handle` | `LvcOperationHandle` | Operation handle supplying the UUID directory name; non-null, otherwise `NullPointerException` from `handle.id()`. |

### Returns
`Path`  -  the staging directory for this operation; not created by this method.

---

## gitLocalDirectory

### Signature
```java
public static Path gitLocalDirectory(Path repositoryDirectory)
```

### Description
Resolves where Gitmatica keeps repository-local metadata: the `.git` directory when it exists, otherwise the repository root. It is the shared base for the journal, the refresh marker and the staging directory, and it is what makes the pre-`git init` init operation journalable. `Files.isDirectory` returns `false` rather than throwing for a missing path, so the method has no normal failure path.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root to inspect; non-null. |

### Returns
`Path`  -  `<root>/.git` when that is a directory, otherwise `repositoryDirectory` itself.

---

## journalPath

### Signature
```java
private static Path journalPath(Path repositoryDirectory)
```

### Description
Returns the primary write location, `gitLocalDirectory(repositoryDirectory).resolve(JOURNAL_FILE)`. Used by the core writer and as the first entry of the candidate and cleanup lists.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |

### Returns
`Path`  -  the primary journal path.

---

## plainRootJournalPath

### Signature
```java
private static Path plainRootJournalPath(Path repositoryDirectory)
```

### Description
Returns `repositoryDirectory.resolve(JOURNAL_FILE)`, the location used while no `.git` directory exists and a fallback read location afterwards.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |

### Returns
`Path`  -  the root-level journal path.

---

## hiddenRootJournalPath

### Signature
```java
private static Path hiddenRootJournalPath(Path repositoryDirectory)
```

### Description
Returns `repositoryDirectory.resolve("." + JOURNAL_FILE)`, i.e. `.lvc-operation.json`, the last fallback location. It is read and cleaned but never written by the current code.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |

### Returns
`Path`  -  the hidden root-level journal path.

---

## journalCandidatePaths

### Signature
```java
private static List<Path> journalCandidatePaths(Path repositoryDirectory)
```

### Description
Returns the twelve read candidates in priority order: the Git-directory journal and its three backups, the root journal and its three backups, then the hidden root journal and its three backups. Newest-location-first ordering means a repository that has a Git-directory journal never falls back to a stale root journal. The list is rebuilt on every call and may name paths that do not exist.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |

### Returns
`List<Path>`  -  twelve paths, primary before backups and the Git directory before the legacy locations.

---

## journalCleanupPaths

### Signature
```java
private static List<Path> journalCleanupPaths(Path repositoryDirectory)
```

### Description
Returns the fifteen paths that `delete` removes and that quarantine scans for temp files: the primary, three backups and the temp file for each of the three locations. It is a superset of `journalCandidatePaths`, adding the temp files.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |

### Returns
`List<Path>`  -  fifteen paths covering active, backup, temp and legacy locations.

---

## readJournalFile

### Signature
```java
private static Entry readJournalFile(Path path) throws IOException
```

### Description
Parses and validates a single file: it reads it as UTF-8, deserializes it into `Entry` with `GSON`, and runs `validateEntry`. `JsonParseException`, `IllegalArgumentException` and `NullPointerException` are all converted into `IOException("Invalid LVC operation journal: " + path)` with the cause attached, so callers handle one exception type. A JSON literal `null` deserializes to a null entry and is rejected by validation.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `path` | `Path` | Existing regular file to parse; non-null. |

### Returns
`Entry`  -  the validated entry read from `path`.

---

## validateEntry

### Signature
```java
private static void validateEntry(Path path, @Nullable Entry entry)
```

### Description
Enforces the integrity rules. It rejects a null entry or a null/blank `operation`, requires `operation` to be an exact `Operation` constant name through `Operation.valueOf`, rejects a `schemaVersion` newer than `CURRENT_SCHEMA_VERSION` (older or absent versions are accepted and never migrated), and, when a non-blank `checksum` is present, recomputes the digest over a copy with the checksum cleared and rejects a mismatch. Other components are not inspected, so a hand-edited file with a null `repositoryDirectory` or `startedAt` still validates.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `path` | `Path` | File the entry came from, used only in the exception messages. |
| `entry` | `Entry` | Parsed entry, possibly null when the JSON was `null`. |

### Returns
`void`

---

## writeAtomic

### Signature
```java
private static void writeAtomic(Path path, String json) throws IOException
```

### Description
Durably replaces the journal file. It writes the UTF-8 JSON to `<journal>.tmp` through a `FileChannel` opened with `CREATE`, `TRUNCATE_EXISTING` and `WRITE`, forces it with `channel.force(true)`, rotates the backups, and replaces the primary through `LvcAtomicFiles.moveReplacing`, which performs an atomic move and falls back to a plain replace when the file system rejects `ATOMIC_MOVE`. It then copies the new primary over `.bak` with `COPY_ATTRIBUTES`, forces the backup file and forces the parent directory, so both content and directory entry survive a crash. A failure can leave the temp file behind; `delete` and `quarantineCorruptJournals` clean it up.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `path` | `Path` | Primary journal path to create or replace. |
| `json` | `String` | Pretty-printed JSON document to persist; non-null. |

### Returns
`void`

---

## rotateBackups

### Signature
```java
private static void rotateBackups(Path path) throws IOException
```

### Description
Shifts the backup chain before the primary is replaced: `.bak2` becomes `.bak3`, the current `.bak` becomes `.bak2`, and the current primary is copied to `.bak` and forced. `writeAtomic` copies the freshly written primary over `.bak` afterwards, so the settled state is `.bak` = the journal just written, `.bak2` = the previous one and `.bak3` = the one before it, which is what lets `read` recover the last two operations from backups.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `path` | `Path` | Primary journal path whose backups are rotated. |

### Returns
`void`

---

## backupPath

### Signature
```java
private static Path backupPath(Path path, int generation)
```

### Description
Maps a generation number to its sibling name: generation 1 (and any value `<= 1`) yields `<name>.bak`, generation 2 yields `<name>.bak2`, and so on. The asymmetrical naming (suffix before the number) matches the names `read` and `delete` build, so both lists agree by construction. No I/O is performed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `path` | `Path` | Primary journal path the backup belongs to. |
| `generation` | `int` | Backup generation, normally `1` to `BACKUP_GENERATIONS`. |

### Returns
`Path`  -  the sibling path of the requested backup generation.

---

## tempPath

### Signature
```java
private static Path tempPath(Path path)
```

### Description
Returns the `<name>.tmp` sibling used as staging file for the atomic replace. Temp files are written by `writeAtomic` and deleted by `delete` and `quarantineCorruptJournals`; they are never read candidates, so a crash between write and rename cannot resurrect a half-written journal.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `path` | `Path` | Primary journal path the temp file belongs to. |

### Returns
`Path`  -  the sibling temp path.

---

## checksum

### Signature
```java
private static String checksum(Entry entry)
```

### Description
Computes a SHA-256 digest over ten identifying components in a fixed order (`schemaVersion`, `operation`, `repositoryDirectory`, `targetCommit`, `targetBranch`, `sourceBranch`, `previousHead`, `previousBranch`, `phase`, `startedAt`) and returns it as lowercase hex. Each value is length-prefixed by `updateChecksum`, so field boundaries are unambiguous. `NoSuchAlgorithmException` is rethrown as `IllegalStateException("SHA-256 is unavailable")`; `checksum` itself is never hashed, so the same digest can be computed for an entry read from disk.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `entry` | `Entry` | Entry to digest; its `checksum` component is ignored. |

### Returns
`String`  -  64-character lowercase hex digest.

---

## updateChecksum

### Signature
```java
private static void updateChecksum(MessageDigest digest, @Nullable String value)
```

### Description
Feeds one optional string into the digest: a null value is encoded as the empty string, then the length is written as four big-endian bytes followed by the UTF-8 bytes of the value. Because null and `""` produce identical bytes, an entry that omits a component and one that stores an empty string share a checksum.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `digest` | `MessageDigest` | Digest being accumulated; non-null. |
| `value` | `String` | Component value to fold in, or null for the empty string. |

### Returns
`void`

---

## CorruptJournalException (class)

### Signature
```java
public static final class CorruptJournalException extends IOException
```

### Description
Checked exception raised by `read` when at least one journal file exists but none is valid. It carries the repository root and the exact candidate paths that failed, which `LvcInterruptedOperationPrompts` and `LvcProjectRecoveryWorkflow` pass straight to `quarantineCorruptJournals`. The constructor is private, so the only instances come out of `read`.

### Parameters
None.

### Returns
`CorruptJournalException`  -  the exception type; instances are created only by `read`.

---

## CorruptJournalException (Constructor)

### Signature
```java
private CorruptJournalException(Path repositoryDirectory, List<Path> corruptPaths)
```

### Description
Builds the message `"LVC operation journal is unreadable: " + corruptPaths`, stores the repository directory, and stores `List.copyOf(corruptPaths)` so the exception's list is immutable and cannot be null.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root the failing read was invoked with. |
| `corruptPaths` | `List<Path>` | Candidate files that existed but failed validation; non-null, copied by the constructor. |

### Returns
`CorruptJournalException` instance.

---

## repositoryDirectory

### Signature
```java
public Path repositoryDirectory()
```

### Description
Returns the repository root the failing `read` was invoked with, so recovery code can act on the journal without carrying the path separately.

### Parameters
None.

### Returns
`Path`  -  the repository root passed to `read`.

---

## corruptPaths

### Signature
```java
public List<Path> corruptPaths()
```

### Description
Returns the immutable list of candidate files that existed but failed validation, in candidate order. Temp files never appear in it because they are not read candidates.

### Parameters
None.

### Returns
`List<Path>`  -  the failing paths, as passed to the constructor.

---

## Operation (enum)

### Signature
```java
public enum Operation
```

### Description
Identifies the operation a journal entry guards; the constant name is what `Entry.operation` persists and what recovery code compares against. The constants, and how the recovery code classifies them, are:

- `INIT`  -  project initialization: writes `lvc.json` and the first commit; treated as non-world-mutating and simply cancelled on world join.
- `SAVE`  -  a save-version commit; treated as non-world-mutating.
- `UPDATE_AREAS`  -  a commit that updates the tracked areas only; treated as non-world-mutating.
- `CHECKOUT`  -  moves HEAD to a commit or branch and applies it to the world.
- `DISCARD`  -  restores the working tree and the world to HEAD.
- `CLEAR`  -  clears the tracked regions.
- `MERGE`  -  a merge whose commit may already exist when the journal is written.
- `DELETE_VERSION`  -  moves a branch back to an earlier commit and applies it.

`CHECKOUT`, `DISCARD`, `CLEAR`, `MERGE` and `DELETE_VERSION` are the world-mutating operations the recovery dialog offers to resume or abort. No methods or fields are declared; `name()` and `valueOf` come from the JDK.

### Parameters
None.

### Returns
`Operation`  -  the enum type; constants are fixed at compile time.

---

## Entry (record)

### Signature
```java
public record Entry(@Nullable Integer schemaVersion, String operation, String repositoryDirectory,
                    @Nullable String targetCommit, @Nullable String targetBranch,
                    @Nullable String sourceBranch, @Nullable String previousHead,
                    @Nullable String previousBranch, @Nullable String phase, String startedAt,
                    @Nullable String checksum)
```

### Description
Immutable snapshot of one operation, serialized as pretty-printed JSON. No compact constructor is declared, so the canonical constructor validates nothing and deserialization of a missing field yields `null`; `read` therefore re-checks `operation`, `schemaVersion` and `checksum` in `validateEntry`. `schemaVersion` is the version the file was written with, `operation` the `Operation` name, `repositoryDirectory` the absolute normalized root, `targetCommit`/`targetBranch` the destination, `sourceBranch` the merged source, `previousHead`/`previousBranch` the pre-operation HEAD state for undo, `phase` a short label, `startedAt` an ISO-8601 instant string, and `checksum` the hex SHA-256 over the other ten components. The component accessors are implicit.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `schemaVersion` | `Integer` | Schema version written into the file; may be null in older or hand-written files. |
| `operation` | `String` | `Operation` constant name; required to be non-blank and valid. |
| `repositoryDirectory` | `String` | Absolute normalized repository path captured at write time. |
| `targetCommit` | `String` | Destination commit id, or null. |
| `targetBranch` | `String` | Destination branch name, or null. |
| `sourceBranch` | `String` | Merged source branch name, or null. |
| `previousHead` | `String` | Commit HEAD pointed at before the operation, or null. |
| `previousBranch` | `String` | Branch HEAD pointed at before the operation, or null for a detached HEAD. |
| `phase` | `String` | Short phase label, e.g. `"capture"`, `"restore"`, `"merge_git"`. |
| `startedAt` | `String` | `Instant.toString()` of the write. |
| `checksum` | `String` | Hex SHA-256 over the other components, or null on the copy used to compute it. |

### Returns
`Entry` instance.

---

## withChecksum

### Signature
```java
private Entry withChecksum(@Nullable String checksum)
```

### Description
Returns a copy of this entry with only `checksum` replaced; every other component is copied unchanged. `write` uses it to stamp the computed digest, and `validateEntry` uses it to recompute the digest of an entry read from disk. It is private so that callers cannot overwrite a digest on the records they hold.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `checksum` | `String` | Digest to store, or null to clear it. |

### Returns
`Entry`  -  a new entry differing only in `checksum`.

---

## See Also

- **Software Detailed Design:** [LvcOperationJournal_SDD.md](./LvcOperationJournal_SDD.md)
