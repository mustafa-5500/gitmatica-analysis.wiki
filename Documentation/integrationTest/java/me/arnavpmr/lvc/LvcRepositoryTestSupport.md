# LvcRepositoryTestSupport

> **Software Detailed Documentation:** [LvcRepositoryTestSupport_SDD.md](./LvcRepositoryTestSupport_SDD.md)  
> **Source File:** [LvcRepositoryTestSupport.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcRepositoryTestSupport.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcRepositoryTestSupport (Constructor)](#lvcrepositorytestsupport-constructor)
- [expectedResolvedConflictState](#expectedresolvedconflictstate)
- [assertRejectedProjectName](#assertrejectedprojectname)
- [assertCreateBranchRejected](#assertcreatebranchrejected)
- [assertDeleteBranchRejected](#assertdeletebranchrejected)
- [assertRenameBranchRejected](#assertrenamebranchrejected)
- [assertBranchTipRejected](#assertbranchtiprejected)
- [assertMergeRestoreJournal](#assertmergerestorejournal)
- [createTwoCommitRepo](#createtwocommitrepo)
- [createInitialCommit](#createinitialcommit)
- [commitSingleBlock](#commitsingleblock)
- [commitCurrent](#commitcurrent)
- [readOnlyChunk](#readonlychunk)
- [See Also](#see-also)


## Usage

`LvcRepositoryTestSupport` is the shared fixture layer for the repository integration suites. Test classes import its static methods (`import static me.arnavpmr.lvc.LvcRepositoryTestSupport.*;`) to create temporary semantic repositories, commit block changes, read back a single chunk, and assert rejection messages and merge-journal contents. All methods are package-private static helpers that operate on paths supplied by the caller; the temporary directories themselves are created by `Files.createTempDirectory` inside `createTwoCommitRepo`. `createTwoCommitRepo` returns the nested `SemanticRepo` record bundling the repository path, the shared `FakeWorldReader`, and the two generated `LvcSemanticRepository.CommitResult` values.

---

## Decomposition Diagram

Function-level call decomposition for `LvcRepositoryTestSupport.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcRepositoryTestSupport.java
skinparam packageStyle rectangle

rectangle "LvcRepositoryTestSupport.java" <<FileLevel>> as file_LvcRepositoryTestSupport {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcRepositoryTestSupport {
    component "LvcRepositoryTestSupport.java::<b>LvcRepositoryTestSupport()</b>" <<FunctionLevel>> as m_1
    component "LvcRepositoryTestSupport.java::<b>SemanticRepo()</b>" <<FunctionLevel>> as m_2
    component "LvcRepositoryTestSupport.java::<b>assertBranchTipRejected()</b>" <<FunctionLevel>> as m_3
    component "LvcRepositoryTestSupport.java::<b>assertCreateBranchRejected()</b>" <<FunctionLevel>> as m_4
    component "LvcRepositoryTestSupport.java::<b>assertDeleteBranchRejected()</b>" <<FunctionLevel>> as m_5
    component "LvcRepositoryTestSupport.java::<b>assertMergeRestoreJournal()</b>" <<FunctionLevel>> as m_6
    component "LvcRepositoryTestSupport.java::<b>assertRejectedProjectName()</b>" <<FunctionLevel>> as m_7
    component "LvcRepositoryTestSupport.java::<b>assertRenameBranchRejected()</b>" <<FunctionLevel>> as m_8
    component "LvcRepositoryTestSupport.java::<b>commitCurrent()</b>" <<FunctionLevel>> as m_9
    component "LvcRepositoryTestSupport.java::<b>commitSingleBlock()</b>" <<FunctionLevel>> as m_10
    component "LvcRepositoryTestSupport.java::<b>createInitialCommit()</b>" <<FunctionLevel>> as m_11
    component "LvcRepositoryTestSupport.java::<b>createTwoCommitRepo()</b>" <<FunctionLevel>> as m_12
    component "LvcRepositoryTestSupport.java::<b>expectedResolvedConflictState()</b>" <<FunctionLevel>> as m_13
    component "LvcRepositoryTestSupport.java::<b>readOnlyChunk()</b>" <<FunctionLevel>> as m_14
  }
}

cloud "LvcIntPosition()" as ext_18
cloud "assertEquals()" as ext_8
cloud "assertNotNull()" as ext_7
cloud "assertTrue()" as ext_2
cloud "checksum()" as ext_10
cloud "commitSite()" as ext_13
cloud "contains()" as ext_3
cloud "createAndCheckoutBranch()" as ext_4
cloud "decode()" as ext_23
cloud "deleteBranch()" as ext_5
cloud "initProject()" as ext_19
cloud "localBranchTipCommitId()" as ext_1
cloud "next()" as ext_22
cloud "operation()" as ext_9
cloud "placementAt()" as ext_15
cloud "player()" as ext_16
cloud "read()" as ext_6
cloud "readManifest()" as ext_14
cloud "readObject()" as ext_24
cloud "renameBranch()" as ext_12
cloud "repositoryDirectory()" as ext_11
cloud "setBlock()" as ext_17
cloud "singleLineSite()" as ext_20
cloud "site()" as ext_21

m_3 --> ext_1
m_3 --> ext_2
m_3 --> ext_3
m_4 --> ext_4
m_4 --> ext_2
m_4 --> ext_3
m_5 --> ext_5
m_5 --> ext_2
m_5 --> ext_3
m_6 --> ext_6
m_6 --> ext_7
m_6 --> ext_8
m_6 --> ext_9
m_6 --> ext_2
m_6 --> ext_10
m_7 --> ext_11
m_7 --> ext_2
m_7 --> ext_3
m_8 --> ext_12
m_8 --> ext_2
m_8 --> ext_3
m_9 --> ext_13
m_9 --> ext_14
m_9 --> ext_15
m_9 --> ext_16
m_10 --> ext_17
m_10 --> ext_18
m_10 --> ext_13
m_10 --> ext_15
m_10 --> ext_16
m_11 --> ext_19
m_11 --> ext_20
m_11 --> ext_15
m_11 --> ext_16
m_12 <--> m_11
m_12 <--> m_10
m_12 --> m_2
m_14 --> ext_14
m_14 --> ext_21
m_14 --> ext_22
m_14 --> ext_23
m_14 --> ext_24
@enduml
```

PlantUML sources: [light theme](LvcRepositoryTestSupport_decomposition_light.puml) · [dark theme](LvcRepositoryTestSupport_decomposition_dark.puml)

---

## LvcRepositoryTestSupport (Constructor)

### Signature
```java
private LvcRepositoryTestSupport()
```

### Description
Private no-op constructor that keeps this static helper class non-instantiable.

### Parameters
None.

### Returns
`LvcRepositoryTestSupport` instance.

---

## expectedResolvedConflictState

### Signature
```java
static String expectedResolvedConflictState(LvcBranchMergeConflictResolution resolution)
```

### Description
Returns the block state a resolved merge must leave at the conflicting position: `minecraft:stone` for `BASE`, `minecraft:gold_block` for `INCOMING`, and `minecraft:dirt` for `YOURS`. The exhaustive `switch` expression fails to compile if a resolution constant is added without updating this helper.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `resolution` | `LvcBranchMergeConflictResolution` | Conflict side whose expected resulting block state is requested; must not be `null`. |

### Returns
`String`  -  the expected block-state identifier for the requested resolution.

---

## assertRejectedProjectName

### Signature
```java
static void assertRejectedProjectName(Path runDir, String name)
```

### Description
Calls `LvcProjectPaths.repositoryDirectory(runDir, name)` and expects it to throw `IllegalArgumentException` whose message contains `LVC repository name`; a returned path fails the test with `AssertionError("project name should be rejected: " + name)`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `runDir` | `Path` | Base directory under which the repository directory is resolved. |
| `name` | `String` | Candidate project name that must be rejected by path validation. |

### Returns
`void`

---

## assertCreateBranchRejected

### Signature
```java
static void assertCreateBranchRejected(Path repoDir, String branchName, String expectedMessage)
```

### Description
Calls `LvcGitBranchOps.createAndCheckoutBranch(repoDir, branchName)` and expects any exception whose message contains `expectedMessage`. If the call succeeds it throws `AssertionError("branch name should be rejected: " + branchName)`; a message mismatch fails through the `IntegrationTestSupport.assertTrue` diagnostic.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repoDir` | `Path` | Semantic repository directory. |
| `branchName` | `String` | Invalid or duplicate branch name to attempt. |
| `expectedMessage` | `String` | Fragment the rejection message must contain. |

### Returns
`void`

---

## assertDeleteBranchRejected

### Signature
```java
static void assertDeleteBranchRejected(Path repoDir, String branchName, String expectedMessage)
```

### Description
Calls `LvcGitBranchOps.deleteBranch(repoDir, branchName)` and expects any exception whose message contains `expectedMessage`; success fails the test with `AssertionError("branch delete should be rejected: " + branchName)`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repoDir` | `Path` | Semantic repository directory. |
| `branchName` | `String` | Branch deletion that must be refused (checked-out branch, missing branch, or invalid name). |
| `expectedMessage` | `String` | Fragment the rejection message must contain. |

### Returns
`void`

---

## assertRenameBranchRejected

### Signature
```java
static void assertRenameBranchRejected(Path repoDir, String oldName, String newName, String expectedMessage)
```

### Description
Calls `LvcGitBranchOps.renameBranch(repoDir, oldName, newName)` and expects any exception whose message contains `expectedMessage`; success fails the test with an `AssertionError` that names both the source and target branch.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repoDir` | `Path` | Semantic repository directory. |
| `oldName` | `String` | Existing branch name passed to the rename. |
| `newName` | `String` | Target name that must be rejected or that duplicates an existing branch. |
| `expectedMessage` | `String` | Fragment the rejection message must contain. |

### Returns
`void`

---

## assertBranchTipRejected

### Signature
```java
static void assertBranchTipRejected(Path repoDir, String branchName, String expectedMessage)
```

### Description
Calls `LvcGitBranchOps.localBranchTipCommitId(repoDir, branchName)` and expects any exception whose message contains `expectedMessage`; success fails with `AssertionError("branch tip lookup should be rejected: " + branchName)`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repoDir` | `Path` | Semantic repository directory. |
| `branchName` | `String` | Branch whose tip lookup must fail (for example a missing branch). |
| `expectedMessage` | `String` | Fragment the rejection message must contain. |

### Returns
`void`

---

## assertMergeRestoreJournal

### Signature
```java
static void assertMergeRestoreJournal(Path repoDir, String targetCommit, String targetBranch, String sourceBranch, String previousHead) throws Exception
```

### Description
Reads the pending recovery entry with `LvcOperationJournal.read(repoDir)` and asserts that it is non-null, that its operation is `LvcOperationJournal.Operation.MERGE.name()`, that its phase is `restore`, and that its target commit, target branch, source branch, and previous head match the arguments. It also requires a non-blank checksum, so a successful merge must persist a complete journal record until the world restore finishes.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repoDir` | `Path` | Semantic repository directory. |
| `targetCommit` | `String` | Commit the merge produced and that the restore must check out. |
| `targetBranch` | `String` | Branch checked out at merge time. |
| `sourceBranch` | `String` | Branch that was merged in. |
| `previousHead` | `String` | Commit id of the target branch before the merge. |

### Returns
`void`

---

## createTwoCommitRepo

### Signature
```java
static SemanticRepo createTwoCommitRepo(String name) throws Exception
```

### Description
Creates a `Files.createTempDirectory("lvc-semantic-git-")` repository, initializes it through `createInitialCommit` with a `FakeWorldReader` defaulting to `minecraft:stone`, and then adds a second commit that changes `(0,0,0)` to `minecraft:dirt`. The project name is used as the commit player prefix (`<name>One`, `<name>Two`) and the second commit message is `second`; the result is returned as a `SemanticRepo` holding the path, reader, and both commit results.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `name` | `String` | Project name used for the initialized repository and the fixture player names. |

### Returns
`SemanticRepo`  -  the temporary repository path, its `FakeWorldReader`, and the first and second `CommitResult`.

---

## createInitialCommit

### Signature
```java
static LvcSemanticRepository.CommitResult createInitialCommit(Path repoDir, String projectName, FakeWorldReader reader, String playerName) throws Exception
```

### Description
Initializes a semantic project with `LvcSemanticRepository.initProject`, using the one-block `singleLineSite()` fixture, placement `(0,0,0)`, the caller's reader, and the given player name. The repository directory must be empty or new, because initialization creates the project metadata and first commit.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repoDir` | `Path` | Directory that becomes the project repository. |
| `projectName` | `String` | Display name stored in the manifest. |
| `reader` | `FakeWorldReader` | World content used to capture the initial chunk. |
| `playerName` | `String` | Author recorded on the initial commit. |

### Returns
`LvcSemanticRepository.CommitResult`  -  the initialization result, including the first commit and manifest.

---

## commitSingleBlock

### Signature
```java
static LvcSemanticRepository.CommitResult commitSingleBlock(Path repoDir, LvcSemanticRepository.CommitResult previous, FakeWorldReader reader, String blockState, String playerName, String message) throws Exception
```

### Description
Sets the origin position `(0,0,0)` of the fake world to `blockState` and commits site `main` with `previous.manifest()`, placement `(0,0,0)`, the reader, the player name, and the message. Because every commit edits the same block, the helper produces single-block semantic diffs for branch and merge scenarios.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repoDir` | `Path` | Semantic repository directory. |
| `previous` | `LvcSemanticRepository.CommitResult` | Commit result whose manifest is the base for the new commit. |
| `reader` | `FakeWorldReader` | World content after the block change. |
| `blockState` | `String` | Block-state id written at `(0,0,0)`. |
| `playerName` | `String` | Author recorded on the new commit. |
| `message` | `String` | Commit message. |

### Returns
`LvcSemanticRepository.CommitResult`  -  the new commit result and its updated manifest.

---

## commitCurrent

### Signature
```java
static LvcSemanticRepository.CommitResult commitCurrent(Path repoDir, FakeWorldReader reader, String playerName, String message) throws Exception
```

### Description
Re-reads the on-disk manifest with `LvcSemanticRepository.readManifest(repoDir)` and commits site `main` against the current working tree, so callers do not have to thread the previous `CommitResult` through. It uses placement `(0,0,0)` and the supplied reader, player, and message.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repoDir` | `Path` | Semantic repository directory. |
| `reader` | `FakeWorldReader` | World content to capture. |
| `playerName` | `String` | Author recorded on the commit. |
| `message` | `String` | Commit message. |

### Returns
`LvcSemanticRepository.CommitResult`  -  the commit result; its `commit()` is `null` when the content did not change.

---

## readOnlyChunk

### Signature
```java
static LvcChunk readOnlyChunk(Path repoDir) throws Exception
```

### Description
Reads the working-tree manifest, takes the first object id from `manifest.site("main").fullHashes().values()`, loads that object with `LvcChunkStore.readObject`, and decodes it with `LvcChunkCodec.decode`. It is intended for fixtures whose site has exactly one chunk, so the single hash is the chunk whose tracked ordinals the test asserts.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repoDir` | `Path` | Semantic repository directory. |

### Returns
`LvcChunk`  -  the decoded chunk stored under the first full hash of site `main`.

---

## See Also

- **Software Detailed Design:** [LvcRepositoryTestSupport_SDD.md](./LvcRepositoryTestSupport_SDD.md)
