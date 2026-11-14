# LvcSemanticExportTask — Software Detailed Design

> **API Documentation:** [LvcSemanticExportTask.md](./LvcSemanticExportTask.md)  
> **Source File:** [LvcSemanticExportTask.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcSemanticExportTask.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `init()`](#6-init)
- [7. `step()`](#7-step)
- [8. `result()`](#8-result)
- [9. `stop()`](#9-stop)
- [10. `updateProgressHud()`](#10-updateprogresshud)
- [11. `readCommitObject()`](#11-readcommitobject)
- [12. `requireRepository()`](#12-requirerepository)
- [13. `requireCommit()`](#13-requirecommit)
- [14. `requireBuildSession()`](#14-requirebuildsession)
- [15. `requireOutputFile()`](#15-requireoutputfile)
- [16. `Phase` (enum)](#16-phase-enum)


## Usage

`LvcSemanticExportTask` backs the project GUI's “export version” action. `GuiLvcProjectController.exportSelectedCommit()` acquires the `"LVC Export"` lease, builds the task with the selected commit id and the Litematica schematics directory, and schedules it on the client `TaskScheduler`; `init()` runs once on the client tick thread and each `execute(...)` call advances the phase machine for at most one chunk. The task reads only commit-tree data — `lvc.json`, the hash index and chunk objects — so the working tree may be dirty during an export and the exported content still matches the selected commit. The operation is self-contained: it owns the `Git` and `RevWalk` handles, writes a single deterministic `.litematic` file, and closes the handles in `stop()`; the caller owns only the operation handle and the callbacks.

---

## 1. Overview

The task converts a semantic commit into a vanilla-Litematica schematic file. It resolves the requested revision, hydrates the manifest and hash index from that commit's tree, chooses the site with `LvcSemanticRepository.defaultSiteId`, and constructs a zero-origin placement of the site's dimension so that schematic coordinates equal project coordinates. It then asks `LvcSemanticSchematicBuilder.beginSchematicBuild` for an incremental `BuildSession` whose `ChunkObjectReader` reads each hash-referenced object from the same commit tree through `LvcGitTreeReader.readCommitFile`; the builder recreates the block-state containers, block entities, entities and layouts.

The two-phase state machine exists to keep the client tick responsive. `BUILD` advances exactly one chunk per step, and the transition to `WRITE_FILE` deliberately returns false so the potentially large NBT write never shares a tick with the last chunk build. `WRITE_FILE` performs the write, records the result and returns true. The invariants are: `commit`, `outputFile` and `buildSession` are all assigned together in `init()` before any step uses them; `phase` only moves forward (`BUILD` → `WRITE_FILE` → `DONE`); and `exportResult` is set exactly once, in the same step that returns true. The task does not touch the world, the manifest, the object store or the overlay, and it does not require the site's dimension to be loaded.

Nested types: `Phase`  -  private enum of the export states with display labels `"build export"` (`BUILD`), `"write file"` (`WRITE_FILE`) and `"done"` (`DONE`); the label feeds `updateProgressHud`, and `DONE` is terminal.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticExportTask.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
import me.arnavpmr.lvc.git.LvcGitTreeReader;
import me.arnavpmr.lvc.semantic.LvcExportResult;
import java.io.IOException;
import java.nio.file.Path;
import java.util.List;
import java.util.Objects;
import javax.annotation.Nullable;
import org.eclipse.jgit.api.Git;
import org.eclipse.jgit.lib.Repository;
import org.eclipse.jgit.revwalk.RevCommit;
import org.eclipse.jgit.revwalk.RevWalk;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.model.LvcSitePlacement;
import me.arnavpmr.lvc.semantic.LvcSemanticSchematicBuilder;
import me.arnavpmr.lvc.storage.LvcChunkStore;
import me.arnavpmr.lvc.util.LvcLitematicExportFiles;
import me.arnavpmr.lvc.util.LvcLitematicExportFiles.LitematicExportFile;
import fi.dy.masa.litematica.schematic.LitematicaSchematic;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.util.StringUtils;
```

- Storage (`LvcSemanticRepository`, `LvcChunkStore`)  -  commit manifest/hash-index hydration, default site selection and object path construction.
- Git (`LvcGitTreeReader`)  -  commit resolution and blob reads from the commit tree.
- Semantic (`LvcExportResult`, `LvcSemanticSchematicBuilder`)  -  the returned file descriptor and the incremental schematic build session.
- Model (`LvcManifest`, `LvcSitePlacement`)  -  the site's dimension/regions and the zero-origin placement.
- Export utility (`LvcLitematicExportFiles`, `LitematicExportFile`)  -  deterministic output naming and the overwriting writer.
- JGit (`Git`, `Repository`, `RevCommit`, `RevWalk`)  -  the open repository, commit handle and tree walk.
- Java (`IOException`, `Path`, `List`, `Objects`, `javax.annotation.Nullable`)  -  checked failures, paths, the origin list, null guards and nullable phase state.
- Litematica/MaLiLib (`LitematicaSchematic`, `GuiBase`, `StringUtils`)  -  the produced schematic, HUD colour codes and translated progress labels.
- Same package (no imports)  -  `LvcChunkedTaskBase`, `LvcOperationHandle` and `LvcTaskCallbacks`.

---

## 3. Class Declaration

```java
public final class LvcSemanticExportTask extends LvcChunkedTaskBase<LvcExportResult>
{
```

`public final`: the export pipeline is a closed state machine with no extension point. `LvcChunkedTaskBase<LvcExportResult>` provides the per-tick `execute(ProfilerFiller)` loop, the default 25 ms budget (used because the constructor calls the four-argument base constructor), the abstract `step()`/`result()` contract and `updateProgressHud()`. The task overrides `init()` from Litematica's `TaskBase` and `stop()` to own its JGit handles.

---

## 4. Instance Fields

```java
private final Path repositoryDirectory;
private final String commitId;
private final Path outputDirectory;
@Nullable private Git git;
@Nullable private RevWalk revWalk;
@Nullable private RevCommit commit;
@Nullable private LvcSemanticSchematicBuilder.BuildSession buildSession;
@Nullable private LitematicExportFile outputFile;
@Nullable private LvcExportResult exportResult;
private Phase phase = Phase.BUILD;
```

| Field | Type | Description |
|-------|------|-------------|
| `repositoryDirectory` | `Path` | Final repository root; used only to open `Git`. |
| `commitId` | `String` | Final revision expression, resolved in `init()` with `^{commit}` fallback. |
| `outputDirectory` | `Path` | Final destination directory; passed to the target-file helper and the writer. |
| `git` | `Git` | JGit handle opened in `init()`; non-null after a successful open and closed in `stop()`. |
| `revWalk` | `RevWalk` | Parser created with the repository; closed before `git` in `stop()`. |
| `commit` | `RevCommit` | Resolved commit; every tree read comes from it. |
| `buildSession` | `LvcSemanticSchematicBuilder.BuildSession` | Incremental builder; advanced only in `Phase.BUILD` and read for its result in `Phase.WRITE_FILE`. |
| `outputFile` | `LitematicExportFile` | Target path and sanitized file name; assigned before the build starts. |
| `exportResult` | `LvcExportResult` | The single success value, assigned when the write succeeds. |
| `phase` | `Phase` | Mutable pipeline phase, initialised to `Phase.BUILD` and never moved backwards. |

---

## 5. Constructor

```java
public LvcSemanticExportTask(LvcOperationHandle handle, Path repositoryDirectory, String commitId, Path outputDirectory,
                             LvcTaskCallbacks<LvcExportResult> callbacks)
```

The `super(...)` call registers the task as `"LVC Export"` with the default 25 ms chunk budget and `releaseLockOnSuccess = true`, meaning the base task releases the lease on success, failure or abort (unless the abort is a stale-world abort that suppresses the callback entirely). The constructor then null-checks `repositoryDirectory`, `commitId` and `outputDirectory` with `Objects.requireNonNull` and stores them; all nullable phase state stays null and `phase` stays `BUILD`. No repository is opened and no output directory is created here.

---

## 6. `init()`

```java
public void init()
```

The method has two halves. First it opens the repository and reads the revision: `Git.open(repositoryDirectory.toFile())`, `new RevWalk(repository)`, `LvcGitTreeReader.resolveCommit(repository, revWalk, commitId)` (which trims the id, resolves `<id>^{commit}`, falls back to a plain resolve, and throws `IOException` for a blank or unknown id), `LvcSemanticRepository.readCommitManifest` and `defaultSiteId`. Those values produce a `LvcSitePlacement` whose origin is `List.of(0, 0, 0)`, and an empty region list is rejected with `IOException("LVC project has no tracked sub-regions to export")`.

Second it prepares the output and the builder: `LvcLitematicExportFiles.targetFile` combines `commitBaseName(manifest.name(), commit.getName())` (project name plus the first eight commit-id characters) with the output directory, and `LvcSemanticSchematicBuilder.beginSchematicBuild` receives the manifest, site id, placement and a `ChunkObjectReader` lambda that calls `readCommitObject(requireCommit(), objectId)`. The phase is reset to `BUILD`, a debug line records the commit, site, chunk count and output path, and the HUD is refreshed. Any exception from this sequence is caught and passed to `fail`; opened `Git`/`RevWalk` handles remain assigned so `stop()` can close them.

---

## 7. `step()`

```java
protected boolean step() throws Exception
```

`Phase.BUILD` is the chunk loop: if the build session is incomplete, one `processNextChunk()` call reads, decodes and places a single chunk and the step returns false. If the session is already complete, the method sets `phase = WRITE_FILE` and still returns false, forcing the actual file write into the next scheduler tick even when the tick budget is unused. `Phase.WRITE_FILE` obtains the completed schematic via `requireBuildSession().result()` (which itself throws `IllegalStateException` if the builder is not complete), calls `LvcLitematicExportFiles.write` to create the directory and overwrite the target, builds `new LvcExportResult(file.path(), file.fileName())`, moves to `DONE` and returns true. Any other phase (only `DONE` in practice) returns true without work, which makes a repeated `execute` after completion harmless.

---

## 8. `result()`

```java
protected LvcExportResult result()
```

Returns `Objects.requireNonNull(exportResult, "exportResult")`. The base task invokes it only after `step()` returned true; the write step assigns the field before returning, so the guard documents the contract and fails fast if the pipeline is ever changed to complete without writing.

---

## 9. `stop()`

```java
public void stop()
```

Delegates to `super.stop()` inside a `try` and closes the JGit handles in `finally`: `revWalk.close()` first, then `git.close()`, each guarded by a null check because `init()` may have failed before creating them. Closing the walk before the repository releases the commit parser while the repository is still open. Because the closes sit in `finally`, a failure in the base stop sequence does not skip them.

---

## 10. `updateProgressHud()`

```java
protected void updateProgressHud()
```

Clears the HUD and adds the bold title line plus the translated phase label. During `Phase.BUILD` with a non-null `buildSession` it also adds `gitmatica.gui.label.lvc_project.task_chunks` with `processedChunks()`/`totalChunks()`. The build-session guard matters because `init()` may fail after the phase is set but before the builder exists; the HUD then shows only the title and phase rather than a null-derived counter.

---

## 11. `readCommitObject()`

```java
private byte[] readCommitObject(RevCommit commit, String objectId) throws IOException
```

Implements the builder's `ChunkObjectReader`. It maps the manifest object id to the repository path with `LvcChunkStore.objectRepositoryPath(objectId)` and reads that path from `commit.getTree()` via `LvcGitTreeReader.readCommitFile`; a `null` result means the commit references an object it does not contain, so it throws `IOException("Commit <name> is missing LVC object: <objectId>")`. The repository is obtained through `requireRepository()`, which throws `IllegalStateException` if the handle is not open, and the returned array is the exact blob content (the builder decodes and validates it).

---

## 12. `requireRepository()`

```java
private Repository requireRepository()
```

Returns `git.getRepository()` or throws `IllegalStateException("LVC export task has no open Git repository")` when `git` is null. It is called for the object reads performed during `Phase.BUILD`, after `init()` opened the repository; the exception is a guard against a step running without successful initialization.

---

## 13. `requireCommit()`

```java
private RevCommit requireCommit()
```

Returns `Objects.requireNonNull(commit, "commit")`. It feeds the object-reader lambda and the write-phase diagnostic; because `init()` sets `commit` before creating the builder, a null here means the success path is inconsistent.

---

## 14. `requireBuildSession()`

```java
private LvcSemanticSchematicBuilder.BuildSession requireBuildSession()
```

Returns `Objects.requireNonNull(buildSession, "buildSession")`. `Phase.BUILD` uses it to advance the chunk loop and `Phase.WRITE_FILE` uses it to obtain the finished schematic; a null value indicates the task reached a step without a successful `init()`.

---

## 15. `requireOutputFile()`

```java
private LitematicExportFile requireOutputFile()
```

Returns `Objects.requireNonNull(outputFile, "outputFile")`. The target is computed in `init()` before the builder starts, and the write phase passes it to `LvcLitematicExportFiles.write` and records its `path()` and `fileName()` in the result.

---

## 16. `Phase` (enum)

```java
private enum Phase
```

Private nested enum driving the export. `BUILD("build export")` is the chunk-building phase, `WRITE_FILE("write file")` is the single write step, and `DONE("done")` is terminal. The constructor stores the `label` string used by `updateProgressHud` through the `gitmatica.gui.label.lvc_project.task_phase` translation; there are no overrides or additional methods, and the enum is not exposed outside the task.
