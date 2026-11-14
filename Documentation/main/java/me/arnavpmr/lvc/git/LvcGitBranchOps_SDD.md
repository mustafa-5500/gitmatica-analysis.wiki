# LvcGitBranchOps — Software Detailed Design

> **API Documentation:** [LvcGitBranchOps.md](./LvcGitBranchOps.md)  
> **Source File:** [LvcGitBranchOps.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcGitBranchOps.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `checkoutCommitToWorkingTree()`](#6-checkoutcommittoworkingtree)
- [7. `checkoutBranchToWorkingTree()`](#7-checkoutbranchtoworkingtree)
- [8. `createAndCheckoutBranch()`](#8-createandcheckoutbranch)
- [9. `deleteBranch()`](#9-deletebranch)
- [10. `renameBranch()`](#10-renamebranch)
- [11. `localBranchTipCommitId()`](#11-localbranchtipcommitid)
- [12. `headMatchesCommit()`](#12-headmatchescommit)
- [13. `reattachHeadToBranchIfAtTip()`](#13-reattachheadtobranchifattip)
- [14. `headPointerName()`](#14-headpointername)
- [15. `isDetachedHead()`](#15-isdetachedhead)
- [16. `preferredCheckoutBranchName()`](#16-preferredcheckoutbranchname)
- [17. `listLocalBranches()`](#17-listlocalbranches)
- [18. `validateNewBranchName()` (Path)](#18-validatenewbranchname-path)
- [19. `hasUncommittedChanges()`](#19-hasuncommittedchanges)
- [20. `resetWorkingTreeToHead()`](#20-resetworkingtreetohead)
- [21. `checkoutBranchAndResetToCommit()`](#21-checkoutbranchandresettocommit)
- [22. `resolveHeadCommitId()`](#22-resolveheadcommitid)
- [23. `normalizeLocalBranchName()`](#23-normalizelocalbranchname)
- [24. `currentBranch()`](#24-currentbranch)
- [25. `validateNewBranchName()` (Repository)](#25-validatenewbranchname-repository)
- [26. `addLocalBranchName()`](#26-addlocalbranchname)
- [27. `localBranchExistsIgnoringCase()`](#27-localbranchexistsignoringcase)


## Usage

Branch operations are invoked by `GuiLvcProjectController` GUI actions, `LvcCheckoutWorkflow`, `LvcProjectRecoveryWorkflow`, and the checkout, discard and remote-apply tasks whenever they need to move HEAD, create/rename/delete a branch, or reset the working tree. Every call opens its own JGit `Git` instance against the repository working tree and closes it in try-with-resources; nothing is cached between calls. The class runs on the client thread: callers execute it directly from GUI handlers and from Litematica `ITask.execute` steps driven by `TaskScheduler`, and they rely on the active-operation guard to keep repository mutations from overlapping.

---

## 1. Overview

`LvcGitBranchOps` owns the branch-level operations of a single LVC repository together with the LVC metadata that must move with them. Two collaborators frame the design: JGit's `Git`/`Repository` API performs the real ref and working-tree changes, and `LvcGitBranchMetadata` stores the LVC-specific pointers in `.git/config` (`lvc.historyBranch` and `lvcBranchStart.<branch>.commit`) that decide which branch's history is shown and where that branch's visible history stops. The class protects two invariants: every branch name that reaches JGit has been trimmed, stripped of `refs/heads/`, and validated, and every successful branch mutation that changes the checked-out branch or renames/deletes a branch updates the metadata in the same call so config cannot drift from the refs. It keeps no state, so read-only helpers (`headMatchesCommit`, `headPointerName`, `isDetachedHead`, `listLocalBranches`, `hasUncommittedChanges`) report the repository exactly as it is when the call opens it.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcGitBranchOps.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.git;
```

```java
import java.io.IOException;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;
import java.util.Objects;
import javax.annotation.Nullable;
import org.eclipse.jgit.api.Git;
import org.eclipse.jgit.api.ResetCommand;
import org.eclipse.jgit.api.Status;
import org.eclipse.jgit.api.errors.GitAPIException;
import org.eclipse.jgit.lib.Constants;
import org.eclipse.jgit.lib.ObjectId;
import org.eclipse.jgit.lib.Ref;
import org.eclipse.jgit.lib.Repository;
import org.eclipse.jgit.revwalk.RevWalk;
import me.arnavpmr.lvc.LvcDiagnostics;
```

- `java.io.IOException`, `java.nio.file.Path`  -  repository location and the checked I/O failure type every method declares.
- `java.util.ArrayList`, `Comparator`, `List`, `Objects`  -  branch accumulation, case-insensitive ordering with a natural-order tie-break, immutable result lists, and argument guards.
- `javax.annotation.Nullable`  -  documents the nullable `fullRef` accepted by `addLocalBranchName`.
- JGit API (`Git`, `ResetCommand`, `Status`, `GitAPIException`)  -  opening repositories, checkout/reset commands, working-tree status, and JGit operation failures.
- JGit repository model (`Constants`, `ObjectId`, `Ref`, `Repository`)  -  ref prefixes, commit ids, ref lookups, and repository config access.
- `RevWalk`  -  commit parsing used only by `headMatchesCommit`.
- `LvcDiagnostics`  -  debug logging around every mutating operation and the branch listing.

---

## 3. Class Declaration

```java
public final class LvcGitBranchOps
{
```

`final` with a private constructor marks a static utility: subclassing and instantiation are both closed off, which matches the all-static method set and the absence of instance state.

---

## 4. Instance Fields

```java
public static final String DEFAULT_BRANCH;
```

| Field | Type | Description |
|-------|------|-------------|
| `DEFAULT_BRANCH` | `String` | Initial/default branch name, `"main"`. Read by `LvcRepository` and `LvcSemanticRepository` when initializing a repository, by `LvcGitBranchMetadata` as the history fallback, and by the GUI as the initial selector value. |

---

## 5. Constructor

```java
private LvcGitBranchOps()
```

Empty private constructor that makes the utility class non-instantiable; it has no side effects.

---

## 6. `checkoutCommitToWorkingTree()`

```java
public static void checkoutCommitToWorkingTree(Path repositoryDirectory, String commitId) throws GitAPIException, IOException
```

Both arguments are null-checked, and a blank commit id is rejected with `IllegalArgumentException("Commit id must not be blank")` before any repository is opened. Inside the try-with-resources block it first calls `LvcGitBranchMetadata.rememberCurrentBranch`, while HEAD is still symbolic (so only a local branch is recorded), keeping the history-branch pointer on the branch the user is leaving. It then checks out `commitId.trim()`, which detaches HEAD and updates the tracked working-tree files to the commit's tree; untracked files are left alone. No metadata is written after the checkout because `getFullBranch()` would now report the commit id instead of a branch.

---

## 7. `checkoutBranchToWorkingTree()`

```java
public static void checkoutBranchToWorkingTree(Path repositoryDirectory, String branchName) throws GitAPIException, IOException
```

The name is normalized first (trim, strip `refs/heads/`, reject blank), then the method opens the repository and logs the intended checkout. JGit's `checkout().setName(...).call()` switches HEAD and rewrites the tracked working-tree files; only after it succeeds does `rememberCurrentBranch` persist the branch as `lvc.historyBranch`. If JGit rejects the checkout because the branch is missing or the working tree cannot be updated, the exception propagates and the metadata still describes the previous branch.

---

## 8. `createAndCheckoutBranch()`

```java
public static String createAndCheckoutBranch(Path repositoryDirectory, String branchName) throws GitAPIException, IOException
```

After normalizing and validating the requested name through the repository-aware overload, the method opens the repository and resolves HEAD. A `null` HEAD commit means the repository has no version yet, so it throws `IOException("Create the first version before creating a branch")`. Otherwise it runs a checkout with `setCreateBranch(true)`, `setName(...)` and `setStartPoint(Constants.HEAD)`, which creates and switches to the branch in one step. It then records the resolved HEAD as `lvcBranchStart.<branch>.commit` and the new full ref as the history branch, logs both the start commit and the completion, and returns the normalized name.

---

## 9. `deleteBranch()`

```java
public static String deleteBranch(Path repositoryDirectory, String branchName) throws GitAPIException, IOException
```

The method normalizes the name, opens the repository, and looks up the exact `refs/heads/<branch>` ref. A missing ref throws `IllegalArgumentException("Branch does not exist: ...")`, and a ref equal to `repository.getFullBranch()` throws `IllegalArgumentException("Cannot delete the checked-out branch: ...")`, so a branch cannot be made to vanish under HEAD. It then force-deletes the branch through JGit (`setForce(true)`), which means unmerged commits reachable only from that branch are discarded rather than rejected. Finally it clears the branch's `lvcBranchStart` config section, logs the deletion, and returns the normalized name.

---

## 10. `renameBranch()`

```java
public static String renameBranch(Path repositoryDirectory, String oldName, String newName) throws GitAPIException, IOException
```

Both names are normalized up front, and a rename onto the same normalized name fails immediately with `IllegalArgumentException("New branch name must be different")` without opening the repository. Inside the try-with-resources block the target name is validated first (including the existence and case-insensitive collision checks), then the old ref is looked up and rejected if missing, so a nonexistent source is reported only after the target has passed validation. JGit's `branchRename` receives the full old ref and the short new name; afterwards `LvcGitBranchMetadata.moveBranchMetadata` moves any branch-start commit to the new config section and rewrites `lvc.historyBranch` when it pointed at the old ref. The normalized new name is logged and returned.

---

## 11. `localBranchTipCommitId()`

```java
public static String localBranchTipCommitId(Path repositoryDirectory, String branchName) throws IOException
```

After normalization, the method opens the repository and requires an exact ref match under `refs/heads/`; a missing branch throws `IllegalArgumentException("Branch does not exist: ...")`. It then peels the ref with `resolve(fullBranch + "^{commit}")`, so the result is always the commit the branch points at; a `null` result is reported as `IOException("Branch has no commit: ...")`. The full commit id is logged together with the branch and returned.

---

## 12. `headMatchesCommit()`

```java
public static boolean headMatchesCommit(Path repositoryDirectory, String commitId) throws IOException
```

The method opens both a `Git` handle and a `RevWalk` in one try-with-resources block and resolves HEAD through `resolveHeadCommitId`. If HEAD has no commit it returns `false` immediately, without touching `commitId`, so a null id is tolerated in an empty repository. Otherwise it resolves the argument with [`LvcGitTreeReader.resolveCommit`](./LvcGitTreeReader.md), which trims the id, accepts abbreviations, and throws `IOException` for blank or unknown ids, and compares the two `ObjectId`s.

---

## 13. `reattachHeadToBranchIfAtTip()`

```java
public static boolean reattachHeadToBranchIfAtTip(Path repositoryDirectory, String branchName) throws GitAPIException, IOException
```

The branch name is normalized, then HEAD and the branch tip are resolved from the same open repository. If either is missing or the two ids differ, the method returns `false` without writing anything; this is the guard that makes the operation safe to call speculatively after a commit checkout. When they match, it checks the branch out (turning HEAD symbolic again) and records the full branch ref as the history branch. It returns `true` to tell the caller that HEAD was re-attached.

---

## 14. `headPointerName()`

```java
public static String headPointerName(Path repositoryDirectory) throws IOException
```

The method opens the repository and reads `getFullBranch()`, which is either a symbolic ref name or, for a detached HEAD, an object id. A `refs/heads/` value is shortened by stripping the prefix; otherwise HEAD is resolved to a commit and the first eight characters of its id are returned. If HEAD does not resolve at all the literal `"unknown"` is returned, so the GUI always has a display value.

---

## 15. `isDetachedHead()`

```java
public static boolean isDetachedHead(Path repositoryDirectory) throws IOException
```

A short read-only check: it opens the repository and returns whether `getFullBranch()` is `null` or not under `refs/heads/`. Commit and merge paths use it to refuse work that needs a symbolic branch, and the GUI stores the result to gate branch-dependent actions.

---

## 16. `preferredCheckoutBranchName()`

```java
public static String preferredCheckoutBranchName(Path repositoryDirectory) throws IOException
```

The method asks `LvcGitBranchMetadata.historyBranchRef` for the branch to prefer; that helper may itself persist a fallback choice into `lvc.historyBranch`, so this read can write config. If the returned ref is under `refs/heads/` the prefix is stripped and the short name is returned. Anything else (including the `HEAD` fallback used when the repository has no local branches) is reported as `IOException("LVC repository has no local branch to checkout")`.

---

## 17. `listLocalBranches()`

```java
public static List<String> listLocalBranches(Path repositoryDirectory) throws IOException
```

The method opens the repository and iterates `getRefDatabase().getRefsByPrefix(Constants.R_HEADS)`, passing each ref name through `addLocalBranchName` so only valid short names are kept. It also adds `repository.getFullBranch()` to cover the checked-out branch, which is harmless because the accumulator rejects duplicates. The list is sorted with `String.CASE_INSENSITIVE_ORDER` followed by natural order, logged with the branch count and HEAD, and returned through `List.copyOf`, making the result immutable.

---

## 18. `validateNewBranchName()` (Path)

```java
public static String validateNewBranchName(Path repositoryDirectory, String branchName) throws IOException
```

This is the public, path-based entry point used by the GUI to pre-validate a branch name before starting a create or rename flow. It opens the repository in try-with-resources and delegates to the repository-based overload unchanged. It performs no mutation, but it still pays the cost of opening the repository because existence and case-collision checks need the ref database.

---

## 19. `hasUncommittedChanges()`

```java
public static boolean hasUncommittedChanges(Path repositoryDirectory) throws GitAPIException, IOException
```

The method opens the repository and calls `git.status()`, then ORs six sets from the resulting `Status`: `added`, `changed`, `conflicting`, `missing`, `modified` and `removed`. Any non-empty set means tracked content differs between HEAD, the index and the working tree, which is the dirty state that blocks branch switches and restores. `untracked` and `ignored` are intentionally absent, so stray untracked files do not block an operation, and the status is a snapshot from the moment of the call.

---

## 20. `resetWorkingTreeToHead()`

```java
public static void resetWorkingTreeToHead(Path repositoryDirectory) throws GitAPIException, IOException
```

The method opens the repository and runs `git.reset()` with `ResetCommand.ResetType.HARD` and no explicit ref, which resets to HEAD. Both the index and the tracked working-tree files are restored to the HEAD tree, so staged and unstaged tracked changes are lost. It does not clean untracked files; those remain and can still be reported by external tools.

---

## 21. `checkoutBranchAndResetToCommit()`

```java
public static void checkoutBranchAndResetToCommit(Path repositoryDirectory, String branchName, String commitId) throws GitAPIException, IOException
```

Arguments are null-checked, a blank commit id is rejected with `IllegalArgumentException("Commit id must not be blank")`, and the branch name is normalized before the repository is opened. The method logs the target, checks the branch out, then performs a hard reset with `setRef(commitId.trim())`, which moves the checked-out branch ref and the working tree to that commit. It finishes by recording the still-checked-out branch as the history branch and logging completion, so a rollback that rewrites a branch also keeps history listings pointed at it.

---

## 22. `resolveHeadCommitId()`

```java
static ObjectId resolveHeadCommitId(Repository repository) throws IOException
```

The helper first resolves `HEAD^{commit}` so a symbolic ref still yields a commit. If that returns `null` it falls back to resolving plain `HEAD`, which succeeds only when HEAD already names an object. The result is `null` for an unborn repository, and callers treat that as "no version yet"; the method is package-private so `LvcGitUndoOps` can reuse it with its own repository handle.

---

## 23. `normalizeLocalBranchName()`

```java
static String normalizeLocalBranchName(String branchName)
```

The name is null-checked, trimmed, and stripped of a leading `refs/heads/`; an empty result throws `IllegalArgumentException("Branch name must not be blank")`. The helper deliberately does not validate ref syntax or reject reserved names, because it also runs on existing branch names that JGit already accepted. Every public entry point that takes a branch name calls it first, which makes abbreviated short names and fully qualified refs interchangeable at the API boundary.

---

## 24. `currentBranch()`

```java
static String currentBranch(Repository repository) throws IOException
```

The method reads `repository.getFullBranch()` and requires it to be under `refs/heads/`; a detached or unreadable HEAD throws `IOException("LVC repository is not on a local branch")`. It returns the full ref name, not the short name, because its callers (`LvcGitUndoOps` and `LvcGitRemoteOps`) need the ref for branch-tip updates and comparisons. Keeping the detached-state check here gives those operations one consistent failure message.

---

## 25. `validateNewBranchName()` (Repository)

```java
private static String validateNewBranchName(Repository repository, String branchName) throws IOException
```

The method null-checks the name, keeps the trimmed request, and normalizes it through `normalizeLocalBranchName`. It then applies checks in a deliberate order: `HEAD` ignoring case, a raw request still starting with `refs/` (so `refs/heads/x` is rejected rather than silently rewritten), any whitespace inside the normalized name, and `Repository.isValidRefName(Constants.R_HEADS + name)` for JGit's own ref rules. Finally it rejects names that already exist either exactly (`exactRef`) or only by case (`localBranchExistsIgnoringCase`), and returns the normalized name. Each failure uses `IllegalArgumentException` with a specific message describing the violated rule.

---

## 26. `addLocalBranchName()`

```java
private static void addLocalBranchName(List<String> branches, @Nullable String fullRef)
```

The private helper returns immediately for a null ref or a ref outside `refs/heads/`. It strips the prefix, discards blank suffixes, and appends only when the accumulator does not already contain the name. It mutates the caller's list directly, which is why it is only called from `listLocalBranches` with its local accumulator.

---

## 27. `localBranchExistsIgnoringCase()`

```java
private static boolean localBranchExistsIgnoringCase(Repository repository, String branchName) throws IOException
```

The method iterates every ref under `refs/heads/`, strips the prefix, and compares the short name to the candidate with `equalsIgnoreCase`. It backs the case-only collision rule in `validateNewBranchName`, which prevents creating `Feature` next to `feature` on filesystems where those refs would collide. It returns on the first match and `false` when no ref matches.
