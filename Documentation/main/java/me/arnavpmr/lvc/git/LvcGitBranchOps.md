# LvcGitBranchOps

> **Software Detailed Documentation:** [LvcGitBranchOps_SDD.md](./LvcGitBranchOps_SDD.md)  
> **Source File:** [LvcGitBranchOps.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcGitBranchOps.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcGitBranchOps (Constructor)](#lvcgitbranchops-constructor)
- [checkoutCommitToWorkingTree](#checkoutcommittoworkingtree)
- [checkoutBranchToWorkingTree](#checkoutbranchtoworkingtree)
- [createAndCheckoutBranch](#createandcheckoutbranch)
- [deleteBranch](#deletebranch)
- [renameBranch](#renamebranch)
- [localBranchTipCommitId](#localbranchtipcommitid)
- [headMatchesCommit](#headmatchescommit)
- [reattachHeadToBranchIfAtTip](#reattachheadtobranchifattip)
- [headPointerName](#headpointername)
- [isDetachedHead](#isdetachedhead)
- [preferredCheckoutBranchName](#preferredcheckoutbranchname)
- [listLocalBranches](#listlocalbranches)
- [validateNewBranchName (Path)](#validatenewbranchname-path)
- [hasUncommittedChanges](#hasuncommittedchanges)
- [resetWorkingTreeToHead](#resetworkingtreetohead)
- [checkoutBranchAndResetToCommit](#checkoutbranchandresettocommit)
- [resolveHeadCommitId](#resolveheadcommitid)
- [normalizeLocalBranchName](#normalizelocalbranchname)
- [currentBranch](#currentbranch)
- [validateNewBranchName (Repository)](#validatenewbranchname-repository)
- [addLocalBranchName](#addlocalbranchname)
- [localBranchExistsIgnoringCase](#localbranchexistsignoringcase)
- [See Also](#see-also)


## Usage

`LvcGitBranchOps` is the central utility for mutating and inspecting the local branch state of an LVC repository: creating, checking out, renaming and deleting branches, resolving branch tips, resetting the working tree, and re-attaching a detached HEAD. GUI controller actions and the checkout/rollback workflows call it with the repository's working-tree directory (the directory that contains `.git`); a path that is not a Git repository fails when JGit opens it. The class is never instantiated, keeps no instance state, and opens and closes a JGit `Git` handle per call, so every method blocks on repository I/O and callers invoke it on the client thread while serializing repository mutations through the active-operation guard. Methods normalize branch names (trimming and stripping a leading `refs/heads/`) and update the LVC bookkeeping stored in `.git/config` (`lvc.historyBranch` and `lvcBranchStart.<branch>.commit`) whenever the operation changes what should be considered the current history branch.

---

## Decomposition Diagram

Function-level call decomposition for `LvcGitBranchOps.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcGitBranchOps.java
skinparam packageStyle rectangle

rectangle "LvcGitBranchOps.java" <<FileLevel>> as file_LvcGitBranchOps {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcGitBranchOps {
    component "LvcGitBranchOps.java::<b>LvcGitBranchOps()</b>" <<FunctionLevel>> as m_1
    component "LvcGitBranchOps.java::<b>addLocalBranchName()</b>" <<FunctionLevel>> as m_2
    component "LvcGitBranchOps.java::<b>checkoutBranchAndResetToCommit()</b>" <<FunctionLevel>> as m_3
    component "LvcGitBranchOps.java::<b>checkoutBranchToWorkingTree()</b>" <<FunctionLevel>> as m_4
    component "LvcGitBranchOps.java::<b>checkoutCommitToWorkingTree()</b>" <<FunctionLevel>> as m_5
    component "LvcGitBranchOps.java::<b>createAndCheckoutBranch()</b>" <<FunctionLevel>> as m_6
    component "LvcGitBranchOps.java::<b>currentBranch()</b>" <<FunctionLevel>> as m_7
    component "LvcGitBranchOps.java::<b>deleteBranch()</b>" <<FunctionLevel>> as m_8
    component "LvcGitBranchOps.java::<b>hasUncommittedChanges()</b>" <<FunctionLevel>> as m_9
    component "LvcGitBranchOps.java::<b>headMatchesCommit()</b>" <<FunctionLevel>> as m_10
    component "LvcGitBranchOps.java::<b>headPointerName()</b>" <<FunctionLevel>> as m_11
    component "LvcGitBranchOps.java::<b>isDetachedHead()</b>" <<FunctionLevel>> as m_12
    component "LvcGitBranchOps.java::<b>listLocalBranches()</b>" <<FunctionLevel>> as m_13
    component "LvcGitBranchOps.java::<b>localBranchExistsIgnoringCase()</b>" <<FunctionLevel>> as m_14
    component "LvcGitBranchOps.java::<b>localBranchTipCommitId()</b>" <<FunctionLevel>> as m_15
    component "LvcGitBranchOps.java::<b>normalizeLocalBranchName()</b>" <<FunctionLevel>> as m_16
    component "LvcGitBranchOps.java::<b>preferredCheckoutBranchName()</b>" <<FunctionLevel>> as m_17
    component "LvcGitBranchOps.java::<b>reattachHeadToBranchIfAtTip()</b>" <<FunctionLevel>> as m_18
    component "LvcGitBranchOps.java::<b>renameBranch()</b>" <<FunctionLevel>> as m_19
    component "LvcGitBranchOps.java::<b>resetWorkingTreeToHead()</b>" <<FunctionLevel>> as m_20
    component "LvcGitBranchOps.java::<b>resolveHeadCommitId()</b>" <<FunctionLevel>> as m_21
    component "LvcGitBranchOps.java::<b>validateNewBranchName()</b>" <<FunctionLevel>> as m_22
  }
}

cloud "checkout()" as ext_3
cloud "clearBranchStart()" as ext_9
cloud "contains()" as ext_1
cloud "debug()" as ext_2
cloud "historyBranchRef()" as ext_12
cloud "moveBranchMetadata()" as ext_13
cloud "rememberBranchStart()" as ext_6
cloud "rememberCurrentBranch()" as ext_5
cloud "rememberHistoryBranch()" as ext_7
cloud "reset()" as ext_4
cloud "resolve()" as ext_11
cloud "resolveCommit()" as ext_10
cloud "setBranchNames()" as ext_8

m_2 --> ext_1
m_3 <--> m_16
m_3 --> ext_2
m_3 --> ext_3
m_3 --> ext_4
m_3 --> ext_5
m_4 <--> m_16
m_4 --> ext_2
m_4 --> ext_3
m_4 --> ext_5
m_5 --> ext_5
m_5 --> ext_3
m_6 <--> m_22
m_6 <--> m_21
m_6 --> ext_2
m_6 --> ext_3
m_6 --> ext_6
m_6 --> ext_7
m_8 <--> m_16
m_8 --> ext_2
m_8 --> ext_8
m_8 --> ext_9
m_10 <--> m_21
m_10 --> ext_10
m_11 <--> m_21
m_13 --> m_2
m_13 --> ext_2
m_15 <--> m_16
m_15 --> ext_11
m_15 --> ext_2
m_17 --> ext_12
m_18 <--> m_16
m_18 <--> m_21
m_18 --> ext_11
m_18 --> ext_3
m_18 --> ext_7
m_19 <--> m_16
m_19 <--> m_22
m_19 --> ext_2
m_19 --> ext_13
m_20 --> ext_4
m_21 --> ext_11
m_22 <--> m_16
m_22 <--> m_14
@enduml
```

PlantUML sources: [light theme](LvcGitBranchOps_decomposition_light.puml) · [dark theme](LvcGitBranchOps_decomposition_dark.puml)

---

## Fields

- `DEFAULT_BRANCH` (`String`)  -  Name of the initial and default branch, the literal `"main"`; used for `Git.init()` in `LvcRepository`/`LvcSemanticRepository`, as the history-branch fallback, and as the GUI's initial branch label.

---

## LvcGitBranchOps (Constructor)

### Signature
```java
private LvcGitBranchOps()
```

### Description
Private no-op constructor that keeps this static utility class non-instantiable.

### Parameters
None.

### Returns
`LvcGitBranchOps` instance.

---

## checkoutCommitToWorkingTree

### Signature
```java
public static void checkoutCommitToWorkingTree(Path repositoryDirectory, String commitId) throws GitAPIException, IOException
```

### Description
Records the currently checked-out local branch as the LVC history branch, then checks out `commitId` as a detached HEAD, replacing the tracked working-tree files with that commit's tree. The commit id is trimmed for the checkout; a blank id is rejected before the repository is opened. Because the history-branch bookkeeping is captured first, it keeps pointing at the branch the user left rather than at the detached commit.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | LVC repository working-tree directory; must not be null. |
| `commitId` | `String` | Commit id to check out (full or abbreviated); must not be null or blank. |

### Returns
`void`

---

## checkoutBranchToWorkingTree

### Signature
```java
public static void checkoutBranchToWorkingTree(Path repositoryDirectory, String branchName) throws GitAPIException, IOException
```

### Description
Normalizes the branch name, checks the branch out through JGit, and then records it as the LVC history branch so later history listings and pushes target it. Debug lines are emitted before and after the checkout. If the branch does not exist, JGit raises `GitAPIException` and the repository stays on its previous branch.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | LVC repository working-tree directory; must not be null. |
| `branchName` | `String` | Local branch to check out; a leading `refs/heads/` is stripped, and a blank name is rejected. |

### Returns
`void`

---

## createAndCheckoutBranch

### Signature
```java
public static String createAndCheckoutBranch(Path repositoryDirectory, String branchName) throws GitAPIException, IOException
```

### Description
Validates the new branch name against the repository, requires HEAD to resolve to a commit, and creates the branch at `HEAD` with JGit's create-branch checkout. On success it stores that start commit under `lvcBranchStart.<branch>.commit` and records the new ref as the history branch. A repository without any commit fails with `IOException("Create the first version before creating a branch")`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | LVC repository working-tree directory; must not be null. |
| `branchName` | `String` | Requested new branch name; validated by `validateNewBranchName` and trimmed/normalized. |

### Returns
`String`  -  the normalized short branch name that was created and checked out.

---

## deleteBranch

### Signature
```java
public static String deleteBranch(Path repositoryDirectory, String branchName) throws GitAPIException, IOException
```

### Description
Normalizes the name, requires the ref to exist and to not be the checked-out branch, then force-deletes it through JGit, discarding any commits reachable only from that branch. The branch's `lvcBranchStart` config section is removed afterwards. A missing or currently checked-out branch is rejected with `IllegalArgumentException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | LVC repository working-tree directory; must not be null. |
| `branchName` | `String` | Local branch to delete; must not be null, blank, or the current branch. |

### Returns
`String`  -  the normalized short name of the deleted branch.

---

## renameBranch

### Signature
```java
public static String renameBranch(Path repositoryDirectory, String oldName, String newName) throws GitAPIException, IOException
```

### Description
Normalizes both names, rejects a rename to the same name, validates the target name against existing refs, and requires the source ref to exist before calling JGit's branch rename. `LvcGitBranchMetadata.moveBranchMetadata` then carries the branch-start commit to the new name and repoints `lvc.historyBranch` if it referenced the old branch. The normalized new name is returned.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | LVC repository working-tree directory; must not be null. |
| `oldName` | `String` | Existing local branch to rename; must not be null or blank. |
| `newName` | `String` | Target local branch name; must differ from `oldName` after normalization and must not already exist. |

### Returns
`String`  -  the normalized short name of the renamed branch.

---

## localBranchTipCommitId

### Signature
```java
public static String localBranchTipCommitId(Path repositoryDirectory, String branchName) throws IOException
```

### Description
Looks up the branch ref with an exact `refs/heads/<branch>` match and resolves it to a commit, returning the full commit id. A branch that does not exist is an `IllegalArgumentException("Branch does not exist: ...")`; a ref that exists but does not peel to a commit is an `IOException("Branch has no commit: ...")`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | LVC repository working-tree directory; must not be null. |
| `branchName` | `String` | Local branch whose tip is wanted; normalized before lookup. |

### Returns
`String`  -  full hexadecimal id of the commit the branch points at.

---

## headMatchesCommit

### Signature
```java
public static boolean headMatchesCommit(Path repositoryDirectory, String commitId) throws IOException
```

### Description
Resolves the repository HEAD and the supplied commit (through `LvcGitTreeReader.resolveCommit`, which accepts abbreviated ids) and reports whether they identify the same object. It returns `false` without resolving `commitId` when HEAD has no commit; otherwise a blank or unknown commit id propagates as `IOException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | LVC repository working-tree directory; must not be null. |
| `commitId` | `String` | Commit id to compare with HEAD; resolved with `^{commit}` and abbreviation support. |

### Returns
`boolean`  -  `true` when HEAD resolves and equals the given commit.

---

## reattachHeadToBranchIfAtTip

### Signature
```java
public static boolean reattachHeadToBranchIfAtTip(Path repositoryDirectory, String branchName) throws GitAPIException, IOException
```

### Description
If the current (possibly detached) HEAD commit is exactly the tip of the named branch, checks that branch out again so HEAD becomes symbolic and records it as the LVC history branch. Returns whether the re-attachment happened. When either id cannot be resolved or the ids differ, it returns `false` and leaves the repository untouched.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | LVC repository working-tree directory; must not be null. |
| `branchName` | `String` | Local branch to re-attach HEAD to; normalized before use. |

### Returns
`boolean`  -  `true` when HEAD was re-attached, `false` when it was not at the branch tip.

---

## headPointerName

### Signature
```java
public static String headPointerName(Path repositoryDirectory) throws IOException
```

### Description
Returns the short name of the local branch HEAD points at (for example `main`). When HEAD is not a local branch, it returns the first eight characters of the HEAD commit id, or the literal `"unknown"` when HEAD does not resolve; this is the value the GUI shows as the current HEAD pointer.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | LVC repository working-tree directory; must not be null. |

### Returns
`String`  -  short branch name, shortened commit id, or `"unknown"`.

---

## isDetachedHead

### Signature
```java
public static boolean isDetachedHead(Path repositoryDirectory) throws IOException
```

### Description
Reports whether `Repository.getFullBranch()` is not a `refs/heads/` ref, which means HEAD is detached or cannot be read. Callers use it to block commit, merge and branch rewrite actions that require a symbolic branch.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | LVC repository working-tree directory; must not be null. |

### Returns
`boolean`  -  `true` when HEAD is not on a local branch.

---

## preferredCheckoutBranchName

### Signature
```java
public static String preferredCheckoutBranchName(Path repositoryDirectory) throws IOException
```

### Description
Returns the short name of the branch selected by `LvcGitBranchMetadata.historyBranchRef`, which falls back from the current branch to the configured `lvc.historyBranch`, then `refs/heads/main`, then the first local ref. If none of those yields a local branch, it throws `IOException("LVC repository has no local branch to checkout")`. Used to seed the GUI's checkout-branch selector.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | LVC repository working-tree directory; must not be null. |

### Returns
`String`  -  short name of the preferred local branch.

---

## listLocalBranches

### Signature
```java
public static List<String> listLocalBranches(Path repositoryDirectory) throws IOException
```

### Description
Collects the short names of all refs under `refs/heads/`, adds the checked-out branch, skips duplicates, and sorts case-insensitively with a natural-order tie-break. The result is an immutable snapshot, and a repository with no branches yields an empty list.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | LVC repository working-tree directory; must not be null. |

### Returns
`List<String>`  -  immutable, sorted list of local branch short names.

---

## validateNewBranchName (Path)

### Signature
```java
public static String validateNewBranchName(Path repositoryDirectory, String branchName) throws IOException
```

### Description
Opens the repository and applies the same validation used by `createAndCheckoutBranch` and `renameBranch`, returning the normalized short name without changing anything. Rejections use `IllegalArgumentException` with a specific message: `HEAD`, a `refs/`-prefixed name, whitespace, an invalid ref name, or a name that already exists.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | LVC repository working-tree directory; must not be null. |
| `branchName` | `String` | Candidate branch name to validate; must not be null. |

### Returns
`String`  -  the normalized name that would be used for the new branch.

---

## hasUncommittedChanges

### Signature
```java
public static boolean hasUncommittedChanges(Path repositoryDirectory) throws GitAPIException, IOException
```

### Description
Runs `git status` and returns `true` if any added, changed, conflicting, missing, modified or removed path is reported. Untracked and ignored files are deliberately not counted, so this is a tracked-change dirty check rather than a "working tree differs from HEAD" check.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | LVC repository working-tree directory; must not be null. |

### Returns
`boolean`  -  `true` when tracked staged, unstaged or conflicting changes exist.

---

## resetWorkingTreeToHead

### Signature
```java
public static void resetWorkingTreeToHead(Path repositoryDirectory) throws GitAPIException, IOException
```

### Description
Performs a `git reset --hard` to HEAD, discarding staged and unstaged changes to tracked files. Untracked files are not removed, so a file previously unknown to Git survives the reset.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | LVC repository working-tree directory; must not be null. |

### Returns
`void`

---

## checkoutBranchAndResetToCommit

### Signature
```java
public static void checkoutBranchAndResetToCommit(Path repositoryDirectory, String branchName, String commitId) throws GitAPIException, IOException
```

### Description
Checks the branch out and then hard-resets it to `commitId`, which moves the branch ref and the working tree to that commit; the branch is recorded as the LVC history branch afterwards. This is the branch-rewriting path (for example rollback recovery), not a detached checkout. Blank commit ids are rejected before the repository is opened.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | LVC repository working-tree directory; must not be null. |
| `branchName` | `String` | Local branch to check out and move; normalized before use. |
| `commitId` | `String` | Target commit id (full or abbreviated); must not be null or blank. |

### Returns
`void`

---

## resolveHeadCommitId

### Signature
```java
static ObjectId resolveHeadCommitId(Repository repository) throws IOException
```

### Description
Resolves `HEAD^{commit}` and falls back to a plain `HEAD` resolution, returning `null` when the repository is unborn (no commit yet). Package-private helper also called by `LvcGitUndoOps`; the caller owns the repository handle.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Open JGit repository whose HEAD is resolved; must not be null. |

### Returns
`ObjectId`  -  the HEAD commit id, or `null` when HEAD does not resolve to a commit.

---

## normalizeLocalBranchName

### Signature
```java
static String normalizeLocalBranchName(String branchName)
```

### Description
Trims the name, strips a leading `refs/heads/`, and rejects a blank result with `IllegalArgumentException("Branch name must not be blank")`. Character-level ref validity is not checked here; that is `validateNewBranchName`'s job for new names. Every branch entry point normalizes first so that abbreviated and fully qualified inputs behave identically.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `branchName` | `String` | Branch name or `refs/heads/` ref name; must not be null. |

### Returns
`String`  -  the trimmed short branch name.

---

## currentBranch

### Signature
```java
static String currentBranch(Repository repository) throws IOException
```

### Description
Returns the full ref name (`refs/heads/<branch>`) of the checked-out branch. When HEAD is detached or unresolvable it throws `IOException("LVC repository is not on a local branch")`, which lets undo and remote operations refuse to run without a real branch.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Open JGit repository to inspect; must not be null. |

### Returns
`String`  -  full ref name of the current local branch.

---

## validateNewBranchName (Repository)

### Signature
```java
private static String validateNewBranchName(Repository repository, String branchName) throws IOException
```

### Description
Implements new-branch validation on an already-open repository. In order, it rejects a name equal to `HEAD` ignoring case, any trimmed input still starting with `refs/`, names containing whitespace, refs that `Repository.isValidRefName` rejects, and names that collide with an existing local ref including case-only collisions; it returns the normalized name on success.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Open repository whose local refs are checked; must not be null. |
| `branchName` | `String` | Candidate name; must not be null and is trimmed before validation. |

### Returns
`String`  -  the normalized short name accepted for the new branch.

---

## addLocalBranchName

### Signature
```java
private static void addLocalBranchName(List<String> branches, @Nullable String fullRef)
```

### Description
Adds the short form of a `refs/heads/` ref to the accumulator list. Null refs, refs outside `refs/heads/`, blank suffixes and names already present are ignored, which keeps the current-branch addition in `listLocalBranches` duplicate-free.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `branches` | `List<String>` | Mutable accumulator to append to. |
| `fullRef` | `String` | Nullable full ref name to convert; ignored when null or not a local branch. |

### Returns
`void`

---

## localBranchExistsIgnoringCase

### Signature
```java
private static boolean localBranchExistsIgnoringCase(Repository repository, String branchName) throws IOException
```

### Description
Scans every ref under `refs/heads/` and compares the short names to `branchName` with `String.equalsIgnoreCase`. It backs the case-only collision check in `validateNewBranchName`, which keeps branch creation safe on case-insensitive filesystems.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Open repository whose local refs are scanned; must not be null. |
| `branchName` | `String` | Short branch name to match case-insensitively. |

### Returns
`boolean`  -  `true` when a local branch with the same name ignoring case exists.

---

## See Also

- **Software Detailed Design:** [LvcGitBranchOps_SDD.md](./LvcGitBranchOps_SDD.md)
