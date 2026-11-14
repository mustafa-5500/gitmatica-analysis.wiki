# LvcSemanticExportTask

> **Software Detailed Documentation:** [LvcSemanticExportTask_SDD.md](./LvcSemanticExportTask_SDD.md)  
> **Source File:** [LvcSemanticExportTask.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcSemanticExportTask.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcSemanticExportTask (Constructor)](#lvcsemanticexporttask-constructor)
- [init](#init)
- [step](#step)
- [result](#result)
- [stop](#stop)
- [updateProgressHud](#updateprogresshud)
- [readCommitObject](#readcommitobject)
- [requireRepository](#requirerepository)
- [requireCommit](#requirecommit)
- [requireBuildSession](#requirebuildsession)
- [requireOutputFile](#requireoutputfile)
- [Phase (enum)](#phase-enum)
- [See Also](#see-also)


## Usage

`LvcSemanticExportTask` exports one selected commit of an LVC project as a `.litematic` file. `GuiLvcProjectController.exportSelectedCommit()` acquires an `LvcOperationHandle` with `LvcTaskRegistry.tryAcquire("LVC Export", ...)`, passes the selected commit id and `DataManager.getSchematicsBaseDirectory()` as the output directory, and schedules the task with `LvcTaskScheduling.scheduleClient`. The task opens the repository, reads the manifest and chunk objects from the commit tree, rebuilds a `LitematicaSchematic` with [`LvcSemanticSchematicBuilder`](../semantic/LvcSemanticSchematicBuilder.md) one chunk per scheduler tick, and then writes it in a separate tick. The commit must contain `lvc.json` with a readable hash index and at least one site region, and the output directory must be writable; otherwise `init()` or `step()` fails the task and the failure callback receives the exception. The constructor passes `releaseLockOnSuccess = true`, so a successful export also releases the operation lease.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticExportTask.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcSemanticExportTask.java
skinparam packageStyle rectangle

rectangle "LvcSemanticExportTask.java" <<FileLevel>> as file_LvcSemanticExportTask {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticExportTask {
    component "LvcSemanticExportTask.java::<b>LvcSemanticExportTask()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticExportTask.java::<b>init()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticExportTask.java::<b>readCommitObject()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticExportTask.java::<b>requireBuildSession()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticExportTask.java::<b>requireCommit()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticExportTask.java::<b>requireOutputFile()</b>" <<FunctionLevel>> as m_6
    component "LvcSemanticExportTask.java::<b>requireRepository()</b>" <<FunctionLevel>> as m_7
    component "LvcSemanticExportTask.java::<b>result()</b>" <<FunctionLevel>> as m_8
    component "LvcSemanticExportTask.java::<b>step()</b>" <<FunctionLevel>> as m_9
    component "LvcSemanticExportTask.java::<b>stop()</b>" <<FunctionLevel>> as m_10
    component "LvcSemanticExportTask.java::<b>updateProgressHud()</b>" <<FunctionLevel>> as m_11
  }
}

cloud "LvcExportResult()" as ext_20
cloud "LvcSitePlacement()" as ext_5
cloud "beginSchematicBuild()" as ext_9
cloud "clear()" as ext_22
cloud "close()" as ext_21
cloud "commitBaseName()" as ext_8
cloud "debug()" as ext_10
cloud "defaultSiteId()" as ext_3
cloud "fail()" as ext_14
cloud "getDisplayName()" as ext_23
cloud "handle()" as ext_11
cloud "isComplete()" as ext_17
cloud "objectRepositoryPath()" as ext_16
cloud "of()" as ext_6
cloud "path()" as ext_13
cloud "processNextChunk()" as ext_18
cloud "processedChunks()" as ext_24
cloud "readCommitFile()" as ext_15
cloud "readCommitManifest()" as ext_2
cloud "resolveCommit()" as ext_1
cloud "site()" as ext_4
cloud "targetFile()" as ext_7
cloud "totalChunks()" as ext_12
cloud "write()" as ext_19

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 --> ext_4
m_2 --> ext_5
m_2 --> ext_6
m_2 --> ext_7
m_2 --> ext_8
m_2 --> ext_9
m_2 <--> m_3
m_2 <--> m_5
m_2 --> ext_10
m_2 --> ext_11
m_2 --> ext_12
m_2 --> ext_13
m_2 --> m_11
m_2 --> ext_14
m_3 --> ext_15
m_3 <--> m_7
m_3 --> ext_16
m_9 <--> m_4
m_9 --> ext_17
m_9 --> ext_18
m_9 <--> m_6
m_9 <--> m_8
m_9 --> ext_19
m_9 --> ext_20
m_9 --> ext_13
m_9 --> ext_10
m_9 --> ext_11
m_9 <--> m_5
m_10 --> m_10
m_10 --> ext_21
m_11 --> ext_22
m_11 --> ext_23
m_11 --> ext_24
m_11 --> ext_12
@enduml
```

PlantUML sources: [light theme](LvcSemanticExportTask_decomposition_light.puml) · [dark theme](LvcSemanticExportTask_decomposition_dark.puml)

---

## Fields

- `repositoryDirectory` (`Path`)  -  Repository root supplied by the caller, null-checked in the constructor and used to open the JGit repository.
- `commitId` (`String`)  -  Caller-supplied commit expression (id, ref or other revision string), null-checked and resolved in `init()`.
- `outputDirectory` (`Path`)  -  Directory that receives the `.litematic` file, null-checked in the constructor and created by the writer if missing.
- `git` (`@Nullable Git`)  -  JGit handle opened in `init()` and closed by `stop()`; null before initialization or when opening failed.
- `revWalk` (`@Nullable RevWalk`)  -  Walk used to parse the resolved commit; created after `git` and closed by `stop()`.
- `commit` (`@Nullable RevCommit`)  -  Commit resolved from `commitId` and used for every tree read; null until `init()` succeeds.
- `buildSession` (`@Nullable LvcSemanticSchematicBuilder.BuildSession`)  -  Incremental schematic builder advanced one chunk per `Phase.BUILD` step.
- `outputFile` (`@Nullable LitematicExportFile`)  -  Target path and file name computed in `init()`; `null` until then.
- `exportResult` (`@Nullable LvcExportResult`)  -  Completed file descriptor produced in `Phase.WRITE_FILE`; null until the write succeeds.
- `phase` (`Phase`)  -  Current state-machine phase, initialised to `Phase.BUILD` and advancing to `WRITE_FILE` then `DONE`.

---

## LvcSemanticExportTask (Constructor)

### Signature
```java
public LvcSemanticExportTask(LvcOperationHandle handle, Path repositoryDirectory, String commitId, Path outputDirectory,
                             LvcTaskCallbacks<LvcExportResult> callbacks)
```

### Description
Registers the task with `LvcChunkedTaskBase` under the display name `"LVC Export"`, with the supplied callbacks, `releaseLockOnSuccess` true and the default 25 ms chunk budget, then null-checks and stores the three path/commit arguments. The constructor performs no I/O; the repository is opened later by `init()`. Because `releaseLockOnSuccess` is true, the base task releases the operation handle after success or failure, but not after an abort caused by a world unload.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation lease acquired by the GUI; non-null, enforced by the base task. |
| `repositoryDirectory` | `Path` | LVC repository root; non-null, otherwise `NullPointerException` with message `repositoryDirectory`. |
| `commitId` | `String` | Revision to export, resolved with `^{commit}` semantics; non-null, otherwise `NullPointerException` with message `commitId`. |
| `outputDirectory` | `Path` | Destination directory for the `.litematic`; non-null, otherwise `NullPointerException` with message `outputDirectory`. |
| `callbacks` | `LvcTaskCallbacks<LvcExportResult>` | Success, failure and aborted callbacks, delivered on the client thread when the task stops. |

### Returns
`LvcSemanticExportTask` instance that has not run `init()` yet.

---

## init

### Signature
```java
public void init()
```

### Description
Opens the repository with `Git.open`, creates a `RevWalk`, resolves `commitId` through `LvcGitTreeReader.resolveCommit`, and reads the commit's manifest with `LvcSemanticRepository.readCommitManifest` (which decodes `lvc.json` and hydrates the hash indexes from the same tree). It selects the default site, builds a zero-origin `LvcSitePlacement` from the site's dimension, rejects a site with no regions (`IOException("LVC project has no tracked sub-regions to export")`), and computes the output file from `LvcLitematicExportFiles.targetFile` and `commitBaseName(manifest.name(), commit.getName())`. It then starts a schematic build session whose object reader reads chunk objects from the commit tree, sets the phase to `BUILD`, logs the commit/site/chunk-count/output path and refreshes the HUD. Any exception is caught and routed to `fail`; resources opened before the failure are left for `stop()` to close.

### Parameters
None.

### Returns
`void`

---

## step

### Signature
```java
protected boolean step() throws Exception
```

### Description
Runs the two-phase export. In `Phase.BUILD` it calls `buildSession.processNextChunk()` once and returns `false`; when the build session is already complete it switches to `WRITE_FILE` and returns `false`, deliberately yielding one tick so the write happens in a later scheduler pass. In `Phase.WRITE_FILE` it takes the built schematic from `buildSession.result()`, writes it with `LvcLitematicExportFiles.write(schematic, outputDirectory, file)` (creating the directory and overwriting any existing file), stores a new `LvcExportResult(file.path(), file.fileName())`, moves to `DONE` and returns `true`. Any `IOException` from the builder or writer propagates to the base task's failure handling.

### Parameters
None.

### Returns
`true` once the file has been written and `exportResult` is set; `false` while chunks remain, while switching phase, or before the write tick.

---

## result

### Signature
```java
protected LvcExportResult result()
```

### Description
Returns `Objects.requireNonNull(exportResult, "exportResult")`. The base task calls it only after `step()` returned `true`, so a null value means the success path was bypassed; the resulting `NullPointerException` is caught by the base execution loop and reported as a task failure.

### Parameters
None.

### Returns
[`LvcExportResult`](../semantic/LvcExportResult.md)  -  the written file's path and file name; never null after success.

---

## stop

### Signature
```java
public void stop()
```

### Description
Calls `super.stop()` (which delivers the pending callback, releases the operation handle when appropriate, and removes the InfoHud renderer) and then, in a `finally`, closes `revWalk` and `git` when they are non-null. Closing the walk before the repository releases the commit parser first; either field may still be null when `init()` failed before opening it, so the guard is required. No exception from `super.stop()` can prevent the JGit handles from being closed.

### Parameters
None.

### Returns
`void`

---

## updateProgressHud

### Signature
```java
protected void updateProgressHud()
```

### Description
Clears `infoHudLines` and always adds the bold display-name line and a phase line translated through `gitmatica.gui.label.lvc_project.task_phase` with `phase.label`. When the phase is `BUILD` and `buildSession` is non-null it adds a third line with `gitmatica.gui.label.lvc_project.task_chunks` and the builder's processed/total chunk counts. During `WRITE_FILE` and `DONE` only the first two lines remain, so a stale chunk counter is never shown after the build.

### Parameters
None.

### Returns
`void`

---

## readCommitObject

### Signature
```java
private byte[] readCommitObject(RevCommit commit, String objectId) throws IOException
```

### Description
Reads a chunk object blob from the commit tree at `LvcChunkStore.objectRepositoryPath(objectId)` using `LvcGitTreeReader.readCommitFile`. If the blob is absent it throws `IOException("Commit <commit name> is missing LVC object: <objectId>")`; otherwise it returns the raw bytes for `LvcSemanticSchematicBuilder` to decode. The repository must already be open, because `requireRepository()` is called first and throws `IllegalStateException` otherwise.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commit` | `RevCommit` | Commit whose tree supplies the object; passed by the builder and normally `requireCommit()`. |
| `objectId` | `String` | Manifest hash reference in `sha256:<hex>` form; mapped to `objects/sha256/<xx>/<hex>.lvcchunk`. |

### Returns
`byte[]`  -  the stored chunk object bytes; non-null on success.

---

## requireRepository

### Signature
```java
private Repository requireRepository()
```

### Description
Returns `git.getRepository()` for commit-tree reads. When `init()` has not opened the repository it throws `IllegalStateException("LVC export task has no open Git repository")`. It does not close or otherwise manage the handle.

### Parameters
None.

### Returns
`Repository`  -  the open JGit repository owned by this task.

---

## requireCommit

### Signature
```java
private RevCommit requireCommit()
```

### Description
Returns `Objects.requireNonNull(commit, "commit")`. It is used by the object reader and by the completion diagnostic after `init()` resolved the commit; calling it after a failed initialization throws `NullPointerException`.

### Parameters
None.

### Returns
`RevCommit`  -  the commit being exported.

---

## requireBuildSession

### Signature
```java
private LvcSemanticSchematicBuilder.BuildSession requireBuildSession()
```

### Description
Returns `Objects.requireNonNull(buildSession, "buildSession")`. Both `step()` phases use it: the build phase advances the session, and the write phase takes its completed schematic. A null value indicates `init()` did not reach the builder-creation step.

### Parameters
None.

### Returns
`LvcSemanticSchematicBuilder.BuildSession`  -  the incremental builder created in `init()`.

---

## requireOutputFile

### Signature
```java
private LitematicExportFile requireOutputFile()
```

### Description
Returns `Objects.requireNonNull(outputFile, "outputFile")`, the target computed in `init()` by `LvcLitematicExportFiles.targetFile`. The write phase uses it as both the path passed to the writer and the name recorded in `LvcExportResult`.

### Parameters
None.

### Returns
`LvcLitematicExportFiles.LitematicExportFile`  -  target path plus sanitized file name.

---

## Phase (enum)

### Signature
```java
private enum Phase
```

### Description
Nested state machine for the export: `BUILD("build export")` advances the schematic builder one chunk per step, `WRITE_FILE("write file")` writes and records the file, and `DONE("done")` is terminal because `step()` returns `true` from it. The private `Phase(String label)` constructor stores the `label` that `updateProgressHud` translates and displays; the enum has no other behavior.

### Parameters
None.

### Returns
`Phase`  -  the nested enum type; instances are the three constants.

---

## See Also

- **Software Detailed Design:** [LvcSemanticExportTask_SDD.md](./LvcSemanticExportTask_SDD.md)
