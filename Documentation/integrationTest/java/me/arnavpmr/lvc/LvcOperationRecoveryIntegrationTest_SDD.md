# LvcOperationRecoveryIntegrationTest — Software Detailed Design

> **API Documentation:** [LvcOperationRecoveryIntegrationTest.md](./LvcOperationRecoveryIntegrationTest.md)  
> **Source File:** [LvcOperationRecoveryIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcOperationRecoveryIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `runAll()`](#5-runall)
- [6. `operationJournalWritesPrimaryBackupAndNoTemp()`](#6-operationjournalwritesprimarybackupandnotemp)
- [7. `operationJournalRejectsChecksumCorruption()`](#7-operationjournalrejectschecksumcorruption)
- [8. `operationJournalCanBeWrittenBeforeGitDirectoryExists()`](#8-operationjournalcanbewrittenbeforegitdirectoryexists)
- [9. `operationJournalIgnoresTempOnlyCrashLeftovers()`](#9-operationjournalignorestemponlycrashleftovers)
- [10. `operationJournalReadsPrimaryWhenBackupWasNeverCopied()`](#10-operationjournalreadsprimarywhenbackupwasnevercopied)
- [11. `operationJournalFallsBackToBackupWhenPrimaryIsMissing()`](#11-operationjournalfallsbacktobackupwhenprimaryismissing)
- [12. `operationJournalFallsBackToBackupWhenPrimaryIsCorrupt()`](#12-operationjournalfallsbacktobackupwhenprimaryiscorrupt)
- [13. `operationJournalQuarantinesCorruptRecoveryData()`](#13-operationjournalquarantinescorruptrecoverydata)
- [14. `operationJournalDeleteClearsActiveBackupTempAndLegacyLocations()`](#14-operationjournaldeleteclearsactivebackuptempandlegacylocations)
- [15. `interruptedStagingCleanupPreservesPublishedObjects()`](#15-interruptedstagingcleanuppreservespublishedobjects)
- [16. `refreshMarkerSurvivesUntilOverlayCleanup()`](#16-refreshmarkersurvivesuntiloverlaycleanup)
- [17. `transientOverlayRemovalRecordsRefreshIntent()`](#17-transientoverlayremovalrecordsrefreshintent)
- [18. `createGitRepositoryDirectory()`](#18-creategitrepositorydirectory)
- [19. `gitJournalPath()`](#19-gitjournalpath)
- [20. `backupPath()` (Path)](#20-backuppath-path)
- [21. `backupPath()` (Path, int)](#21-backuppath-path-int)
- [22. `tempPath()`](#22-temppath)
- [23. `validJournalJson()`](#23-validjournaljson)
- [24. `allCurrentAndLegacyJournalPaths()`](#24-allcurrentandlegacyjournalpaths)
- [25. `corruptJournalCount()`](#25-corruptjournalcount)


## Usage

This suite is the recovery half of the verification stack: `LvcOperationJournal`, `LvcRefreshMarker` and `LvcChunkStagingStore` only matter after a crash or a logout, so their file layouts are pinned here instead of in production code. It is called from `LvcIntegrationTestSuite.runAll()` and therefore runs under the Gradle `integrationTest` task, before any client or world exists. All work is synchronous filesystem I/O against fresh temp directories; no JGit object database is created and no Minecraft class is touched, so the cases can assert absolute paths and raw file bytes directly. The pairing invariant is that recovery may delete journals, backups, temp files and staging directories, but never published chunk objects.

---

## 1. Overview

`LvcOperationRecoveryIntegrationTest` exercises the on-disk state that lets Gitmatica resume or roll back an interrupted Git operation. It covers `LvcOperationJournal` end to end  -  atomic write producing a primary plus a `.bak` backup with no leftover `.tmp`, checksum validation, the pre-`git init` root fallback, three-generation backup fallback, quarantine of unreadable journals, and deletion of all current and legacy journal locations  -  then covers the two remaining recovery artefacts: the `lvc-staging` directory cleaned by `LvcChunkStagingStore.deleteRecursivelyIfExists`, and the `LvcRefreshMarker` that records a pending overlay reload.

Key collaborators are the journal, marker and staging classes under test plus `LvcChunkStore` as the owner of published objects and `LvcTrackingOverlayService`, whose `closeTrackingOverlay`/`removeTrackingOverlay` split decides whether a reload is needed. The invariants are: a `.tmp` file alone is never recovery intent; an unparseable primary falls back to a backup, and only when every committed candidate is unreadable is `CorruptJournalException` raised; quarantine moves corrupt journals aside so the project stays usable; delete clears every historical layout; and staging cleanup must leave published objects untouched. Every assertion is either a file-existence check or an equality on an `Entry` field, so a layout change shows up as a concrete path mismatch.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcOperationRecoveryIntegrationTest.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcOperationRecoveryIntegrationTest.java
skinparam packageStyle rectangle

rectangle "LvcOperationRecoveryIntegrationTest.java" <<FileLevel>> as file_LvcOperationRecoveryIntegrationTest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcOperationRecoveryIntegrationTest {
    component "LvcOperationRecoveryIntegrationTest.java::<b>LvcOperationRecoveryIntegrationTest()</b>" <<FunctionLevel>> as m_1
    component "LvcOperationRecoveryIntegrationTest.java::<b>allCurrentAndLegacyJournalPaths()</b>" <<FunctionLevel>> as m_2
    component "LvcOperationRecoveryIntegrationTest.java::<b>backupPath()</b>" <<FunctionLevel>> as m_3
    component "LvcOperationRecoveryIntegrationTest.java::<b>corruptJournalCount()</b>" <<FunctionLevel>> as m_4
    component "LvcOperationRecoveryIntegrationTest.java::<b>createGitRepositoryDirectory()</b>" <<FunctionLevel>> as m_5
    component "LvcOperationRecoveryIntegrationTest.java::<b>gitJournalPath()</b>" <<FunctionLevel>> as m_6
    component "LvcOperationRecoveryIntegrationTest.java::<b>interruptedStagingCleanupPreservesPublishedObjects()</b>" <<FunctionLevel>> as m_7
    component "LvcOperationRecoveryIntegrationTest.java::<b>operationJournalCanBeWrittenBeforeGitDirectoryExists()</b>" <<FunctionLevel>> as m_8
    component "LvcOperationRecoveryIntegrationTest.java::<b>operationJournalDeleteClearsActiveBackupTempAndLegacyLocations()</b>" <<FunctionLevel>> as m_9
    component "LvcOperationRecoveryIntegrationTest.java::<b>operationJournalFallsBackToBackupWhenPrimaryIsCorrupt()</b>" <<FunctionLevel>> as m_10
    component "LvcOperationRecoveryIntegrationTest.java::<b>operationJournalFallsBackToBackupWhenPrimaryIsMissing()</b>" <<FunctionLevel>> as m_11
    component "LvcOperationRecoveryIntegrationTest.java::<b>operationJournalIgnoresTempOnlyCrashLeftovers()</b>" <<FunctionLevel>> as m_12
    component "LvcOperationRecoveryIntegrationTest.java::<b>operationJournalQuarantinesCorruptRecoveryData()</b>" <<FunctionLevel>> as m_13
    component "LvcOperationRecoveryIntegrationTest.java::<b>operationJournalReadsPrimaryWhenBackupWasNeverCopied()</b>" <<FunctionLevel>> as m_14
    component "LvcOperationRecoveryIntegrationTest.java::<b>operationJournalRejectsChecksumCorruption()</b>" <<FunctionLevel>> as m_15
    component "LvcOperationRecoveryIntegrationTest.java::<b>operationJournalWritesPrimaryBackupAndNoTemp()</b>" <<FunctionLevel>> as m_16
    component "LvcOperationRecoveryIntegrationTest.java::<b>refreshMarkerSurvivesUntilOverlayCleanup()</b>" <<FunctionLevel>> as m_17
    component "LvcOperationRecoveryIntegrationTest.java::<b>runAll()</b>" <<FunctionLevel>> as m_18
    component "LvcOperationRecoveryIntegrationTest.java::<b>tempPath()</b>" <<FunctionLevel>> as m_19
    component "LvcOperationRecoveryIntegrationTest.java::<b>transientOverlayRemovalRecordsRefreshIntent()</b>" <<FunctionLevel>> as m_20
    component "LvcOperationRecoveryIntegrationTest.java::<b>validJournalJson()</b>" <<FunctionLevel>> as m_21
  }
}

cloud "LvcChunkStagingStore()" as ext_7
cloud "LvcOperationHandle()" as ext_6
cloud "assertEquals()" as ext_19
cloud "assertTrue()" as ext_15
cloud "checksum()" as ext_26
cloud "closeTrackingOverlay()" as ext_31
cloud "contains()" as ext_4
cloud "corruptPaths()" as ext_22
cloud "count()" as ext_5
cloud "delete()" as ext_14
cloud "deleteRecursivelyIfExists()" as ext_13
cloud "exists()" as ext_16
cloud "filter()" as ext_3
cloud "normalize()" as ext_27
cloud "objectId()" as ext_9
cloud "objectPath()" as ext_17
cloud "of()" as ext_1
cloud "operation()" as ext_20
cloud "quarantineCorruptJournals()" as ext_23
cloud "read()" as ext_18
cloud "readString()" as ext_24
cloud "reason()" as ext_29
cloud "removeTrackingOverlay()" as ext_32
cloud "repositoryDirectory()" as ext_28
cloud "resolve()" as ext_2
cloud "run()" as ext_30
cloud "stagingDirectory()" as ext_8
cloud "write()" as ext_12
cloud "writeCheckout()" as ext_25
cloud "writeObject()" as ext_10
cloud "writeObjectIfMissing()" as ext_11
cloud "writeString()" as ext_21

m_2 --> ext_1
m_2 --> ext_2
m_2 <--> m_3
m_2 <--> m_19
m_4 --> ext_3
m_4 --> ext_4
m_4 --> ext_5
m_5 --> ext_2
m_6 --> ext_2
m_7 <--> m_5
m_7 --> ext_6
m_7 --> ext_2
m_7 --> ext_7
m_7 --> ext_8
m_7 --> ext_9
m_7 --> ext_10
m_7 --> ext_11
m_7 --> ext_12
m_7 --> ext_13
m_7 --> ext_14
m_7 --> ext_15
m_7 --> ext_16
m_7 --> ext_17
m_7 <--> m_6
m_7 <--> m_3
m_8 --> ext_12
m_8 --> ext_2
m_8 --> ext_18
m_8 --> ext_15
m_8 --> ext_19
m_8 --> ext_20
m_9 <--> m_5
m_9 <--> m_2
m_9 --> ext_21
m_9 --> ext_14
m_9 --> ext_15
m_9 --> ext_16
m_10 <--> m_5
m_10 <--> m_6
m_10 --> ext_12
m_10 --> ext_21
m_10 --> ext_18
m_10 --> ext_19
m_10 --> ext_20
m_11 <--> m_5
m_11 <--> m_6
m_11 --> ext_12
m_11 --> ext_14
m_11 --> ext_18
m_11 --> ext_19
m_11 --> ext_20
m_12 <--> m_5
m_12 <--> m_6
m_12 --> ext_21
m_12 <--> m_19
m_12 <--> m_21
m_12 --> ext_19
m_12 --> ext_18
m_12 --> ext_14
m_12 --> ext_15
m_12 --> ext_16
m_13 <--> m_5
m_13 <--> m_6
m_13 --> ext_21
m_13 <--> m_3
m_13 <--> m_19
m_13 <--> m_21
m_13 --> ext_18
m_13 --> ext_19
m_13 --> ext_22
m_13 --> ext_23
m_13 --> ext_15
m_13 --> ext_16
m_13 <--> m_4
m_14 <--> m_5
m_14 --> ext_12
m_14 --> ext_14
m_14 <--> m_3
m_14 <--> m_6
m_14 --> ext_18
m_14 --> ext_19
m_14 --> ext_20
m_15 <--> m_5
m_15 <--> m_6
m_15 --> ext_12
m_15 --> ext_14
m_15 <--> m_3
m_15 --> ext_21
m_15 --> ext_24
m_15 --> ext_18
m_15 --> ext_19
m_15 --> ext_22
m_16 <--> m_5
m_16 --> ext_25
m_16 <--> m_6
m_16 <--> m_3
m_16 <--> m_19
m_16 --> ext_18
m_16 --> ext_15
m_16 --> ext_16
m_16 --> ext_19
m_16 --> ext_26
m_16 --> ext_20
m_16 --> ext_27
m_16 --> ext_28
m_17 <--> m_5
m_17 --> ext_12
m_17 --> ext_15
m_17 --> ext_16
m_17 --> ext_18
m_17 --> ext_19
m_17 --> ext_29
m_17 --> ext_14
m_18 --> ext_30
m_20 <--> m_5
m_20 --> ext_31
m_20 --> ext_15
m_20 --> ext_16
m_20 --> ext_32
m_20 --> ext_19
m_20 --> ext_18
m_20 --> ext_29
m_21 --> ext_27
@enduml
```

PlantUML sources: [light theme](LvcOperationRecoveryIntegrationTest_decomposition_light.puml) · [dark theme](LvcOperationRecoveryIntegrationTest_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

```java
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;
import java.util.UUID;
import me.arnavpmr.lvc.overlay.LvcTrackingOverlayService;
import me.arnavpmr.lvc.storage.LvcChunkStagingStore;
import me.arnavpmr.lvc.storage.LvcChunkStore;
import me.arnavpmr.lvc.task.LvcOperationHandle;
import me.arnavpmr.lvc.task.LvcOperationJournal;
import me.arnavpmr.lvc.task.LvcRefreshMarker;
```

- `java.nio.charset.StandardCharsets`, `java.nio.file.Files`, `java.nio.file.Path`  -  creating temp repositories, writing tampered/valid journal text and probing file existence.
- `java.util.ArrayList`, `java.util.List`, `java.util.UUID`  -  assembling the legacy-path list and giving `LvcOperationHandle` a unique id.
- `me.arnavpmr.lvc.overlay.LvcTrackingOverlayService`  -  the two overlay-removal entry points whose marker side effects are asserted.
- `me.arnavpmr.lvc.storage.LvcChunkStagingStore`, `LvcChunkStore`  -  staging construction/cleanup and the published-object store used as the "must survive" reference.
- `me.arnavpmr.lvc.task.LvcOperationHandle`, `LvcOperationJournal`, `LvcRefreshMarker`  -  the recovery artefacts under test, including the `Operation` enum, `Entry` record and `CorruptJournalException`.

---

## 3. Class Declaration

```java
final class LvcOperationRecoveryIntegrationTest
{
```

A package-private `final` class with no superclass or interfaces. The method set is split by naming convention into test cases (verb phrases) and private helpers (path builders, JSON builder, directory listing), and all helpers are static so no instance is ever created.

---

## 4. Constructor

```java
private LvcOperationRecoveryIntegrationTest()
```

Empty private constructor that prevents instantiation; there are no instance fields, so the constructor carries no initialization logic and exists only to express the static-namespace design.

---

## 5. `runAll()`

```java
static void runAll() throws Exception
```

Registers twelve cases with `IntegrationTestSupport.run(name, methodReference)`, in an order that walks the journal lifecycle: write/read, checksum rejection, pre-Git write, temp-only leftovers, primary-only read, missing-primary fallback, corrupt-primary fallback, quarantine, delete of all layouts, staging cleanup, refresh-marker lifecycle, and the overlay-removal split. Each case is independent  -  it creates its own temp directory  -  so a failure aborts only the remaining batch, not earlier state. `IntegrationTestSupport.run` prints `[PASS]`/`[FAIL]` and rethrows, so the Gradle task fails on the first broken assertion.

---

## 6. `operationJournalWritesPrimaryBackupAndNoTemp()`

```java
private static void operationJournalWritesPrimaryBackupAndNoTemp() throws Exception
```

Creates a temp repository with an empty `.git`, then calls `LvcOperationJournal.writeCheckout(repoDir, "1234567890abcdef1234567890abcdef12345678", "feature/recovery", "abcdef1234567890abcdef1234567890abcdef12", "main", "restore")`. It asserts the primary at `<repo>/.git/lvc-operation.json` and its `.bak` sibling are regular files and that the `.tmp` sibling does not exist, documenting the write order: temp file, fsync, backup copy, rename. It then reads the entry and checks `schemaVersion() == LvcOperationJournal.CURRENT_SCHEMA_VERSION`, a non-blank `checksum()`, and that `operation()`, `repositoryDirectory()` (absolute, normalized), `targetCommit()`, `targetBranch()`, `previousHead()`, `previousBranch()` and `phase()` all survive the round trip.

---

## 7. `operationJournalRejectsChecksumCorruption()`

```java
private static void operationJournalRejectsChecksumCorruption() throws Exception
```

Writes a checkout journal through the five-argument `write` overload, deletes the backup so only the primary remains, and rewrites the primary text with the target commit replaced by `ffffffffffffffffffffffffffffffffffffffff`  -  a valid JSON document whose contents no longer match the stored checksum. `LvcOperationJournal.read` must throw `CorruptJournalException` with exactly one path, proving the checksum check runs on read and that the exception reports only committed candidates.

---

## 8. `operationJournalCanBeWrittenBeforeGitDirectoryExists()`

```java
private static void operationJournalCanBeWrittenBeforeGitDirectoryExists() throws Exception
```

Works in a temp directory with no `.git`, and calls `write(repoDir, Operation.INIT, null, "capture")`. Because the journal resolves its location through the Git-metadata directory only when `.git` exists, the write lands at `<repo>/lvc-operation.json`; the test asserts that file exists and that `read` returns `INIT` with phase `capture`. It then creates an empty `.git` and reads again: the root-level journal must still be found, which is what makes an `INIT` interrupted before `git init` completable.

---

## 9. `operationJournalIgnoresTempOnlyCrashLeftovers()`

```java
private static void operationJournalIgnoresTempOnlyCrashLeftovers() throws Exception
```

Seeds only the `.tmp` sibling with `validJournalJson(repoDir, LvcOperationJournal.Operation.CHECKOUT)` and asserts `read` returns `null`: a journal that was never renamed into place is not committed intent and must not trigger recovery. `LvcOperationJournal.delete` then has to remove that temp file, so a crash between fsync and rename leaves nothing behind for the next cleanup pass to trip over.

---

## 10. `operationJournalReadsPrimaryWhenBackupWasNeverCopied()`

```java
private static void operationJournalReadsPrimaryWhenBackupWasNeverCopied() throws Exception
```

Writes a `CLEAR` journal with phase `clear`, then deletes the backup to model the window in which the primary is durable but the backup copy has not happened yet. `LvcOperationJournal.read` must still return the entry and preserve the operation name and phase, confirming the backup is an additional candidate rather than a requirement.

---

## 11. `operationJournalFallsBackToBackupWhenPrimaryIsMissing()`

```java
private static void operationJournalFallsBackToBackupWhenPrimaryIsMissing() throws Exception
```

Writes a `DISCARD` journal for target commit `abcdef1234567890` with phase `discard` and deletes the primary. `read` must walk the candidate list and return the `.bak` entry, with operation, target commit and phase intact, which is the case that recovers when the rename to primary was lost.

---

## 12. `operationJournalFallsBackToBackupWhenPrimaryIsCorrupt()`

```java
private static void operationJournalFallsBackToBackupWhenPrimaryIsCorrupt() throws Exception
```

Writes a `MERGE` journal for target commit `fedcba0987654321`, target branch `feature/source`, phase `merge`, then overwrites the primary with `{` so JSON parsing fails. `read` must catch the per-file `IOException`, continue with the next candidate, and return the backup entry with all four asserted fields, proving a single damaged copy does not block recovery.

---

## 13. `operationJournalQuarantinesCorruptRecoveryData()`

```java
private static void operationJournalQuarantinesCorruptRecoveryData() throws Exception
```

Prepares three bad artefacts: `{` as the primary, `{"operation":"NOT_A_REAL_OPERATION"}` as the backup (valid JSON, invalid enum constant), and a valid journal as the `.tmp`. `read` must throw `CorruptJournalException` listing exactly two corrupt paths, since the temp file is not a committed candidate. The catch block then calls `LvcOperationJournal.quarantineCorruptJournals(repoDir, corruptPaths)`, and the remainder of the method asserts the primary and backup were renamed to `*.corrupt-<millis>`, the temp garbage was deleted, `read` now returns `null` so the repository is usable again, and exactly two quarantined files remain in `.git` for support diagnostics.

---

## 14. `operationJournalDeleteClearsActiveBackupTempAndLegacyLocations()`

```java
private static void operationJournalDeleteClearsActiveBackupTempAndLegacyLocations() throws Exception
```

Iterates `allCurrentAndLegacyJournalPaths(repoDir)`, creating each parent directory and writing the text `leftover`, so all fifteen locations exist simultaneously. One `LvcOperationJournal.delete(repoDir)` must remove every one of them; the loop asserts per-path non-existence and includes the path in the failure message, which makes a missed legacy layout immediately identifiable. This guards against an old journal surviving a layout migration and being picked up as recovery intent later.

---

## 15. `interruptedStagingCleanupPreservesPublishedObjects()`

```java
private static void interruptedStagingCleanupPreservesPublishedObjects() throws Exception
```

Models a crash during a save: it builds `new LvcOperationHandle(UUID.randomUUID(), "LVC Crash Test", repoDir)`, resolves `stagingRoot = <repo>/.git/lvc-staging`, and constructs `LvcChunkStagingStore` over `LvcOperationJournal.stagingDirectory(repoDir, handle)` (the per-handle directory under that root). It writes `"published object"` bytes to staging, then publishes the same bytes with `LvcChunkStore.writeObjectIfMissing`, and writes a `SAVE` journal with phase `capture`. Recovery calls `LvcChunkStagingStore.deleteRecursivelyIfExists(stagingRoot)` and `LvcOperationJournal.delete(repoDir)`; the assertions require the staging root, the primary journal and the backup to be gone while `LvcChunkStore.objectPath(repoDir, objectId)` still names a regular file, because a published object is referenced by the manifest and deleting it would corrupt history.

---

## 16. `refreshMarkerSurvivesUntilOverlayCleanup()`

```java
private static void refreshMarkerSurvivesUntilOverlayCleanup() throws Exception
```

Writes `LvcRefreshMarker.write(repoDir, "checkout", "1234567890abcdef")` into a repo with an empty `.git`, asserts `exists` is true, and reads the entry to check `reason()` and `targetCommit()`. It then calls `LvcRefreshMarker.delete` and asserts `exists` is false, which is the exact lifecycle the world-rewriting tasks rely on: the marker must outlive the process that requested the reload but disappear once the overlay is actually rebuilt.

---

## 17. `transientOverlayRemovalRecordsRefreshIntent()`

```java
private static void transientOverlayRemovalRecordsRefreshIntent() throws Exception
```

Calls `LvcTrackingOverlayService.closeTrackingOverlay(repoDir)`  -  the explicit project-close path  -  and asserts no refresh marker exists, because an intentional close must not schedule an automatic reload. It then calls `LvcTrackingOverlayService.removeTrackingOverlay(repoDir)`, the transient path used when the overlay disappears on logout, and asserts a marker now exists whose `reason()` is `"overlay_reload"`; that string is the contract between the overlay service and the project-load code that later performs the reload.

---

## 18. `createGitRepositoryDirectory()`

```java
private static Path createGitRepositoryDirectory(String prefix) throws Exception
```

Creates `Files.createTempDirectory(prefix)` and a `.git` child directory and returns the root. The empty `.git` is deliberate: it switches `LvcOperationJournal` and `LvcRefreshMarker` to their Git-metadata locations without requiring a real JGit repository, so the tests assert on the production path shape while keeping setup to two filesystem calls. The prefix names the case in the temp directory so a leaked directory is traceable.

---

## 19. `gitJournalPath()`

```java
private static Path gitJournalPath(Path repoDir)
```

Resolves the active journal path as `<repo>/.git/<LvcOperationJournal.JOURNAL_FILE>`, i.e. `.git/lvc-operation.json`. The test cases use it both to seed corrupt content and to assert that the primary and its backup were quarantined or deleted. It only matches the active location when `.git` exists, which is why the pre-Git case builds its own root path instead.

---

## 20. `backupPath()` (Path)

```java
private static Path backupPath(Path path)
```

Returns the first-generation backup by appending `.bak` to the file name via `resolveSibling`, so the sibling name is built without touching the parent path. It is used wherever the test only cares about the most recent backup, such as asserting a successful write produced one and asserting quarantine removed it.

---

## 21. `backupPath()` (Path, int)

```java
private static Path backupPath(Path path, int generation)
```

Returns the backup for a specific generation: `.bak` when `generation <= 1` and `.bak` followed by the number otherwise (`.bak2`, `.bak3`). This mirrors the rotation performed by `LvcOperationJournal` on each write, and lets `allCurrentAndLegacyJournalPaths` seed and verify all three generations.

---

## 22. `tempPath()`

```java
private static Path tempPath(Path path)
```

Returns the `.tmp` sibling that the atomic journal write uses before renaming. The tests seed it to model a crash between write and rename, and assert on it to prove a successful write leaves no temp file and that delete and quarantine both remove existing ones.

---

## 23. `validJournalJson()`

```java
private static String validJournalJson(Path repoDir, LvcOperationJournal.Operation operation)
```

Produces a text-block JSON document with `operation` set from `operation.name()`, `repositoryDirectory` set to the absolute normalized repo path with backslashes doubled, `targetCommit` `0123456789abcdef`, `targetBranch` `main`, `phase` `restore`, and `startedAt` `2026-06-12T00:00:00Z`. It deliberately omits `schemaVersion` and `checksum`, so `LvcOperationJournal.validateEntry` accepts it without checksum verification  -  exactly the "plausible but never committed" file the temp-leftover cases need.

---

## 24. `allCurrentAndLegacyJournalPaths()`

```java
private static List<Path> allCurrentAndLegacyJournalPaths(Path repoDir)
```

Builds the three journal bases the delete contract must cover  -  `<repo>/.git/lvc-operation.json`, `<repo>/lvc-operation.json` and `<repo>/.lvc-operation.json`  -  and, for each, adds the primary, `backupPath(journal)`, `backupPath(journal, 2)`, `backupPath(journal, 3)` and `tempPath(journal)`. The result is the fifteen-path list consumed by the delete case, maintained with an `ArrayList` because the expansion is three separate namespaces rather than one stream. Keeping the legacy names in one helper means a future layout change only has to be reflected here.

---

## 25. `corruptJournalCount()`

```java
private static int corruptJournalCount(Path directory) throws Exception
```

Streams the directory listing inside try-with-resources and counts file names containing `.corrupt-`, the suffix `LvcOperationJournal.quarantineCorruptJournals` appends. It is used to assert that both the corrupt primary and the corrupt backup were preserved for diagnosis rather than deleted, while the temp garbage was dropped.
