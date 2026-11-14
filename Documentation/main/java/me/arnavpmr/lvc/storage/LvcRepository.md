# LvcRepository

> **Software Detailed Documentation:** [LvcRepository_SDD.md](./LvcRepository_SDD.md)  
> **Source File:** [LvcRepository.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/storage/LvcRepository.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcRepository (Constructor)](#lvcrepository-constructor)
- [resolveHead](#resolvehead)
- [commitFilePatterns (HEAD parent)](#commitfilepatterns-head-parent)
- [commitFilePatternsWithParents](#commitfilepatternswithparents)
- [commitFilePatterns (explicit parents)](#commitfilepatterns-explicit-parents)
- [requireCommittableHead](#requirecommittablehead)
- [openOrCreateGit](#openorcreategit)
- [createCommit](#createcommit)
- [createCommitBytes](#createcommitbytes)
- [updateHead](#updatehead)
- [See Also](#see-also)


## Usage

`LvcRepository` is the low-level Git commit layer for an LVC project: it resolves the current `HEAD`, stages the LVC file patterns, and writes a commit object with LVC-specific headers. The semantic repository calls the package-private `commitFilePatterns` for ordinary saves and initial commits, while [`LvcBranchMergeOps`](../git/LvcBranchMergeOps.md) calls `commitFilePatternsWithParents` to record a merge commit with two parents. Read paths such as checkout, overlay, and recovery call `resolveHead` to tell an empty project from a committed one. All methods perform blocking JGit and filesystem work with no internal scheduling or locking, so callers must serialize commits against the same repository.

---

## Decomposition Diagram

Function-level call decomposition for `LvcRepository.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/storage/LvcRepository.java
skinparam packageStyle rectangle

rectangle "LvcRepository.java" <<FileLevel>> as file_LvcRepository {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcRepository {
    component "LvcRepository.java::<b>LvcRepository()</b>" <<FunctionLevel>> as m_1
    component "LvcRepository.java::<b>commitFilePatterns()</b>" <<FunctionLevel>> as m_2
    component "LvcRepository.java::<b>commitFilePatternsWithParents()</b>" <<FunctionLevel>> as m_3
    component "LvcRepository.java::<b>createCommit()</b>" <<FunctionLevel>> as m_4
    component "LvcRepository.java::<b>createCommitBytes()</b>" <<FunctionLevel>> as m_5
    component "LvcRepository.java::<b>openOrCreateGit()</b>" <<FunctionLevel>> as m_6
    component "LvcRepository.java::<b>requireCommittableHead()</b>" <<FunctionLevel>> as m_7
    component "LvcRepository.java::<b>resolveHead()</b>" <<FunctionLevel>> as m_8
    component "LvcRepository.java::<b>updateHead()</b>" <<FunctionLevel>> as m_9
  }
}

cloud "create()" as ext_4
cloud "init()" as ext_3
cloud "resolve()" as ext_2
cloud "toPersonIdent()" as ext_1

m_2 --> m_7
m_2 <--> m_4
m_3 <--> m_6
m_3 <--> m_2
m_4 --> ext_1
m_4 <--> m_5
m_4 --> m_9
m_6 --> ext_2
m_6 --> ext_3
m_7 --> ext_2
m_8 --> ext_4
m_8 --> ext_2
@enduml
```

PlantUML sources: [light theme](LvcRepository_decomposition_light.puml) · [dark theme](LvcRepository_decomposition_dark.puml)

---

## Fields

- `LVC_VERSION` (`int`) — Commit format version `1`, written as the `lvc-version` header of every LVC commit.

---

## LvcRepository (Constructor)

### Signature
```java
private LvcRepository()
```

### Description
Private no-op constructor that prevents instantiation of this static commit helper.

### Parameters
None.

### Returns
`LvcRepository` instance.

---

## resolveHead

### Signature
```java
@Nullable
public static ObjectId resolveHead(Path directory) throws IOException
```

### Description
Opens the `.git` directory under `directory` with `FileRepositoryBuilder.create` and resolves `HEAD` without creating or modifying anything. It returns `null` whenever `HEAD` cannot be resolved, which covers an unborn branch as well as a directory that has no repository metadata. A malformed repository configuration or a failing ref read propagates as `IOException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `directory` | `Path` | Project working directory whose `.git` subdirectory is opened; non-null. |

### Returns
`ObjectId` — current `HEAD` commit, or `null` for an unborn branch.

---

## commitFilePatterns (HEAD parent)

### Signature
```java
@Nullable
static RevCommit commitFilePatterns(Path directory, LvcPlayerIdentity player, String message,
                                    List<String> filePatterns, boolean allowEmpty)
        throws IOException, GitAPIException
```

### Description
Package-private convenience overload that opens or initializes the repository, resolves the current `HEAD`, and delegates to the core commit routine with `HEAD` as the single parent (or no parent when `HEAD` is unborn). It returns `null` when `allowEmpty` is `false` and staging leaves the work tree clean, and otherwise returns the new commit. Unlike the parent-list overload, it performs no explicit null check on `directory`; a null directory fails with `NullPointerException` when the repository path is resolved.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `directory` | `Path` | Project working directory; must be non-null. |
| `player` | `LvcPlayerIdentity` | Author/committer identity; non-null. |
| `message` | `String` | Commit message; non-null and embedded verbatim. |
| `filePatterns` | `List<String>` | Pathspecs staged before committing; non-null. |
| `allowEmpty` | `boolean` | When `true`, a commit is created even if staging produces no changes. |

### Returns
`RevCommit` — the new commit, or `null` when there is nothing to commit and empty commits are not allowed.

---

## commitFilePatternsWithParents

### Signature
```java
@Nullable
public static RevCommit commitFilePatternsWithParents(Path directory, LvcPlayerIdentity player, String message,
                                                      List<String> filePatterns, List<ObjectId> parents,
                                                      boolean allowEmpty) throws IOException, GitAPIException
```

### Description
Public commit entry point that passes an explicit parent list to the core routine, which is how a merge commit records both the previous branch tip and the merged tip. The directory is null-checked before the repository is opened or initialized. The return and failure behavior matches the package-private overload.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `directory` | `Path` | Project working directory; non-null. |
| `player` | `LvcPlayerIdentity` | Author/committer identity; non-null. |
| `message` | `String` | Commit message; non-null and embedded verbatim. |
| `filePatterns` | `List<String>` | Pathspecs staged before committing; non-null. |
| `parents` | `List<ObjectId>` | Parent commit ids in commit-header order; non-null, may be empty for a root commit. |
| `allowEmpty` | `boolean` | When `true`, a commit is created even if staging produces no changes. |

### Returns
`RevCommit` — the new commit, or `null` when there is nothing to commit and empty commits are not allowed.

---

## commitFilePatterns (explicit parents)

### Signature
```java
@Nullable
private static RevCommit commitFilePatterns(Git git, LvcPlayerIdentity player, String message,
                                            List<String> filePatterns, List<ObjectId> parents,
                                            boolean allowEmpty) throws IOException, GitAPIException
```

### Description
Core commit routine. It null-checks the identity, message, patterns, and parents; rejects a detached `HEAD` that already points at a commit; stages each pattern with `git.add()` and then re-stages the same patterns with `setUpdate(true)` so tracked deletions are included. When `allowEmpty` is `false`, a clean `Status` after staging returns `null` without writing a commit. Otherwise it creates the commit object, updates `HEAD`, parses the new id with `RevWalk`, and returns the `RevCommit`. The tree is taken from the repository index, so anything already staged in that repository is included in the commit.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `git` | `Git` | Open JGit handle for the project repository. |
| `player` | `LvcPlayerIdentity` | Author/committer identity; non-null. |
| `message` | `String` | Commit message; non-null. |
| `filePatterns` | `List<String>` | Pathspecs to stage; non-null. |
| `parents` | `List<ObjectId>` | Parent commit ids; non-null. |
| `allowEmpty` | `boolean` | Whether to commit when staging produces no changes. |

### Returns
`RevCommit` — parsed new commit, or `null` when skipped as empty.

---

## requireCommittableHead

### Signature
```java
private static void requireCommittableHead(Repository repository) throws IOException
```

### Description
Allows commits when `HEAD` is a local branch (`refs/heads/…`) or when `HEAD` cannot be resolved because the branch is unborn. A detached `HEAD` that already resolves to a commit is rejected with `IOException` naming `main` (`LvcGitBranchOps.DEFAULT_BRANCH`) and telling the caller to check out that branch before committing. The check runs before staging, so even a would-be no-op commit fails on a detached `HEAD`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Open JGit repository whose `HEAD` is inspected. |

### Returns
`void`

---

## openOrCreateGit

### Signature
```java
private static Git openOrCreateGit(Path directory) throws GitAPIException, IOException
```

### Description
Opens the repository with `Git.open` when `directory/.git` is a directory; otherwise it initializes a new repository at `directory` with initial branch `main`. A `.git` indirection file (linked worktree or submodule checkout) is not recognized as a repository, because the check tests `Files.isDirectory`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `directory` | `Path` | Project working directory. |

### Returns
`Git` — open handle; the caller closes it.

---

## createCommit

### Signature
```java
private static ObjectId createCommit(Repository repository, LvcPlayerIdentity player, List<ObjectId> parents, String message) throws IOException
```

### Description
Builds the author/committer identity with `LvcPlayerIdentity.toPersonIdent`, opens an `ObjectInserter`, writes the tree from the repository's `DirCache`, and inserts a commit object built by `createCommitBytes`. After flushing the inserter it updates `HEAD`, using the first parent as the expected old object id, and returns the new commit id. If `updateHead` fails, the already-flushed commit object remains in the object database as an unreachable object.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Open JGit repository. |
| `player` | `LvcPlayerIdentity` | Identity converted to a JGit `PersonIdent`. |
| `parents` | `List<ObjectId>` | Parent ids; the first is the expected previous tip. |
| `message` | `String` | Commit message embedded in the commit object. |

### Returns
`ObjectId` — id of the inserted commit.

---

## createCommitBytes

### Signature
```java
private static byte[] createCommitBytes(ObjectId treeId, PersonIdent identity, List<ObjectId> parents, String message)
```

### Description
Builds the raw commit object text in a fixed order: `tree`, one `parent` line per parent, `author`, `committer`, `lvc-version 1`, `x-created-by lvc`, a blank line, and the message followed by a newline. The result is encoded as UTF-8. The method performs no message validation; blank-message rejection belongs to the semantic layer.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `treeId` | `ObjectId` | Root tree written from the index. |
| `identity` | `PersonIdent` | Author and committer identity. |
| `parents` | `List<ObjectId>` | Parent ids in header order. |
| `message` | `String` | Commit message text. |

### Returns
`byte[]` — UTF-8 commit object payload, without the `commit <size>\0` Git object header.

---

## updateHead

### Signature
```java
private static void updateHead(Repository repository, ObjectId commitId, PersonIdent identity, @Nullable ObjectId parent, String message) throws IOException
```

### Description
Selects the current branch ref when `HEAD` points at `refs/heads/…`, otherwise `HEAD` itself, and applies a compare-and-set ref update: new id `commitId`, expected old id `parent` or the zero id for a root commit, reflog identity, and reflog message `commit: <message>`. Only `RefUpdate.Result.NEW` and `FAST_FORWARD` are accepted; every other result throws `IOException` with the result name.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Open JGit repository. |
| `commitId` | `ObjectId` | New commit id to store in the ref. |
| `identity` | `PersonIdent` | Reflog identity. |
| `parent` | `ObjectId` | Expected previous tip; `null` for a root commit. |
| `message` | `String` | Message included after `commit: ` in the reflog entry. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcRepository_SDD.md](./LvcRepository_SDD.md)
