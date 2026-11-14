# LvcProjectRepositoryIntegrationTest

> **Software Detailed Documentation:** [LvcProjectRepositoryIntegrationTest_SDD.md](./LvcProjectRepositoryIntegrationTest_SDD.md)  
> **Source File:** [LvcProjectRepositoryIntegrationTest.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcProjectRepositoryIntegrationTest.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcProjectRepositoryIntegrationTest (Constructor)](#lvcprojectrepositoryintegrationtest-constructor)
- [runAll](#runall)
- [semanticRepoCommitsUseCurrentBranchHeadAndHistoryListsNewestFirst](#semanticrepocommitsusecurrentbranchheadandhistorylistsnewestfirst)
- [projectServiceListsSemanticRepositoriesAndPushesToRemote](#projectservicelistssemanticrepositoriesandpushestoremote)
- [projectRepositoryNamesCannotEscapeProjectRoot](#projectrepositorynamescannotescapeprojectroot)
- [projectSuccessPathsStartAtMinecraftDirectory](#projectsuccesspathsstartatminecraftdirectory)
- [projectServiceDeletesSemanticRepositoriesRecursively](#projectservicedeletessemanticrepositoriesrecursively)
- [remoteUrlConfigCanBeCreatedAndEdited](#remoteurlconfigcanbecreatedandedited)
- [pushUsesLastActiveBranchWhileHeadIsDetached](#pushuseslastactivebranchwhileheadisdetached)
- [See Also](#see-also)


## Usage

`LvcProjectRepositoryIntegrationTest` covers the project/repository boundary: commits must parent the current branch `HEAD`, history must list newest first, `LvcProjectCatalog` must list and delete only valid semantic repositories, `LvcProjectPaths` must keep repository directories inside the run directory, and `LvcGitRemoteOps` must configure HTTPS remotes and push even when `HEAD` is detached. Cases use temporary directories, `FakeWorldReader`, and the `LvcRepositoryTestSupport` helpers (`createInitialCommit`, `commitSingleBlock`, `createTwoCommitRepo`, `assertRejectedProjectName`, `SemanticRepo`). `LvcRepositoryIntegrationTest.runAll()` invokes the suite.

---

## Decomposition Diagram

Function-level call decomposition for `LvcProjectRepositoryIntegrationTest.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcProjectRepositoryIntegrationTest.java
skinparam packageStyle rectangle

rectangle "LvcProjectRepositoryIntegrationTest.java" <<FileLevel>> as file_LvcProjectRepositoryIntegrationTest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcProjectRepositoryIntegrationTest {
    component "LvcProjectRepositoryIntegrationTest.java::<b>LvcProjectRepositoryIntegrationTest()</b>" <<FunctionLevel>> as m_1
    component "LvcProjectRepositoryIntegrationTest.java::<b>projectRepositoryNamesCannotEscapeProjectRoot()</b>" <<FunctionLevel>> as m_2
    component "LvcProjectRepositoryIntegrationTest.java::<b>projectServiceDeletesSemanticRepositoriesRecursively()</b>" <<FunctionLevel>> as m_3
    component "LvcProjectRepositoryIntegrationTest.java::<b>projectServiceListsSemanticRepositoriesAndPushesToRemote()</b>" <<FunctionLevel>> as m_4
    component "LvcProjectRepositoryIntegrationTest.java::<b>projectSuccessPathsStartAtMinecraftDirectory()</b>" <<FunctionLevel>> as m_5
    component "LvcProjectRepositoryIntegrationTest.java::<b>pushUsesLastActiveBranchWhileHeadIsDetached()</b>" <<FunctionLevel>> as m_6
    component "LvcProjectRepositoryIntegrationTest.java::<b>remoteUrlConfigCanBeCreatedAndEdited()</b>" <<FunctionLevel>> as m_7
    component "LvcProjectRepositoryIntegrationTest.java::<b>runAll()</b>" <<FunctionLevel>> as m_8
    component "LvcProjectRepositoryIntegrationTest.java::<b>semanticRepoCommitsUseCurrentBranchHeadAndHistoryListsNewestFirst()</b>" <<FunctionLevel>> as m_9
  }
}

cloud "assertEquals()" as ext_4
cloud "assertRejectedProjectName()" as ext_5
cloud "assertTrue()" as ext_11
cloud "build()" as ext_18
cloud "checkoutCommitToWorkingTree()" as ext_23
cloud "commit()" as ext_19
cloud "commitSingleBlock()" as ext_29
cloud "contains()" as ext_13
cloud "createInitialCommit()" as ext_7
cloud "createTwoCommitRepo()" as ext_22
cloud "deleteProject()" as ext_10
cloud "exists()" as ext_12
cloud "filter()" as ext_9
cloud "hasRemote()" as ext_26
cloud "id()" as ext_31
cloud "init()" as ext_15
cloud "listCommits()" as ext_30
cloud "listProjects()" as ext_14
cloud "message()" as ext_32
cloud "minecraftDisplayPath()" as ext_20
cloud "normalize()" as ext_2
cloud "of()" as ext_21
cloud "path()" as ext_24
cloud "push()" as ext_17
cloud "remoteOriginUrl()" as ext_27
cloud "reposDirectory()" as ext_1
cloud "repositoryDirectory()" as ext_3
cloud "resolve()" as ext_6
cloud "resolveHead()" as ext_25
cloud "run()" as ext_28
cloud "setRemote()" as ext_16
cloud "writeString()" as ext_8

m_2 --> ext_1
m_2 --> ext_2
m_2 --> ext_3
m_2 --> ext_4
m_2 --> ext_5
m_3 --> ext_3
m_3 --> ext_1
m_3 --> ext_6
m_3 --> ext_7
m_3 --> ext_8
m_3 --> ext_9
m_3 --> ext_10
m_3 --> ext_11
m_3 --> ext_12
m_3 --> ext_13
m_4 --> ext_1
m_4 --> ext_6
m_4 --> ext_7
m_4 --> ext_14
m_4 --> ext_4
m_4 --> ext_15
m_4 --> ext_16
m_4 --> ext_17
m_4 --> ext_18
m_4 --> ext_19
m_4 --> ext_11
m_4 --> ext_13
m_5 --> ext_3
m_5 --> ext_20
m_5 --> ext_4
m_5 --> ext_21
m_5 --> ext_11
m_5 --> ext_13
m_6 --> ext_22
m_6 --> ext_23
m_6 --> ext_24
m_6 --> ext_19
m_6 --> ext_6
m_6 --> ext_15
m_6 --> ext_16
m_6 --> ext_17
m_6 --> ext_18
m_6 --> ext_4
m_6 --> ext_11
m_6 --> ext_13
m_6 --> ext_25
m_7 --> ext_7
m_7 --> ext_11
m_7 --> ext_26
m_7 --> ext_16
m_7 --> ext_4
m_7 --> ext_27
m_7 --> ext_13
m_8 --> ext_28
m_9 --> ext_7
m_9 --> ext_29
m_9 --> ext_4
m_9 --> ext_6
m_9 --> ext_19
m_9 --> ext_30
m_9 --> ext_31
m_9 --> ext_32
@enduml
```

PlantUML sources: [light theme](LvcProjectRepositoryIntegrationTest_decomposition_light.puml) · [dark theme](LvcProjectRepositoryIntegrationTest_decomposition_dark.puml)

---

## LvcProjectRepositoryIntegrationTest (Constructor)

### Signature
```java
private LvcProjectRepositoryIntegrationTest()
```

### Description
Private no-op constructor that keeps this static test suite non-instantiable.

### Parameters
None.

### Returns
`LvcProjectRepositoryIntegrationTest` instance.

---

## runAll

### Signature
```java
static void runAll() throws Exception
```

### Description
Registers and executes the seven project/repository scenarios in source order through `IntegrationTestSupport.run`, which labels each case and rethrows the first failure. `LvcRepositoryIntegrationTest.runAll()` calls it before the branch, merge, and checkout/undo suites.

### Parameters
None.

### Returns
`void`

---

## semanticRepoCommitsUseCurrentBranchHeadAndHistoryListsNewestFirst

### Signature
```java
private static void semanticRepoCommitsUseCurrentBranchHeadAndHistoryListsNewestFirst() throws Exception
```

### Description
Creates three commits with `createInitialCommit` and `commitSingleBlock`, then inspects the repository with JGit. `HEAD` must be the newest commit with exactly one parent equal to the previous commit rather than any commit supplied through the manifest, the checked-out branch must be `refs/heads/<LvcGitBranchOps.DEFAULT_BRANCH>`, and `LvcGitHistoryOps.listCommits` must return all three commits newest first.

### Parameters
None.

### Returns
`void`

---

## projectServiceListsSemanticRepositoriesAndPushesToRemote

### Signature
```java
private static void projectServiceListsSemanticRepositoriesAndPushesToRemote() throws Exception
```

### Description
Creates one initialized semantic repository and one plain directory under `LvcProjectPaths.reposDirectory(runDir)`. `LvcProjectCatalog.listProjects` must return only the semantic repository, after which a bare remote is initialized, `LvcGitRemoteOps.setRemote`/`push` must publish `refs/heads/main` at the commit, and the returned push statuses must mention that branch.

### Parameters
None.

### Returns
`void`

---

## projectRepositoryNamesCannotEscapeProjectRoot

### Signature
```java
private static void projectRepositoryNamesCannotEscapeProjectRoot() throws Exception
```

### Description
Checks that a normal name resolves to a directory whose parent is `LvcProjectPaths.reposDirectory(runDir)`, then feeds `.`, `..`, `../escape`, `nested/project`, and `nested\project` to `LvcProjectPaths.repositoryDirectory`. Every unsafe name must be rejected with an `IllegalArgumentException` mentioning `LVC repository name` through `assertRejectedProjectName`.

### Parameters
None.

### Returns
`void`

---

## projectSuccessPathsStartAtMinecraftDirectory

### Signature
```java
private static void projectSuccessPathsStartAtMinecraftDirectory() throws Exception
```

### Description
Builds a display path for a project created under the run directory and expects `.minecraft/gitmatica-projects/Display Project` using `LvcProjectPaths.REPOS_DIRECTORY`. A path outside the run directory must be rejected with an `IllegalArgumentException` whose message contains `inside the Minecraft game directory`.

### Parameters
None.

### Returns
`void`

---

## projectServiceDeletesSemanticRepositoriesRecursively

### Signature
```java
private static void projectServiceDeletesSemanticRepositoriesRecursively() throws Exception
```

### Description
Deletes a valid project containing untracked files, a read-only file, and a read-only object file; the entire directory must disappear. It then asks `LvcProjectCatalog.deleteProject` to delete a plain directory and expects an `IOException` containing `Not a valid LVC project repository`, with that directory's files left intact.

### Parameters
None.

### Returns
`void`

---

## remoteUrlConfigCanBeCreatedAndEdited

### Signature
```java
private static void remoteUrlConfigCanBeCreatedAndEdited() throws Exception
```

### Description
Starts from a repository without an origin and calls `LvcGitRemoteOps.setRemote` with a padded HTTPS URL, then with a replacement URL. The origin URL must be trimmed and updated together with the fetch refspec and the default branch's `remote`/`merge` config; blank and SSH URLs must be rejected without changing the existing remote.

### Parameters
None.

### Returns
`void`

---

## pushUsesLastActiveBranchWhileHeadIsDetached

### Signature
```java
private static void pushUsesLastActiveBranchWhileHeadIsDetached() throws Exception
```

### Description
Detaches `HEAD` at the first of two commits, configures a bare remote, and pushes. The remote `refs/heads/main` must point at the second commit (the last active branch tip), the status list must mention the branch, and `LvcRepository.resolveHead` must still report the detached first commit.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcProjectRepositoryIntegrationTest_SDD.md](./LvcProjectRepositoryIntegrationTest_SDD.md)
