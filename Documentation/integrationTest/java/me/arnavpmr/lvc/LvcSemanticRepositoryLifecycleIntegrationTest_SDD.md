# LvcSemanticRepositoryLifecycleIntegrationTest — Software Detailed Design

> **API Documentation:** [LvcSemanticRepositoryLifecycleIntegrationTest.md](./LvcSemanticRepositoryLifecycleIntegrationTest.md)  
> **Source File:** [LvcSemanticRepositoryLifecycleIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcSemanticRepositoryLifecycleIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `runAll()`](#5-runall)
- [6. `semanticRepositoryInitCommitsManifestAndObjects()`](#6-semanticrepositoryinitcommitsmanifestandobjects)
- [7. `semanticRepositoryNoOpCommitReportsNoChanges()`](#7-semanticrepositorynoopcommitreportsnochanges)
- [8. `semanticLossyCommitEmptiesPreviousBlockEntities()`](#8-semanticlossycommitemptiespreviousblockentities)
- [9. `semanticRepositoryCommitUpdatesOnlyChangedChunkReference()`](#9-semanticrepositorycommitupdatesonlychangedchunkreference)
- [10. `semanticRepositoryCommitPrunesReplacedObjectFromCurrentHead()`](#10-semanticrepositorycommitprunesreplacedobjectfromcurrenthead)
- [11. `semanticRepositoryCommitKeepsSharedLiveObjectCandidate()`](#11-semanticrepositorycommitkeepssharedliveobjectcandidate)
- [12. `semanticObjectPrunerAbortsBeforeDeletingWhenNewObjectIsMissing()`](#12-semanticobjectprunerabortsbeforedeletingwhennewobjectismissing)
- [13. `semanticRepositoryUpdateAreasChangesRegionsAndChunkRefs()`](#13-semanticrepositoryupdateareaschangesregionsandchunkrefs)


## Usage

This is the end-to-end suite for the commit pipeline: it is the only integration test that creates a real JGit repository, commits through `LvcSemanticRepository`, and then reads the resulting commit tree back with `LvcGitTreeReader`. It runs from `LvcSemanticStorageIntegrationTest.runAll()`, which is reached through `LvcIntegrationTestSuite.runAll()` from the Gradle `integrationTest` task; no client, world or tick thread is involved, and the world is always a `FakeWorldReader`. Because it inspects both the working tree and the commit graph, it can assert the two things a unit test cannot: pruning never rewrites an existing commit, and the working tree is left clean after a semantic commit.

---

## 1. Overview

`LvcSemanticRepositoryLifecycleIntegrationTest` verifies the semantic repository lifecycle: `initProject` producing a first commit with a manifest, a hash index and chunk objects; `commitSite` producing either a real commit or `null` for unchanged content; incremental capture reusing unchanged chunk references; `LvcSemanticObjectPruner` removing objects that are no longer referenced by the current HEAD while leaving history intact; and `updateSiteAreas` re-versioning geometry along with the chunk set it now covers.

Collaborators are `LvcSemanticRepository` (init, commit, area update, manifest read, block-entity counting), `LvcCaptureEngine`/`LvcChunkStore`/`LvcHashIndexCodec` for the stored artefacts, `LvcRepository` for HEAD, `LvcSemanticObjectPruner` for deletion, and JGit directly (`Git`, `Repository`, `RevWalk`, `RevCommit`) for tree inspection. The invariants are: a commit happens only when tracked semantic content changes; every full hash has a tracked hash and vice versa; object files referenced by the current manifest always exist; object files no longer referenced are pruned from the working tree but remain in the old commit's tree; and after any successful commit `git.status()` reports clean.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticRepositoryLifecycleIntegrationTest.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcSemanticRepositoryLifecycleIntegrationTest.java
skinparam packageStyle rectangle

rectangle "LvcSemanticRepositoryLifecycleIntegrationTest.java" <<FileLevel>> as file_LvcSemanticRepositoryLifecycleIntegrationTest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticRepositoryLifecycleIntegrationTest {
    component "LvcSemanticRepositoryLifecycleIntegrationTest.java::<b>LvcSemanticRepositoryLifecycleIntegrationTest()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticRepositoryLifecycleIntegrationTest.java::<b>runAll()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticRepositoryLifecycleIntegrationTest.java::<b>semanticLossyCommitEmptiesPreviousBlockEntities()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticRepositoryLifecycleIntegrationTest.java::<b>semanticObjectPrunerAbortsBeforeDeletingWhenNewObjectIsMissing()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticRepositoryLifecycleIntegrationTest.java::<b>semanticRepositoryCommitKeepsSharedLiveObjectCandidate()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticRepositoryLifecycleIntegrationTest.java::<b>semanticRepositoryCommitPrunesReplacedObjectFromCurrentHead()</b>" <<FunctionLevel>> as m_6
    component "LvcSemanticRepositoryLifecycleIntegrationTest.java::<b>semanticRepositoryCommitUpdatesOnlyChangedChunkReference()</b>" <<FunctionLevel>> as m_7
    component "LvcSemanticRepositoryLifecycleIntegrationTest.java::<b>semanticRepositoryInitCommitsManifestAndObjects()</b>" <<FunctionLevel>> as m_8
    component "LvcSemanticRepositoryLifecycleIntegrationTest.java::<b>semanticRepositoryNoOpCommitReportsNoChanges()</b>" <<FunctionLevel>> as m_9
    component "LvcSemanticRepositoryLifecycleIntegrationTest.java::<b>semanticRepositoryUpdateAreasChangesRegionsAndChunkRefs()</b>" <<FunctionLevel>> as m_10
  }
}

cloud "LvcIntPosition()" as ext_4
cloud "Region()" as ext_38
cloud "Result()" as ext_19
cloud "assertEquals()" as ext_17
cloud "assertFileContains()" as ext_32
cloud "assertNotNull()" as ext_14
cloud "assertTrue()" as ext_16
cloud "blockEntities()" as ext_20
cloud "blockStateString()" as ext_2
cloud "commit()" as ext_15
cloud "commitSite()" as ext_13
cloud "committedFiles()" as ext_36
cloud "contains()" as ext_25
cloud "countBlockEntityRecords()" as ext_11
cloud "exists()" as ext_26
cloud "initProject()" as ext_6
cloud "inventoryBlockEntity()" as ext_5
cloud "manifestWithObject()" as ext_23
cloud "objectId()" as ext_21
cloud "objectPath()" as ext_27
cloud "objectRepositoryPath()" as ext_29
cloud "of()" as ext_37
cloud "placementAt()" as ext_8
cloud "player()" as ext_9
cloud "pruneChangedObjects()" as ext_24
cloud "read()" as ext_35
cloud "readCommitFile()" as ext_30
cloud "readManifest()" as ext_31
cloud "readOnlyCapturedChunk()" as ext_18
cloud "readString()" as ext_34
cloud "resolve()" as ext_33
cloud "resolveHead()" as ext_10
cloud "run()" as ext_1
cloud "setBlock()" as ext_28
cloud "setBlockEntity()" as ext_3
cloud "singleLineSite()" as ext_7
cloud "site()" as ext_12
cloud "updateSiteAreas()" as ext_39
cloud "writeObjectIfMissing()" as ext_22

m_2 --> ext_1
m_3 --> ext_2
m_3 --> ext_3
m_3 --> ext_4
m_3 --> ext_5
m_3 --> ext_6
m_3 --> ext_7
m_3 --> ext_8
m_3 --> ext_9
m_3 --> ext_10
m_3 --> ext_11
m_3 --> ext_12
m_3 --> ext_13
m_3 --> ext_14
m_3 --> ext_15
m_3 --> ext_16
m_3 --> ext_17
m_3 --> ext_18
m_3 --> ext_19
m_3 --> ext_20
m_4 --> ext_21
m_4 --> ext_22
m_4 --> ext_23
m_4 --> ext_24
m_4 --> ext_16
m_4 --> ext_25
m_4 --> ext_26
m_4 --> ext_27
m_5 --> ext_6
m_5 --> ext_7
m_5 --> ext_8
m_5 --> ext_9
m_5 --> ext_12
m_5 --> ext_17
m_5 --> ext_28
m_5 --> ext_4
m_5 --> ext_13
m_5 --> ext_14
m_5 --> ext_15
m_5 --> ext_16
m_5 --> ext_26
m_5 --> ext_27
m_6 --> ext_6
m_6 --> ext_7
m_6 --> ext_8
m_6 --> ext_9
m_6 --> ext_12
m_6 --> ext_28
m_6 --> ext_4
m_6 --> ext_13
m_6 --> ext_14
m_6 --> ext_15
m_6 --> ext_16
m_6 --> ext_26
m_6 --> ext_27
m_6 --> ext_29
m_6 --> ext_30
m_6 --> ext_17
m_7 --> ext_6
m_7 --> ext_7
m_7 --> ext_8
m_7 --> ext_9
m_7 --> ext_28
m_7 --> ext_4
m_7 --> ext_13
m_7 --> ext_14
m_7 --> ext_15
m_7 --> ext_17
m_7 --> ext_12
m_7 --> ext_16
m_7 --> ext_31
m_7 --> ext_10
m_8 --> ext_6
m_8 --> ext_7
m_8 --> ext_8
m_8 --> ext_9
m_8 --> ext_14
m_8 --> ext_15
m_8 --> ext_32
m_8 --> ext_33
m_8 --> ext_34
m_8 --> ext_16
m_8 --> ext_25
m_8 --> ext_26
m_8 --> ext_12
m_8 --> ext_17
m_8 --> ext_35
m_8 --> ext_27
m_8 --> ext_36
m_9 --> ext_6
m_9 --> ext_7
m_9 --> ext_8
m_9 --> ext_9
m_9 --> ext_10
m_9 --> ext_13
m_9 --> ext_17
m_9 --> ext_15
m_9 --> ext_12
m_10 --> ext_6
m_10 --> ext_7
m_10 --> ext_8
m_10 --> ext_9
m_10 --> ext_10
m_10 --> ext_37
m_10 --> ext_38
m_10 --> ext_28
m_10 --> ext_4
m_10 --> ext_39
m_10 --> ext_14
m_10 --> ext_15
m_10 --> ext_16
m_10 --> ext_17
m_10 --> ext_12
m_10 --> ext_26
m_10 --> ext_27
m_10 --> ext_29
m_10 --> ext_30
@enduml
```

PlantUML sources: [light theme](LvcSemanticRepositoryLifecycleIntegrationTest_decomposition_light.puml) · [dark theme](LvcSemanticRepositoryLifecycleIntegrationTest_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

```java
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
import me.arnavpmr.lvc.git.LvcGitTreeReader;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.inventoryBlockEntity;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.objectId;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.placementAt;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.player;
import static me.arnavpmr.lvc.LvcIntegrationFixtures.singleLineSite;
import static me.arnavpmr.lvc.LvcSemanticTestSupport.*;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import java.util.Set;
import net.minecraft.world.level.block.Blocks;
import org.eclipse.jgit.api.Git;
import org.eclipse.jgit.lib.Constants;
import org.eclipse.jgit.lib.ObjectId;
import org.eclipse.jgit.lib.Repository;
import org.eclipse.jgit.revwalk.RevCommit;
import org.eclipse.jgit.revwalk.RevWalk;
import me.arnavpmr.lvc.capture.LvcCaptureEngine;
import me.arnavpmr.lvc.capture.LvcMinecraftWorldReader;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.model.LvcIntPosition;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.storage.LvcChunkStore;
import me.arnavpmr.lvc.storage.LvcHashIndexCodec;
import me.arnavpmr.lvc.storage.LvcRepository;
import me.arnavpmr.lvc.storage.LvcSemanticObjectPruner;
```

- `LvcIntegrationFixtures` (static)  -  `singleLineSite` for the one-region fixture, `placementAt`/`player` for placement and identity, `inventoryBlockEntity` for the Servux-like container payload, and `objectId` for hashing arbitrary bytes.
- `LvcSemanticTestSupport.*`  -  wildcard import used for `readOnlyCapturedChunk`, `manifestWithObject` and `committedFiles` (tree listing).
- `java.nio.file`, `java.nio.charset.StandardCharsets`, `java.util.List`/`Set`  -  temp repositories, synthetic object bytes and region lists.
- `net.minecraft.world.level.block.Blocks`  -  `Blocks.FURNACE.defaultBlockState()` rendered through `LvcMinecraftWorldReader.blockStateString` for the lossy-capture fixture.
- JGit (`Git`, `Repository`, `ObjectId`, `RevCommit`, `RevWalk`, `Constants`)  -  opening the created repository, resolving HEAD, walking commits and reading raw commit bytes.
- Gitmatica  -  `LvcCaptureEngine` for constructing a `Result` from the manifest, `LvcMinecraftWorldReader`, the model types, and the storage classes under test (`LvcChunkStore`, `LvcHashIndexCodec`, `LvcRepository`, `LvcSemanticRepository`, `LvcSemanticObjectPruner`) plus `LvcGitTreeReader` for per-commit tree lookups.

---

## 3. Class Declaration

```java
final class LvcSemanticRepositoryLifecycleIntegrationTest
{
```

A package-private `final` class with no superclass or interfaces. Every case owns its temp repository and its `FakeWorldReader`, so the class holds no state; the ordering in `runAll` only matters for how quickly a regression is reported.

---

## 4. Constructor

```java
private LvcSemanticRepositoryLifecycleIntegrationTest()
```

Empty private constructor that prevents instantiation. There is nothing to initialize, and the temp directories created by individual cases are left to the OS.

---

## 5. `runAll()`

```java
static void runAll() throws Exception
```

Registers eight cases with `IntegrationTestSupport.run(name, methodReference)` in an order that builds the lifecycle incrementally: init, no-op commit, lossy block-entity commit, single-chunk reference update, pruning of a replaced object, retention of a shared live object, pruner safety on a missing object, and area expansion/shrink. `IntegrationTestSupport.run` prints `[PASS]`/`[FAIL]` and rethrows, so the first failing invariant stops the remaining cases and fails the Gradle task.

---

## 6. `semanticRepositoryInitCommitsManifestAndObjects()`

```java
private static void semanticRepositoryInitCommitsManifestAndObjects() throws Exception
```

Initializes a project with `LvcSemanticRepository.initProject(repoDir, "Semantic Init", singleLineSite(1), placementAt(0, 0, 0), new FakeWorldReader("minecraft:stone"), player("SemanticInit"))` and inspects the result at three levels. On disk: `lvc.json` contains `"format": "lvc-manifest-v1"` and `"hash_index"` and must not contain `content`, `full_hashes` or `tracked_hashes`; `local.json` and `README.md` are absent; the file at the manifest site's `hashIndex()` is a regular file whose `LvcHashIndexCodec.read` returns the same full and tracked maps as the manifest; the object named by the site's `fullHashes().get("0,0,0")` exists at `LvcChunkStore.objectPath`; and both hash maps share one key set.

With JGit it then resolves `Constants.HEAD`, asserts `git.status().call().isClean()`, and walks the commit to check the message is exactly `Created Project`, the tree contains `lvc.json`, a path ending in `LvcHashIndexCodec.EXTENSION` and a path ending in `LvcChunkStore.EXTENSION`, and contains neither `README.md` nor `local.json`. Finally it reads the raw commit object and asserts the metadata trailers `\nlvc-version 1\n` and `\nx-created-by lvc\n` are present, which is how other tools identify an LVC-managed history.

---

## 7. `semanticRepositoryNoOpCommitReportsNoChanges()`

```java
private static void semanticRepositoryNoOpCommitReportsNoChanges() throws Exception
```

Initializes a project, records `LvcRepository.resolveHead`, then calls `LvcSemanticRepository.commitSite` with the returned manifest, the same site, placement, reader and player, and a different message (`"same content"`). `CommitResult.commit()` must be `null`, HEAD must not move, and both hash maps in the returned manifest must equal the initial ones. This is the guard that keeps idle "commit" actions from generating empty Git commits.

---

## 8. `semanticLossyCommitEmptiesPreviousBlockEntities()`

```java
private static void semanticLossyCommitEmptiesPreviousBlockEntities() throws Exception
```

Builds a furnace site whose block state string comes from `LvcMinecraftWorldReader.blockStateString(Blocks.FURNACE.defaultBlockState())`. The first capture uses a Servux-like `FakeWorldReader` that supplies `inventoryBlockEntity("minecraft:diamond", "Captured Inventory")` at `(0,0,0)`; `LvcSemanticRepository.countBlockEntityRecords` must report `1`, confirming container NBT is stored on the full-content path. The second capture uses a command-like reader with no block-entity data at all, and the assertions require that it still commits (HEAD moves), that the record count drops to `0`, and that tracked hashes differ  -  inventory removal is a tracked, user-visible change even though it loses data. `readOnlyCapturedChunk` over `new LvcCaptureEngine.Result(lossy.manifest().site("main").fullHashes())` finally proves the stored chunk has an empty `blockEntities()` list, so the previous container payload is not silently retained.

---

## 9. `semanticRepositoryCommitUpdatesOnlyChangedChunkReference()`

```java
private static void semanticRepositoryCommitUpdatesOnlyChangedChunkReference() throws Exception
```

Initializes a `singleLineSite(17)` project, which covers chunk `"0,0,0"` fully and chunk `"1,0,0"` partially, then changes `(16,0,0)` to `minecraft:dirt` and commits. The test asserts that chunk `"0,0,0"` keeps both its full and tracked hash (unchanged content is not re-hashed into a new object), that chunk `"1,0,0"` gets new values for both maps, that `LvcSemanticRepository.readManifest` returns exactly the maps from the returned manifest (so the write is durable, not just returned), and that the new commit id is HEAD.

---

## 10. `semanticRepositoryCommitPrunesReplacedObjectFromCurrentHead()`

```java
private static void semanticRepositoryCommitPrunesReplacedObjectFromCurrentHead() throws Exception
```

Captures the object id of chunk `"1,0,0"` after init, edits a block inside that chunk, commits, and captures the replacement id. The old and new ids must differ, the old object file must be gone from the working tree and the new one present. Using `LvcChunkStore.objectRepositoryPath(oldObject)` plus `LvcGitTreeReader.readCommitFile`, the test asserts the previous commit still contains the old object and the new commit does not, so pruning edits the current tree rather than history. `git.status().call().isClean()` then proves the deletion was staged into the semantic commit instead of being left as an untracked file removal.

---

## 11. `semanticRepositoryCommitKeepsSharedLiveObjectCandidate()`

```java
private static void semanticRepositoryCommitKeepsSharedLiveObjectCandidate() throws Exception
```

Initializes `singleLineSite(32)`, which covers two full chunks with identical content, and asserts both chunk keys map to the same object id  -  content addressing collapses duplicates. It then edits `(0,0,0)` and commits, asserting chunk `"0,0,0"` stops using the shared object while chunk `"1,0,0"` still references it and the file remains on disk, because the new manifest still needs it. The final `git.status()` check confirms the prune logic correctly skipped a candidate that is still live and left nothing staged.

---

## 12. `semanticObjectPrunerAbortsBeforeDeletingWhenNewObjectIsMissing()`

```java
private static void semanticObjectPrunerAbortsBeforeDeletingWhenNewObjectIsMissing() throws Exception
```

Creates a temp repository containing only the old object (`LvcChunkStore.writeObjectIfMissing(repoDir, oldObject, "old".getBytes(StandardCharsets.UTF_8))`) and two manifests from `manifestWithObject`: `previous` referencing the written object and `resulting` referencing an id that was never written. `LvcSemanticObjectPruner.pruneChangedObjects(repoDir, previous, resulting, "main")` must throw `IOException` with `"Missing LVC object"` in the message, which is the safety check that a commit referencing a missing object fails loudly. The method then asserts the old object file still exists, proving the pruner validates every newly referenced object before deleting any candidate.

---

## 13. `semanticRepositoryUpdateAreasChangesRegionsAndChunkRefs()`

```java
private static void semanticRepositoryUpdateAreasChangesRegionsAndChunkRefs() throws Exception
```

Initializes a one-block project, then calls `LvcSemanticRepository.updateSiteAreas` with `[17,1,1]` regions after changing `(16,0,0)` to `minecraft:dirt`. The expansion must commit and move HEAD, version the new region size, produce two full hashes (one per covered chunk) with tracked hashes aligned to the same keys, and give the two chunks distinct object ids so the later prune assertion is meaningful. It then shrinks the region to `[1,1,1]` and commits again: the region size is versioned, the manifest drops to one full hash with tracked hashes still aligned, HEAD is the shrink commit, and the removed chunk's object is pruned from the working tree. The JGit block verifies the expanded commit's tree still contains that object path while the shrink commit's does not, so an area edit rewrites only the current commit.
