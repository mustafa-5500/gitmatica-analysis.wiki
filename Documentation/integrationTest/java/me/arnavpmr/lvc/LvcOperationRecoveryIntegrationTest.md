# LvcOperationRecoveryIntegrationTest

> **Software Detailed Documentation:** [LvcOperationRecoveryIntegrationTest_SDD.md](./LvcOperationRecoveryIntegrationTest_SDD.md)  
> **Source File:** [LvcOperationRecoveryIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcOperationRecoveryIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcOperationRecoveryIntegrationTest (Constructor)](#lvcoperationrecoveryintegrationtest-constructor)
- [runAll](#runall)
- [operationJournalWritesPrimaryBackupAndNoTemp](#operationjournalwritesprimarybackupandnotemp)
- [operationJournalRejectsChecksumCorruption](#operationjournalrejectschecksumcorruption)
- [operationJournalCanBeWrittenBeforeGitDirectoryExists](#operationjournalcanbewrittenbeforegitdirectoryexists)
- [operationJournalIgnoresTempOnlyCrashLeftovers](#operationjournalignorestemponlycrashleftovers)
- [operationJournalReadsPrimaryWhenBackupWasNeverCopied](#operationjournalreadsprimarywhenbackupwasnevercopied)
- [operationJournalFallsBackToBackupWhenPrimaryIsMissing](#operationjournalfallsbacktobackupwhenprimaryismissing)
- [operationJournalFallsBackToBackupWhenPrimaryIsCorrupt](#operationjournalfallsbacktobackupwhenprimaryiscorrupt)
- [operationJournalQuarantinesCorruptRecoveryData](#operationjournalquarantinescorruptrecoverydata)
- [operationJournalDeleteClearsActiveBackupTempAndLegacyLocations](#operationjournaldeleteclearsactivebackuptempandlegacylocations)
- [interruptedStagingCleanupPreservesPublishedObjects](#interruptedstagingcleanuppreservespublishedobjects)
- [refreshMarkerSurvivesUntilOverlayCleanup](#refreshmarkersurvivesuntiloverlaycleanup)
- [transientOverlayRemovalRecordsRefreshIntent](#transientoverlayremovalrecordsrefreshintent)
- [createGitRepositoryDirectory](#creategitrepositorydirectory)
- [gitJournalPath](#gitjournalpath)
- [backupPath (Path)](#backuppath-path)
- [backupPath (Path, int)](#backuppath-path-int)
- [tempPath](#temppath)
- [validJournalJson](#validjournaljson)
- [allCurrentAndLegacyJournalPaths](#allcurrentandlegacyjournalpaths)
- [corruptJournalCount](#corruptjournalcount)
- [See Also](#see-also)


## Usage

`LvcOperationRecoveryIntegrationTest` verifies the crash-recovery contract of `LvcOperationJournal`, `LvcRefreshMarker` and the staging directory: what a half-finished operation leaves on disk, what `read` still accepts, and what cleanup is allowed to delete. It is package-private and stateless; `runAll()` is called directly from `LvcIntegrationTestSuite.runAll()`, so it runs as part of the Gradle `integrationTest` task before any Minecraft client exists. Every case works in a fresh `Files.createTempDirectory(...)` directory, optionally with a `.git` child created by `createGitRepositoryDirectory`, and asserts on file existence plus the fields of the recovered `LvcOperationJournal.Entry`. The suite is the reference for two invariants: recovery intent is only valid once committed to the primary or a backup, and neither journal cleanup nor staging cleanup may delete published chunk objects.

---

## Decomposition Diagram

Function-level call decomposition for `LvcOperationRecoveryIntegrationTest.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## LvcOperationRecoveryIntegrationTest (Constructor)

### Signature
```java
private LvcOperationRecoveryIntegrationTest()
```

### Description
Private no-op constructor; the class is a static harness and is never instantiated.

### Parameters
None.

### Returns
`LvcOperationRecoveryIntegrationTest` instance.

---

## runAll

### Signature
```java
static void runAll() throws Exception
```

### Description
Runs the twelve recovery cases in source order through `IntegrationTestSupport.run`, printing `[PASS]`/`[FAIL]` and rethrowing the first failure so the remaining cases are skipped. The order moves from journal write/read, through corruption and fallback, to quarantine, delete and staging/marker cleanup.

### Parameters
None.

### Returns
`void`

---

## operationJournalWritesPrimaryBackupAndNoTemp

### Signature
```java
private static void operationJournalWritesPrimaryBackupAndNoTemp() throws Exception
```

### Description
Writes a checkout journal with `LvcOperationJournal.writeCheckout` (target commit, target branch `feature/recovery`, previous head, previous branch `main`, phase `restore`) into a temp repo that already has a `.git` directory. It asserts the primary `lvc-operation.json` and its `.bak` backup are regular files while the `.tmp` file is gone, then reads the entry back and compares schema version, non-blank checksum, operation, absolute normalized repository directory, target commit, target branch, previous head, previous branch and phase.

### Parameters
None.

### Returns
`void`

---

## operationJournalRejectsChecksumCorruption

### Signature
```java
private static void operationJournalRejectsChecksumCorruption() throws Exception
```

### Description
Writes a `CHECKOUT` journal, deletes the backup, and rewrites the primary with the target commit replaced by `ffffffffffffffffffffffffffffffffffffffff`, leaving the stored checksum stale. `LvcOperationJournal.read` must throw `LvcOperationJournal.CorruptJournalException` and report exactly one corrupt path, because the tampered primary is the only committed candidate.

### Parameters
None.

### Returns
`void`

---

## operationJournalCanBeWrittenBeforeGitDirectoryExists

### Signature
```java
private static void operationJournalCanBeWrittenBeforeGitDirectoryExists() throws Exception
```

### Description
Writes an `INIT` journal with phase `capture` into a temp directory that has no `.git`, and asserts the journal lands at the repository root (`<repo>/lvc-operation.json`)  -  the fallback used when `.git` does not exist yet. After creating an empty `.git` directory it reads again and still gets `INIT`/`capture`, proving the root-level journal remains a valid candidate once Git appears so an interrupted `git init` project can still be recovered.

### Parameters
None.

### Returns
`void`

---

## operationJournalIgnoresTempOnlyCrashLeftovers

### Signature
```java
private static void operationJournalIgnoresTempOnlyCrashLeftovers() throws Exception
```

### Description
Places a valid journal JSON only at the `.tmp` sibling path and asserts `LvcOperationJournal.read` returns `null`, because an unrenamed temp file is not committed recovery intent. `LvcOperationJournal.delete` must then remove that temp leftover, so a crash mid-write cannot leak files that later confuse diagnostics.

### Parameters
None.

### Returns
`void`

---

## operationJournalReadsPrimaryWhenBackupWasNeverCopied

### Signature
```java
private static void operationJournalReadsPrimaryWhenBackupWasNeverCopied() throws Exception
```

### Description
Writes a `CLEAR` journal, deletes the `.bak`, and asserts `read` still returns the entry from the primary with operation `CLEAR` and phase `clear`. This covers the window in which the journal was written but the backup copy was never made.

### Parameters
None.

### Returns
`void`

---

## operationJournalFallsBackToBackupWhenPrimaryIsMissing

### Signature
```java
private static void operationJournalFallsBackToBackupWhenPrimaryIsMissing() throws Exception
```

### Description
Writes a `DISCARD` journal with target commit `abcdef1234567890` and phase `discard`, deletes the primary, and asserts `read` recovers operation, target commit and phase from the `.bak` file.

### Parameters
None.

### Returns
`void`

---

## operationJournalFallsBackToBackupWhenPrimaryIsCorrupt

### Signature
```java
private static void operationJournalFallsBackToBackupWhenPrimaryIsCorrupt() throws Exception
```

### Description
Writes a `MERGE` journal for target commit `fedcba0987654321` on target branch `feature/source` with phase `merge`, then overwrites the primary with the single character `{`. `read` must skip the unparseable primary, return the backup entry, and preserve operation, target commit, target branch and phase.

### Parameters
None.

### Returns
`void`

---

## operationJournalQuarantinesCorruptRecoveryData

### Signature
```java
private static void operationJournalQuarantinesCorruptRecoveryData() throws Exception
```

### Description
Writes `{` as the primary, `{"operation":"NOT_A_REAL_OPERATION"}` as the backup, and a valid journal as `.tmp`, then asserts `read` throws `CorruptJournalException` with exactly two corrupt paths  -  the temp file is not a committed journal and must not be counted. It passes those paths to `LvcOperationJournal.quarantineCorruptJournals`, after which the primary and backup are renamed to `*.corrupt-<millis>` files, the temp garbage is deleted, `read` returns `null` (quarantine unblocks repository use), and exactly two quarantined files are counted in the parent directory for later diagnosis.

### Parameters
None.

### Returns
`void`

---

## operationJournalDeleteClearsActiveBackupTempAndLegacyLocations

### Signature
```java
private static void operationJournalDeleteClearsActiveBackupTempAndLegacyLocations() throws Exception
```

### Description
Seeds every path returned by `allCurrentAndLegacyJournalPaths`  -  the `.git` journal, the plain root journal and the hidden `.<name>` root journal, each with `.bak`, `.bak2`, `.bak3` and `.tmp` siblings  -  with the text `leftover`. A single `LvcOperationJournal.delete(repoDir)` must remove all of them, so an old layout cannot resurrect stale intent after the journal moves.

### Parameters
None.

### Returns
`void`

---

## interruptedStagingCleanupPreservesPublishedObjects

### Signature
```java
private static void interruptedStagingCleanupPreservesPublishedObjects() throws Exception
```

### Description
Simulates a crash between staging and publishing: it creates a `LvcOperationHandle`, seeds a `LvcChunkStagingStore` rooted at `LvcOperationJournal.stagingDirectory(repoDir, handle)`, writes an object to staging, publishes the same bytes with `LvcChunkStore.writeObjectIfMissing`, and writes a `SAVE` journal. Recovery then runs `LvcChunkStagingStore.deleteRecursivelyIfExists(stagingRoot)` and `LvcOperationJournal.delete(repoDir)`; the staging root and both journal files must be gone while the published object file survives, because deleting live chunk objects would corrupt repository history.

### Parameters
None.

### Returns
`void`

---

## refreshMarkerSurvivesUntilOverlayCleanup

### Signature
```java
private static void refreshMarkerSurvivesUntilOverlayCleanup() throws Exception
```

### Description
Writes a refresh marker with reason `checkout` and target commit `1234567890abcdef`, asserts `LvcRefreshMarker.exists` is true and that `read` returns both fields, then deletes it and asserts it is gone. This documents the marker lifecycle: set when a world rewrite needs an overlay reload, cleared only after the overlay has actually been refreshed.

### Parameters
None.

### Returns
`void`

---

## transientOverlayRemovalRecordsRefreshIntent

### Signature
```java
private static void transientOverlayRemovalRecordsRefreshIntent() throws Exception
```

### Description
Calls `LvcTrackingOverlayService.closeTrackingOverlay(repoDir)` and asserts no marker is created, because closing a project is intentional and must not schedule an automatic reload. It then calls `LvcTrackingOverlayService.removeTrackingOverlay(repoDir)` and asserts a marker now exists with reason `overlay_reload`, the intent recorded when an overlay disappears transiently (for example on logout) and has to come back.

### Parameters
None.

### Returns
`void`

---

## createGitRepositoryDirectory

### Signature
```java
private static Path createGitRepositoryDirectory(String prefix) throws Exception
```

### Description
Creates a temp directory with `Files.createTempDirectory(prefix)` and a `.git` child directory, returning the repository root. The empty `.git` is enough to make `LvcOperationJournal` and `LvcRefreshMarker` use the Git-metadata location instead of their root fallback; no JGit repository is initialized.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `prefix` | `String` | Prefix passed to `Files.createTempDirectory`, used to identify the case in the temp path. |

### Returns
`Path`  -  the temp repository root containing an empty `.git` directory.

---

## gitJournalPath

### Signature
```java
private static Path gitJournalPath(Path repoDir)
```

### Description
Resolves the active journal location `<repoDir>/.git/lvc-operation.json` using `LvcOperationJournal.JOURNAL_FILE`, matching where `LvcOperationJournal` writes once `.git` exists.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repoDir` | `Path` | Repository root; must contain the `.git` directory for this path to be the active one. |

### Returns
`Path`  -  the primary journal path under `.git`.

---

## backupPath (Path)

### Signature
```java
private static Path backupPath(Path path)
```

### Description
Returns the first-generation backup sibling of a journal path by appending `.bak` to the file name, which is where `LvcOperationJournal` copies the primary after each write.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `path` | `Path` | A journal, or any path whose sibling naming is being modelled. |

### Returns
`Path`  -  sibling path with `.bak` appended.

---

## backupPath (Path, int)

### Signature
```java
private static Path backupPath(Path path, int generation)
```

### Description
Returns the backup sibling for a specific generation: `.bak` for generation `1` or less, and `.bak<generation>` (`.bak2`, `.bak3`) above that, mirroring the three-generation rotation used by `LvcOperationJournal`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `path` | `Path` | A journal path. |
| `generation` | `int` | Backup generation; values `<= 1` map to `.bak`, larger values to `.bak<generation>`. |

### Returns
`Path`  -  sibling path for the requested generation.

---

## tempPath

### Signature
```java
private static Path tempPath(Path path)
```

### Description
Returns the `.tmp` sibling used by the atomic journal write, so cases can seed or assert on crash leftovers that were never renamed into place.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `path` | `Path` | A journal path. |

### Returns
`Path`  -  sibling path with `.tmp` appended.

---

## validJournalJson

### Signature
```java
private static String validJournalJson(Path repoDir, LvcOperationJournal.Operation operation)
```

### Description
Builds a schema-less journal JSON document with the given operation name, the absolute normalized repository directory (backslashes doubled so the JSON is valid on Windows), target commit `0123456789abcdef`, target branch `main`, phase `restore`, and `startedAt` `2026-06-12T00:00:00Z`. Because it omits both `checksum` and `schemaVersion`, `LvcOperationJournal.read` performs only the operation-name validation on it  -  which is what makes it usable as a "plausible but never committed" temp file.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repoDir` | `Path` | Repository root embedded in the `repositoryDirectory` field; normalized and backslash-escaped. |
| `operation` | `LvcOperationJournal.Operation` | Operation whose `name()` is written to the `operation` field. |

### Returns
`String`  -  a valid journal document without a checksum.

---

## allCurrentAndLegacyJournalPaths

### Signature
```java
private static List<Path> allCurrentAndLegacyJournalPaths(Path repoDir)
```

### Description
Enumerates the current and legacy journal layouts the delete path must clear: `<repo>/.git/lvc-operation.json`, `<repo>/lvc-operation.json` and `<repo>/.lvc-operation.json`. For each base it adds the primary, the three backup generations and the `.tmp` sibling, producing fifteen paths.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repoDir` | `Path` | Repository root whose journal locations are enumerated. |

### Returns
`List<Path>`  -  fifteen candidate paths: three locations times primary, `.bak`, `.bak2`, `.bak3` and `.tmp`.

---

## corruptJournalCount

### Signature
```java
private static int corruptJournalCount(Path directory) throws Exception
```

### Description
Counts files in a directory whose name contains `.corrupt-`, the suffix added by `LvcOperationJournal.quarantineCorruptJournals`. The listing is closed with try-with-resources so the temp directory can be removed afterwards.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `directory` | `Path` | Directory to scan, normally the `.git` directory holding quarantined journals. |

### Returns
`int`  -  number of quarantined journal files found.

---

## See Also

- **Software Detailed Design:** [LvcOperationRecoveryIntegrationTest_SDD.md](./LvcOperationRecoveryIntegrationTest_SDD.md)
