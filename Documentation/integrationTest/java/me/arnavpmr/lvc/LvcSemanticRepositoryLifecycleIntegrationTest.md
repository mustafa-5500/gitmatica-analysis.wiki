# LvcSemanticRepositoryLifecycleIntegrationTest

> **Software Detailed Documentation:** [LvcSemanticRepositoryLifecycleIntegrationTest_SDD.md](./LvcSemanticRepositoryLifecycleIntegrationTest_SDD.md)  
> **Source File:** [LvcSemanticRepositoryLifecycleIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcSemanticRepositoryLifecycleIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcSemanticRepositoryLifecycleIntegrationTest (Constructor)](#lvcsemanticrepositorylifecycleintegrationtest-constructor)
- [runAll](#runall)
- [semanticRepositoryInitCommitsManifestAndObjects](#semanticrepositoryinitcommitsmanifestandobjects)
- [semanticRepositoryNoOpCommitReportsNoChanges](#semanticrepositorynoopcommitreportsnochanges)
- [semanticLossyCommitEmptiesPreviousBlockEntities](#semanticlossycommitemptiespreviousblockentities)
- [semanticRepositoryCommitUpdatesOnlyChangedChunkReference](#semanticrepositorycommitupdatesonlychangedchunkreference)
- [semanticRepositoryCommitPrunesReplacedObjectFromCurrentHead](#semanticrepositorycommitprunesreplacedobjectfromcurrenthead)
- [semanticRepositoryCommitKeepsSharedLiveObjectCandidate](#semanticrepositorycommitkeepssharedliveobjectcandidate)
- [semanticObjectPrunerAbortsBeforeDeletingWhenNewObjectIsMissing](#semanticobjectprunerabortsbeforedeletingwhennewobjectismissing)
- [semanticRepositoryUpdateAreasChangesRegionsAndChunkRefs](#semanticrepositoryupdateareaschangesregionsandchunkrefs)
- [See Also](#see-also)


## Usage

`LvcSemanticRepositoryLifecycleIntegrationTest` drives `LvcSemanticRepository` end to end against real Git repositories in temp directories: project init, no-op commits, lossy capture, incremental chunk references, object pruning, and area updates. It is package-private and stateless; `runAll()` is invoked from `LvcSemanticStorageIntegrationTest.runAll()` and therefore from the Gradle `integrationTest` task, with no client world involved  -  the world is `FakeWorldReader` and the player is a synthetic `LvcPlayerIdentity`. Each case starts from a fresh `Files.createTempDirectory`, commits through the repository service, and then inspects both the manifest on disk and the JGit tree of the created commit, which is the only way to prove that pruning removed an object from the working tree without rewriting history.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticRepositoryLifecycleIntegrationTest.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## LvcSemanticRepositoryLifecycleIntegrationTest (Constructor)

### Signature
```java
private LvcSemanticRepositoryLifecycleIntegrationTest()
```

### Description
Private no-op constructor; the class is a static harness and is never instantiated.

### Parameters
None.

### Returns
`LvcSemanticRepositoryLifecycleIntegrationTest` instance.

---

## runAll

### Signature
```java
static void runAll() throws Exception
```

### Description
Runs the eight lifecycle cases in source order through `IntegrationTestSupport.run`, printing `[PASS]`/`[FAIL]` and rethrowing the first failure. The order builds up from init, through no-op and lossy commits, to incremental reference updates, pruning, shared-object retention, pruner safety and finally area updates.

### Parameters
None.

### Returns
`void`

---

## semanticRepositoryInitCommitsManifestAndObjects

### Signature
```java
private static void semanticRepositoryInitCommitsManifestAndObjects() throws Exception
```

### Description
Calls `LvcSemanticRepository.initProject(repoDir, "Semantic Init", singleLineSite(1), placementAt(0, 0, 0), new FakeWorldReader("minecraft:stone"), player("SemanticInit"))` and checks the whole initial repository state. `lvc.json` must contain `"format": "lvc-manifest-v1"` and `"hash_index"` but no `content`, `full_hashes` or `tracked_hashes`; no `local.json` or `README.md` may be written; the hash index file named by the manifest must store the same full and tracked hashes; the chunk object must exist at `LvcChunkStore.objectPath`; and both hash maps must have identical key sets. It then opens the repository with JGit and asserts a resolved HEAD, a clean status, the commit message `Created Project`, a tree containing `lvc.json`, an `.lvcidx` index and a `.lvcchunk` object while excluding `README.md` and `local.json`, and raw commit bytes containing `\nlvc-version 1\n` and `\nx-created-by lvc\n`.

### Parameters
None.

### Returns
`void`

---

## semanticRepositoryNoOpCommitReportsNoChanges

### Signature
```java
private static void semanticRepositoryNoOpCommitReportsNoChanges() throws Exception
```

### Description
Initializes a one-block project and commits the same site, placement, reader and player a second time. The result must report `commit()` as `null`, leave `LvcRepository.resolveHead` unchanged, and keep the manifest's full and tracked hash maps identical, so re-capturing unchanged content never creates an empty commit.

### Parameters
None.

### Returns
`void`

---

## semanticLossyCommitEmptiesPreviousBlockEntities

### Signature
```java
private static void semanticLossyCommitEmptiesPreviousBlockEntities() throws Exception
```

### Description
Initializes a furnace site from a Servux-like reader that supplies a `minecraft:diamond` inventory block entity at `(0,0,0)`, then commits again with a reader that reports no block-entity data at all (the command-like path). The initial capture must record one block-entity record (`LvcSemanticRepository.countBlockEntityRecords`), the lossy commit must exist and move HEAD, the record count must drop to `0`, the tracked hashes must differ, and the decoded chunk for the lossy manifest must contain an empty block-entity list, proving stale NBT is dropped rather than carried forward.

### Parameters
None.

### Returns
`void`

---

## semanticRepositoryCommitUpdatesOnlyChangedChunkReference

### Signature
```java
private static void semanticRepositoryCommitUpdatesOnlyChangedChunkReference() throws Exception
```

### Description
Initializes a `singleLineSite(17)` project, which spans chunks `"0,0,0"` and `"1,0,0"`, changes the block at `(16,0,0)` to `minecraft:dirt`, and commits. The `"0,0,0"` full and tracked hashes must be reused unchanged, the `"1,0,0"` hashes must change, `LvcSemanticRepository.readManifest` must reflect the returned manifest on disk, and the new commit must be HEAD, so an incremental capture only rewrites the chunks that actually changed.

### Parameters
None.

### Returns
`void`

---

## semanticRepositoryCommitPrunesReplacedObjectFromCurrentHead

### Signature
```java
private static void semanticRepositoryCommitPrunesReplacedObjectFromCurrentHead() throws Exception
```

### Description
Initializes a two-chunk project, records the old object id for chunk `"1,0,0"`, changes a block inside that chunk and commits, then asserts the replaced object file no longer exists in the working tree while the replacement does. Using `LvcGitTreeReader.readCommitFile` it also asserts the previous commit's tree still contains the old object path and the new commit's tree does not, and that `git.status()` is clean, so the deletion is staged as part of the semantic commit rather than left as an untracked removal.

### Parameters
None.

### Returns
`void`

---

## semanticRepositoryCommitKeepsSharedLiveObjectCandidate

### Signature
```java
private static void semanticRepositoryCommitKeepsSharedLiveObjectCandidate() throws Exception
```

### Description
Initializes a `singleLineSite(32)` project, where chunks `"0,0,0"` and `"1,0,0"` hold identical content and therefore share one object id, then changes a block in the first chunk and commits. The first chunk's hash must change and the second must keep the shared object, whose file must still exist because it is referenced by the new manifest; the repository status must stay clean. This is the case that distinguishes "replaced" from "still live" before pruning.

### Parameters
None.

### Returns
`void`

---

## semanticObjectPrunerAbortsBeforeDeletingWhenNewObjectIsMissing

### Signature
```java
private static void semanticObjectPrunerAbortsBeforeDeletingWhenNewObjectIsMissing() throws Exception
```

### Description
Writes only the old object into a temp repository and builds a previous manifest and a resulting manifest through `manifestWithObject`, the second referencing an object id that was never written. `LvcSemanticObjectPruner.pruneChangedObjects(repoDir, previous, resulting, "main")` must throw `IOException` whose message contains `"Missing LVC object"`, and the old object file must still exist after the failure, proving validation happens before any deletion.

### Parameters
None.

### Returns
`void`

---

## semanticRepositoryUpdateAreasChangesRegionsAndChunkRefs

### Signature
```java
private static void semanticRepositoryUpdateAreasChangesRegionsAndChunkRefs() throws Exception
```

### Description
Initializes a one-block project, then expands the region to `[17,1,1]` through `LvcSemanticRepository.updateSiteAreas` after changing the block at `(16,0,0)`. The expansion must commit, move HEAD, version the new region size, reference two chunks (both with tracked hashes), and give the two chunks distinct object ids. Shrinking the region back to `[1,1,1]` must commit again, drop the manifest to one full hash, keep tracked hashes aligned with the full hashes, move HEAD, and prune the removed chunk's object from the working tree while the expanded commit's tree still contains it.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcSemanticRepositoryLifecycleIntegrationTest_SDD.md](./LvcSemanticRepositoryLifecycleIntegrationTest_SDD.md)
