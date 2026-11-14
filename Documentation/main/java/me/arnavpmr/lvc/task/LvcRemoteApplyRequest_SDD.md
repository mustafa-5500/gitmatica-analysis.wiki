# LvcRemoteApplyRequest — Software Detailed Design

> **API Documentation:** [LvcRemoteApplyRequest.md](./LvcRemoteApplyRequest.md)  
> **Source File:** [LvcRemoteApplyRequest.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcRemoteApplyRequest.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `mode()`](#4-mode)
- [5. `targetCommitId()`](#5-targetcommitid)
- [6. `targetBranchName()`](#6-targetbranchname)
- [7. `sourceBranchName()`](#7-sourcebranchname)
- [8. `mergePreviousHead()`](#8-mergeprevioushead)
- [9. `furnaceXpCleanupCandidates()`](#9-furnacexpcleanupcandidates)
- [10. `CheckoutCommit` (record)](#10-checkoutcommit-record)
- [11. `CheckoutCommit()` (constructor)](#11-checkoutcommit-constructor)
- [12. `mode()` (CheckoutCommit)](#12-mode-checkoutcommit)
- [13. `CheckoutBranch` (record)](#13-checkoutbranch-record)
- [14. `CheckoutBranch()` (constructor)](#14-checkoutbranch-constructor)
- [15. `mode()` (CheckoutBranch)](#15-mode-checkoutbranch)
- [16. `Discard` (record)](#16-discard-record)
- [17. `Discard()` (constructor)](#17-discard-constructor)
- [18. `mode()` (Discard)](#18-mode-discard)
- [19. `Clear` (record)](#19-clear-record)
- [20. `mode()` (Clear)](#20-mode-clear)
- [21. `DeleteVersion` (record)](#21-deleteversion-record)
- [22. `DeleteVersion()` (constructor)](#22-deleteversion-constructor)
- [23. `mode()` (DeleteVersion)](#23-mode-deleteversion)
- [24. `Merge` (record)](#24-merge-record)
- [25. `Merge()` (constructor)](#25-merge-constructor)
- [26. `mode()` (Merge)](#26-mode-merge)
- [27. `copyNullable()`](#27-copynullable)
- [28. `requireText()`](#28-requiretext)
- [29. `normalize()`](#29-normalize)


## Usage

`LvcRemoteApplyRequest` is created by the GUI workflows that start a remote apply — `LvcCheckoutWorkflow`, `LvcAreaWorkflow` (clear and discard), `LvcMergeWorkflow`, `LvcVersionDeleteWorkflow` and `LvcProjectRecoveryWorkflow` — through the static factories on `LvcRemoteServerApplyTask`. It is immutable, fully validated at construction, and consumed only by that one task, which reads `mode()` for its display name, journal operation and journal phase and then pulls the optional fields it needs. There is no lifecycle: a request either exists as a valid description of one operation or construction failed.

---

## 1. Overview

The sealed hierarchy replaces what would otherwise be a bag of nullable arguments on `LvcRemoteServerApplyTask`. Each operation kind is a record that carries exactly the data that kind needs, and the `mode()` method maps it onto the task's `Mode` enum, which owns the display name, the `LvcOperationJournal.Operation` and the journal phase string. The task therefore never has to answer "is this a checkout or a merge?" from null checks; it asks `mode()` once and switches on the enum.

The optional fields exist so one interface can serve all modes without unchecked casts. `targetCommitId()`, `targetBranchName()`, `sourceBranchName()`, `mergePreviousHead()` and `furnaceXpCleanupCandidates()` are `default` methods returning `null`, and the records that own a component silently override the default with the record accessor of the same name — for example `CheckoutCommit.targetCommitId()` is the generated accessor, not a hand-written method. Only `mode()` is written out in every record. Normalisation is centralized in three private static helpers: `normalize` trims and collapses blank to `null`, `requireText` additionally rejects the result, and `copyNullable` makes the optional candidate list immutable. The resulting invariant is that every string component reaching the task is either a trimmed, meaningful value or `null`.

Nested types:
- `CheckoutCommit` — commit checkout with no branch named, plus optional furnace cleanup candidates.
- `CheckoutBranch` — commit checkout that also checks out a branch, plus optional furnace cleanup candidates.
- `Discard` — discard uncommitted changes; commit optional.
- `Clear` — clear the tracked site to air; no components.
- `DeleteVersion` — reset a branch to a commit to drop a version.
- `Merge` — apply a merged commit, with optional branch/head bookkeeping.

---

## Decomposition Diagram

Function-level call decomposition for `LvcRemoteApplyRequest.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcRemoteApplyRequest.java
skinparam packageStyle rectangle

rectangle "LvcRemoteApplyRequest.java" <<FileLevel>> as file_LvcRemoteApplyRequest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcRemoteApplyRequest {
    component "LvcRemoteApplyRequest.java::<b>copyNullable()</b>" <<FunctionLevel>> as m_1
    component "LvcRemoteApplyRequest.java::<b>furnaceXpCleanupCandidates()</b>" <<FunctionLevel>> as m_2
    component "LvcRemoteApplyRequest.java::<b>mergePreviousHead()</b>" <<FunctionLevel>> as m_3
    component "LvcRemoteApplyRequest.java::<b>mode()</b>" <<FunctionLevel>> as m_4
    component "LvcRemoteApplyRequest.java::<b>normalize()</b>" <<FunctionLevel>> as m_5
    component "LvcRemoteApplyRequest.java::<b>requireText()</b>" <<FunctionLevel>> as m_6
    component "LvcRemoteApplyRequest.java::<b>sourceBranchName()</b>" <<FunctionLevel>> as m_7
    component "LvcRemoteApplyRequest.java::<b>targetBranchName()</b>" <<FunctionLevel>> as m_8
    component "LvcRemoteApplyRequest.java::<b>targetCommitId()</b>" <<FunctionLevel>> as m_9
  }
}

m_6 <--> m_5
@enduml
```

PlantUML sources: [light theme](LvcRemoteApplyRequest_decomposition_light.puml) · [dark theme](LvcRemoteApplyRequest_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import java.util.List;
import java.util.Objects;
import javax.annotation.Nullable;
import net.minecraft.core.BlockPos;
```

- `java.util.List`  -  the optional furnace-candidate list type.
- `java.util.Objects`  -  `requireNonNull` inside `requireText`.
- `javax.annotation.Nullable`  -  documents which components and defaults may be absent.
- `net.minecraft.core.BlockPos`  -  positions in the furnace cleanup candidates.

`LvcRemoteServerApplyTask` is referenced by simple name because it is in the same package; the request type deliberately imports no Git, storage or world class, so it can be constructed on any thread before the task is scheduled.

---

## 3. Class Declaration

```java
sealed interface LvcRemoteApplyRequest
        permits LvcRemoteApplyRequest.CheckoutCommit, LvcRemoteApplyRequest.CheckoutBranch,
                LvcRemoteApplyRequest.Discard, LvcRemoteApplyRequest.Clear,
                LvcRemoteApplyRequest.DeleteVersion, LvcRemoteApplyRequest.Merge
{
```

A package-private `sealed` interface with an explicit `permits` list of exactly the six nested records. Sealing is what makes `mode()` exhaustive by construction: no outside class can implement the interface with an unknown mode, so `LvcRemoteServerApplyTask` can rely on the six `Mode` constants covering every request. The interface has no state, no constructor and no `Instance Fields` section.

---

## 4. `mode()`

```java
LvcRemoteServerApplyTask.Mode mode();
```

The single abstract member and the only member the task calls unconditionally. Each record returns its constant: `CHECKOUT`, `CHECKOUT_BRANCH`, `DISCARD`, `CLEAR`, `DELETE_VERSION` or `MERGE`. Because `Mode` carries `displayName`, `journalOperation` and `journalPhase`, selecting the mode selects the task name shown on the HUD, the journal operation written before world mutation and the phase string recorded in the journal and refresh marker.

---

## 5. `targetCommitId()`

```java
@Nullable
default String targetCommitId()
```

Default returning `null`; overridden implicitly by the `targetCommitId` component of `CheckoutCommit`, `CheckoutBranch`, `DeleteVersion` and `Merge`, and by `Discard`'s component, which may itself be `null`. `LvcRemoteServerApplyTask.resolveTargetCommit` substitutes HEAD when the value is `null`, so a `Discard` without an id restores the world from HEAD while a `Discard` with an id restores that commit's content.

---

## 6. `targetBranchName()`

```java
@Nullable
default String targetBranchName()
```

Default returning `null`; present on `CheckoutBranch` (required), `DeleteVersion` (required) and `Merge` (optional). The task uses it to decide between a detached checkout and `LvcGitBranchOps.checkoutBranchToWorkingTree`, to reset a branch for `DELETE_VERSION`, and to write `previousBranch`/merge journal data. A `null` value keeps the branch untouched.

---

## 7. `sourceBranchName()`

```java
@Nullable
default String sourceBranchName()
```

Default returning `null`; only `Merge` carries it. It is consumed when writing the merge journal entry, which records both sides of the merge so an interrupted operation can be recognised after a restart.

---

## 8. `mergePreviousHead()`

```java
@Nullable
default String mergePreviousHead()
```

Default returning `null`; only `Merge` carries it. The value is the commit the target branch pointed at before the merge and is passed to `LvcOperationJournal.write` as the merge's previous head so recovery can undo the merge.

---

## 9. `furnaceXpCleanupCandidates()`

```java
@Nullable
default List<BlockPos> furnaceXpCleanupCandidates()
```

Default returning `null`; carried by `CheckoutCommit` and `CheckoutBranch` only. `LvcRemoteServerApplyTask` resolves the active cleanup set through `activeFurnaceXpCleanupCandidates()`, which returns the sparse planner's `furnaceXpCleanupCandidates()` whenever a sparse target schematic is being built and only otherwise falls back to this component. Because the two checkout variants always build a sparse schematic (`shouldBuildSparseTargetSchematic()` is true for every mode except `CLEAR`, which carries no component), the request's own list is currently shadowed by the planner's; it remains part of the preflight contract, while `cleanupPlan` is built only when neither source exists. The null-versus-empty distinction is preserved regardless: `null` means "no preflight data", an empty list means "preflight found nothing".

---

## 10. `CheckoutCommit` (record)

```java
record CheckoutCommit(String targetCommitId,
                      @Nullable List<BlockPos> furnaceXpCleanupCandidates) implements LvcRemoteApplyRequest
```

Record for a commit checkout that names no branch. It is created by `LvcRemoteServerApplyTask.checkout(...)` whenever the branch name is null or blank, and it is used by the checkout and recovery workflows. Its `mode()` is `CHECKOUT`, whose journal phase is `checkout`.

---

## 11. `CheckoutCommit()` (constructor)

```java
public CheckoutCommit
```

Compact canonical constructor. `targetCommitId` goes through `requireText(..., "targetCommitId")`, which trims and rejects blank input with `NullPointerException`, and the candidate list goes through `copyNullable`, giving `null` or an immutable copy. No existence check of the commit is performed here; resolving the id against the repository is the task's job.

---

## 12. `mode()` (CheckoutCommit)

```java
public LvcRemoteServerApplyTask.Mode mode()
```

Returns `LvcRemoteServerApplyTask.Mode.CHECKOUT`. The explicit override is needed because a record cannot inherit an implementation of an abstract interface method; the other optional accessors need no override, as the generated component accessors satisfy the matching defaults.

---

## 13. `CheckoutBranch` (record)

```java
record CheckoutBranch(String targetCommitId, String targetBranchName,
                      @Nullable List<BlockPos> furnaceXpCleanupCandidates) implements LvcRemoteApplyRequest
```

Record for a branch-attached checkout: the world is restored to `targetCommitId` and the branch is then checked out by name with `LvcGitBranchOps.checkoutBranchToWorkingTree`. It is selected by `LvcRemoteServerApplyTask.checkout(...)` when a branch name is given, and it is the only mode that combines a required branch with preflight cleanup candidates.

---

## 14. `CheckoutBranch()` (constructor)

```java
public CheckoutBranch
```

Compact canonical constructor. Both text components pass through `requireText` — labels `targetCommitId` and `targetBranchName` — so a blank branch fails at construction instead of silently degrading to a detached checkout. The candidate list is copied with `copyNullable`.

---

## 15. `mode()` (CheckoutBranch)

```java
public LvcRemoteServerApplyTask.Mode mode()
```

Returns `LvcRemoteServerApplyTask.Mode.CHECKOUT_BRANCH`, which differs from `CHECKOUT` only in its display name (`LVC Checkout Branch`); both share `LvcOperationJournal.Operation.CHECKOUT` and the `checkout` journal phase.

---

## 16. `Discard` (record)

```java
record Discard(@Nullable String targetCommitId) implements LvcRemoteApplyRequest
```

Record for discarding uncommitted changes. It is produced by `LvcRemoteServerApplyTask.discard` and used by the area workflow: the task restores the world from the resolved commit and calls `LvcGitBranchOps.resetWorkingTreeToHead`, a hard reset of the working tree to HEAD. Because the id is optional, a missing id makes the world restore read HEAD; the mode is `DISCARD` with journal phase `discard`.

---

## 17. `Discard()` (constructor)

```java
public Discard
```

Compact canonical constructor that only calls `normalize`, so null, empty and whitespace-only ids all become `null` and everything else is trimmed. This is the one request whose text component is allowed to be absent.

---

## 18. `mode()` (Discard)

```java
public LvcRemoteServerApplyTask.Mode mode()
```

Returns `LvcRemoteServerApplyTask.Mode.DISCARD` (`LVC Discard Changes`, journal operation `DISCARD`, phase `discard`).

---

## 19. `Clear` (record)

```java
record Clear() implements LvcRemoteApplyRequest
```

Component-less record for clearing the tracked site to air, produced by `LvcRemoteServerApplyTask.clear` and used by the area workflow. Everything it needs is read from the repository manifest and the site placement, and `LvcRemoteServerApplyTask` treats `CLEAR` specially: it skips the sparse target build and reads the manifest directly.

---

## 20. `mode()` (Clear)

```java
public LvcRemoteServerApplyTask.Mode mode()
```

Returns `LvcRemoteServerApplyTask.Mode.CLEAR` (`LVC Clear Area`, journal operation `CLEAR`, phase `clear`). This is the only mode for which `shouldBuildSparseTargetSchematic()` is false.

---

## 21. `DeleteVersion` (record)

```java
record DeleteVersion(String targetCommitId, String targetBranchName) implements LvcRemoteApplyRequest
```

Record describing a version deletion as a branch reset. The delete workflow passes the parent commit of the version being removed together with the current branch, and `LvcRemoteServerApplyTask` turns that into `LvcGitBranchOps.checkoutBranchAndResetToCommit`, after which the removed commit is no longer reachable from the branch.

---

## 22. `DeleteVersion()` (constructor)

```java
public DeleteVersion
```

Compact canonical constructor applying `requireText` to both components, so neither the branch nor the commit can be absent or blank. Failing fast here matters because an interrupted reset is journalled with both values and recovery needs them.

---

## 23. `mode()` (DeleteVersion)

```java
public LvcRemoteServerApplyTask.Mode mode()
```

Returns `LvcRemoteServerApplyTask.Mode.DELETE_VERSION` (`LVC Delete Version`), which journals as `DELETE_VERSION` with the `restore` phase and writes the branch into the journal's target-branch field.

---

## 24. `Merge` (record)

```java
record Merge(String targetCommitId, @Nullable String targetBranchName,
             @Nullable String sourceBranchName,
             @Nullable String mergePreviousHead) implements LvcRemoteApplyRequest
```

Record for applying an already-merged commit to the world. The merged commit is mandatory because the world is replayed from it; the two branch names and the previous head are optional and exist only so the journal entry can name both sides of the merge and the point to return to. `LvcMergeWorkflow` and `LvcProjectRecoveryWorkflow` build it, and the mode is `MERGE` with journal phase `restore`.

---

## 25. `Merge()` (constructor)

```java
public Merge
```

Compact canonical constructor: `targetCommitId` is forced through `requireText`, while `targetBranchName`, `sourceBranchName` and `mergePreviousHead` pass through `normalize`, so blank bookkeeping strings become `null` and are omitted from the journal rather than written as empty values.

---

## 26. `mode()` (Merge)

```java
public LvcRemoteServerApplyTask.Mode mode()
```

Returns `LvcRemoteServerApplyTask.Mode.MERGE` (`LVC Merge Branch`, journal operation `MERGE`, phase `restore`).

---

## 27. `copyNullable()`

```java
@Nullable
private static List<BlockPos> copyNullable(@Nullable List<BlockPos> positions)
```

Shared helper for the two checkout records: returns `null` for `null` and `List.copyOf(positions)` otherwise. `List.copyOf` both freezes the list and rejects null elements, so a malformed preflight result fails at request construction instead of during cleanup command generation. Preserving `null` rather than substituting `List.of()` is what keeps "preflight not run" distinguishable from "preflight found nothing".

---

## 28. `requireText()`

```java
private static String requireText(String value, String label)
```

Expresses "required string" for the records: `Objects.requireNonNull(normalize(value), label)`. A blank value therefore fails with a `NullPointerException` carrying the component name, which is what the task factories rely on when they forward user-entered commit ids and branch names. It returns the trimmed value so no record has to trim again.

---

## 29. `normalize()`

```java
@Nullable
private static String normalize(@Nullable String value)
```

The single text-normalisation rule: `null` or `isBlank()` becomes `null`, anything else is `trim()`ed. It backs both `requireText` (for required fields) and the optional fields of `Discard` and `Merge`. Treating whitespace-only input as absent means a UI text box left with spaces cannot produce a branch name that Git would reject later.
