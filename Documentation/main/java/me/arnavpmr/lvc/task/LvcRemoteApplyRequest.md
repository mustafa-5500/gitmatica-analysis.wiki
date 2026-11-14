# LvcRemoteApplyRequest

> **Software Detailed Documentation:** [LvcRemoteApplyRequest_SDD.md](./LvcRemoteApplyRequest_SDD.md)  
> **Source File:** [LvcRemoteApplyRequest.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcRemoteApplyRequest.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [mode](#mode)
- [targetCommitId](#targetcommitid)
- [targetBranchName](#targetbranchname)
- [sourceBranchName](#sourcebranchname)
- [mergePreviousHead](#mergeprevioushead)
- [furnaceXpCleanupCandidates](#furnacexpcleanupcandidates)
- [CheckoutCommit (record)](#checkoutcommit-record)
- [CheckoutCommit (Constructor)](#checkoutcommit-constructor)
- [mode (CheckoutCommit)](#mode-checkoutcommit)
- [CheckoutBranch (record)](#checkoutbranch-record)
- [CheckoutBranch (Constructor)](#checkoutbranch-constructor)
- [mode (CheckoutBranch)](#mode-checkoutbranch)
- [Discard (record)](#discard-record)
- [Discard (Constructor)](#discard-constructor)
- [mode (Discard)](#mode-discard)
- [Clear (record)](#clear-record)
- [mode (Clear)](#mode-clear)
- [DeleteVersion (record)](#deleteversion-record)
- [DeleteVersion (Constructor)](#deleteversion-constructor)
- [mode (DeleteVersion)](#mode-deleteversion)
- [Merge (record)](#merge-record)
- [Merge (Constructor)](#merge-constructor)
- [mode (Merge)](#mode-merge)
- [copyNullable](#copynullable)
- [requireText](#requiretext)
- [normalize](#normalize)
- [See Also](#see-also)


## Usage

`LvcRemoteApplyRequest` is the sealed command object a remote apply runs on: it names the operation, the commit and branch it targets, and the optional furnace cleanup list computed by a preflight scan. `LvcRemoteServerApplyTask`'s five static factories (`checkout`, `discard`, `clear`, `deleteVersion`, `merge`) build one of the six records, and the private constructor stores it; every later decision — which phase enum to use, which journal operation and phase to write, which branch to check out — goes through `mode()` and the optional accessors. Records reject blank required text at construction and trim optional text to `null`, so the task can treat "present" as "usable" without re-validating.

---

## Decomposition Diagram

Function-level call decomposition for `LvcRemoteApplyRequest.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## mode

### Signature
```java
LvcRemoteServerApplyTask.Mode mode();
```

### Description
The only abstract member: every permitted record returns the `LvcRemoteServerApplyTask.Mode` constant that corresponds to it. The mode carries the task display name, the `LvcOperationJournal.Operation` and the journal phase string, so the task never switches on the record type itself — it switches on `mode()`.

### Parameters
None.

### Returns
The `LvcRemoteServerApplyTask.Mode` for this request.

---

## targetCommitId

### Signature
```java
@Nullable
default String targetCommitId()
```

### Description
Commit the operation acts on. The default returns `null`; `CheckoutCommit`, `CheckoutBranch`, `DeleteVersion` and `Merge` override it with a required, trimmed record component, while `Discard` overrides it with a component that may itself be `null`. When a non-`CLEAR` request reports `null`, `LvcRemoteServerApplyTask.resolveTargetCommit` falls back to the current HEAD instead of pinning the id from the request.

### Parameters
None.

### Returns
Trimmed commit id, or `null` when the request does not pin one.

---

## targetBranchName

### Signature
```java
@Nullable
default String targetBranchName()
```

### Description
Branch the result should be left on, when the operation has one. Only `CheckoutBranch` and `DeleteVersion` require it; `Merge` treats it as optional and everything else inherits `null`. The task uses a non-null value to switch the checkout path from a detached commit to a branch checkout and to write the branch into the operation journal.

### Parameters
None.

### Returns
Trimmed branch name, or `null` when absent.

---

## sourceBranchName

### Signature
```java
@Nullable
default String sourceBranchName()
```

### Description
Branch merged into the target for `Merge` requests; every other record inherits `null`. It is written into the merge journal entry so an interrupted merge can be described after a restart.

### Parameters
None.

### Returns
Trimmed source branch name, or `null` when absent.

---

## mergePreviousHead

### Signature
```java
@Nullable
default String mergePreviousHead()
```

### Description
Commit the target branch pointed at before the merge, recorded by `Merge` and written into the merge journal entry together with both branch names. All other records inherit `null`.

### Parameters
None.

### Returns
Previous head commit id for a merge, otherwise `null`.

---

## furnaceXpCleanupCandidates

### Signature
```java
@Nullable
default List<BlockPos> furnaceXpCleanupCandidates()
```

### Description
Optional preflight result: the furnace positions whose stored experience should be cleared after the paste. A `null` list means "no preflight ran" and an empty list means "preflight found nothing to clean". `LvcRemoteServerApplyTask` resolves the active set through `activeFurnaceXpCleanupCandidates()`, which prefers `LvcRemoteSparseTargetPlanner.furnaceXpCleanupCandidates()` whenever a sparse target schematic is built; the two checkout variants — the only records that carry this component — always build one, so today this component is a fallback for the non-sparse path. The other records inherit `null`.

### Parameters
None.

### Returns
An immutable `List<BlockPos>`, or `null` when no preflight data was supplied.

---

## CheckoutCommit (record)

### Signature
```java
record CheckoutCommit(String targetCommitId,
                      @Nullable List<BlockPos> furnaceXpCleanupCandidates) implements LvcRemoteApplyRequest
```

### Description
Checkout of a single commit when the request names no branch. `LvcRemoteServerApplyTask` turns it into `LvcGitBranchOps.checkoutCommitToWorkingTree`, a plain checkout of the commit id, which leaves the repository on a detached HEAD; `CheckoutBranch` is the variant that checks out a branch instead. It is the record `LvcRemoteServerApplyTask.checkout` picks when `targetBranchName` is null or blank, and together with `CheckoutBranch` it is one of the two variants that can carry preflight furnace cleanup candidates.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `targetCommitId` | `String` | Commit to restore; required and non-blank after trimming. |
| `furnaceXpCleanupCandidates` | `List<BlockPos>` | Optional immutable copy of the preflight candidates, or `null`. |

### Returns
`CheckoutCommit` instance.

---

## CheckoutCommit (Constructor)

### Signature
```java
public CheckoutCommit
```

### Description
Compact canonical constructor that normalises `targetCommitId` through `requireText(..., "targetCommitId")` — rejecting null or blank ids with `NullPointerException("targetCommitId")` — and stores `copyNullable(furnaceXpCleanupCandidates)`, so a caller's list cannot be mutated afterwards.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `targetCommitId` | `String` | Commit id; trimmed, must not be blank. |
| `furnaceXpCleanupCandidates` | `List<BlockPos>` | Optional candidates; copied with `List.copyOf`. |

### Returns
`CheckoutCommit` instance.

---

## mode (CheckoutCommit)

### Signature
```java
public LvcRemoteServerApplyTask.Mode mode()
```

### Description
Returns `LvcRemoteServerApplyTask.Mode.CHECKOUT`, whose display name is `LVC Checkout`, journal operation is `CHECKOUT` and journal phase is `checkout`.

### Parameters
None.

### Returns
`LvcRemoteServerApplyTask.Mode.CHECKOUT`.

---

## CheckoutBranch (record)

### Signature
```java
record CheckoutBranch(String targetCommitId, String targetBranchName,
                      @Nullable List<BlockPos> furnaceXpCleanupCandidates) implements LvcRemoteApplyRequest
```

### Description
Checkout of a commit that also leaves a branch checked out at that commit. `LvcRemoteServerApplyTask.checkout` selects it when a branch name is supplied; the branch name is required here because the request would otherwise be indistinguishable from `CheckoutCommit`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `targetCommitId` | `String` | Commit to restore; required. |
| `targetBranchName` | `String` | Branch to check out at that commit; required. |
| `furnaceXpCleanupCandidates` | `List<BlockPos>` | Optional immutable copy of preflight candidates, or `null`. |

### Returns
`CheckoutBranch` instance.

---

## CheckoutBranch (Constructor)

### Signature
```java
public CheckoutBranch
```

### Description
Compact canonical constructor that validates both text components with `requireText` (labels `targetCommitId` and `targetBranchName`) and copies the optional candidate list. White-space-only input fails like null input, because `requireText` normalises before the null check.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `targetCommitId` | `String` | Commit id; trimmed, must not be blank. |
| `targetBranchName` | `String` | Branch name; trimmed, must not be blank. |
| `furnaceXpCleanupCandidates` | `List<BlockPos>` | Optional candidates; copied with `List.copyOf`. |

### Returns
`CheckoutBranch` instance.

---

## mode (CheckoutBranch)

### Signature
```java
public LvcRemoteServerApplyTask.Mode mode()
```

### Description
Returns `LvcRemoteServerApplyTask.Mode.CHECKOUT_BRANCH` (`LVC Checkout Branch`), which shares the `CHECKOUT` journal operation and `checkout` journal phase with `CHECKOUT`.

### Parameters
None.

### Returns
`LvcRemoteServerApplyTask.Mode.CHECKOUT_BRANCH`.

---

## Discard (record)

### Signature
```java
record Discard(@Nullable String targetCommitId) implements LvcRemoteApplyRequest
```

### Description
Discards uncommitted changes. The task restores the world from the resolved commit and then hard-resets the Git working tree to HEAD with `LvcGitBranchOps.resetWorkingTreeToHead`, which is why a supplied id selects what the world is restored to rather than what Git is reset to. The commit id is optional: when it normalises to `null`, `LvcRemoteServerApplyTask.resolveTargetCommit` resolves the target from the current HEAD.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `targetCommitId` | `String` | Optional commit id; blank input becomes `null`. |

### Returns
`Discard` instance.

---

## Discard (Constructor)

### Signature
```java
public Discard
```

### Description
Compact canonical constructor that only normalises the id — `normalize` maps null or blank to `null` and trims everything else — so this is the one record that accepts a missing commit id.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `targetCommitId` | `String` | Optional commit id; null or blank is accepted. |

### Returns
`Discard` instance.

---

## mode (Discard)

### Signature
```java
public LvcRemoteServerApplyTask.Mode mode()
```

### Description
Returns `LvcRemoteServerApplyTask.Mode.DISCARD`, whose display name is `LVC Discard Changes` and which journals as `DISCARD`/`discard`.

### Parameters
None.

### Returns
`LvcRemoteServerApplyTask.Mode.DISCARD`.

---

## Clear (record)

### Signature
```java
record Clear() implements LvcRemoteApplyRequest
```

### Description
Clears the tracked site to air. It is the only request with no components — everything it needs comes from the repository's manifest and the site placement — and it is the only mode for which `LvcRemoteServerApplyTask` skips the sparse-target build.

### Parameters
None.

### Returns
`Clear` instance.

---

## mode (Clear)

### Signature
```java
public LvcRemoteServerApplyTask.Mode mode()
```

### Description
Returns `LvcRemoteServerApplyTask.Mode.CLEAR` (`LVC Clear Area`, journal operation `CLEAR`, phase `clear`).

### Parameters
None.

### Returns
`LvcRemoteServerApplyTask.Mode.CLEAR`.

---

## DeleteVersion (record)

### Signature
```java
record DeleteVersion(String targetCommitId, String targetBranchName) implements LvcRemoteApplyRequest
```

### Description
Deletes a version by moving a branch back to the commit that preceded it: `LvcRemoteServerApplyTask` checks the branch out and resets it to `targetCommitId`, so the deleted version stops being reachable from that branch. Both components are mandatory — the branch to reset and the commit to keep — and the pair is written into the operation journal so an interrupted delete can be described after a restart.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `targetCommitId` | `String` | Commit the branch is reset to; required. |
| `targetBranchName` | `String` | Branch being reset; required. |

### Returns
`DeleteVersion` instance.

---

## DeleteVersion (Constructor)

### Signature
```java
public DeleteVersion
```

### Description
Compact canonical constructor that runs both components through `requireText`, rejecting null or blank values with `NullPointerException` labelled by component name.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `targetCommitId` | `String` | Commit id; trimmed, must not be blank. |
| `targetBranchName` | `String` | Branch name; trimmed, must not be blank. |

### Returns
`DeleteVersion` instance.

---

## mode (DeleteVersion)

### Signature
```java
public LvcRemoteServerApplyTask.Mode mode()
```

### Description
Returns `LvcRemoteServerApplyTask.Mode.DELETE_VERSION` (`LVC Delete Version`), which journals as `DELETE_VERSION` with the `restore` phase.

### Parameters
None.

### Returns
`LvcRemoteServerApplyTask.Mode.DELETE_VERSION`.

---

## Merge (record)

### Signature
```java
record Merge(String targetCommitId, @Nullable String targetBranchName,
             @Nullable String sourceBranchName,
             @Nullable String mergePreviousHead) implements LvcRemoteApplyRequest
```

### Description
Merge applied to the world. The target commit is mandatory — the merged result is already committed and is replayed from that commit — while the branch names and the previous head are optional bookkeeping written into the merge journal entry so `LvcProjectRecoveryWorkflow` can recognise an interrupted merge and roll the branch back to `mergePreviousHead`. The optional components live on the record rather than on `Mode` because the journal writer needs to name both sides of the merge.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `targetCommitId` | `String` | Merged commit to apply; required. |
| `targetBranchName` | `String` | Branch that received the merge, or `null`. |
| `sourceBranchName` | `String` | Branch that was merged in, or `null`. |
| `mergePreviousHead` | `String` | Commit the branch pointed at before the merge, or `null`. |

### Returns
`Merge` instance.

---

## Merge (Constructor)

### Signature
```java
public Merge
```

### Description
Compact canonical constructor: `targetCommitId` passes through `requireText`, the other three components through `normalize`, so blank optional strings collapse to `null` instead of being journalled as empty values.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `targetCommitId` | `String` | Commit id; trimmed, must not be blank. |
| `targetBranchName` | `String` | Optional branch name; blank becomes `null`. |
| `sourceBranchName` | `String` | Optional branch name; blank becomes `null`. |
| `mergePreviousHead` | `String` | Optional commit id; blank becomes `null`. |

### Returns
`Merge` instance.

---

## mode (Merge)

### Signature
```java
public LvcRemoteServerApplyTask.Mode mode()
```

### Description
Returns `LvcRemoteServerApplyTask.Mode.MERGE` (`LVC Merge Branch`), which journals as `MERGE` with the `restore` phase.

### Parameters
None.

### Returns
`LvcRemoteServerApplyTask.Mode.MERGE`.

---

## copyNullable

### Signature
```java
@Nullable
private static List<BlockPos> copyNullable(@Nullable List<BlockPos> positions)
```

### Description
Shared defensive copy for the two checkout variants: `null` stays `null`, anything else becomes `List.copyOf(positions)`, which is immutable and throws `NullPointerException` on a null element. It keeps the "no preflight data" (`null`) and "preflight found nothing" (empty list) cases distinguishable after construction.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `positions` | `List<BlockPos>` | Caller-owned list, or `null`. |

### Returns
An immutable copy, or `null`.

---

## requireText

### Signature
```java
private static String requireText(String value, String label)
```

### Description
Normalises then requires: `Objects.requireNonNull(normalize(value), label)`. A null or blank input therefore fails with a `NullPointerException` whose message is the component name, and whitespace around a real value is stripped rather than preserved into a Git ref.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `value` | `String` | Candidate text; may be null. |
| `label` | `String` | Component name used as the exception message. |

### Returns
The trimmed, non-blank value.

---

## normalize

### Signature
```java
@Nullable
private static String normalize(@Nullable String value)
```

### Description
Returns `null` for a null or `isBlank()` value and otherwise `value.trim()`. Blank means empty or whitespace-only, so a branch name of `"   "` is treated as absent rather than as a branch that cannot exist.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `value` | `String` | Candidate text; may be null. |

### Returns
The trimmed value, or `null` when absent.

---

## See Also

- **Software Detailed Design:** [LvcRemoteApplyRequest_SDD.md](./LvcRemoteApplyRequest_SDD.md)
