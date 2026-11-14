# LvcMergeConflictException

> **Software Detailed Documentation:** [LvcMergeConflictException_SDD.md](./LvcMergeConflictException_SDD.md)  
> **Source File:** [LvcMergeConflictException.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcMergeConflictException.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcMergeConflictException (Constructor)](#lvcmergeconflictexception-constructor)
- [LvcMergeConflictException (Constructor, Reason)](#lvcmergeconflictexception-constructor-reason)
- [reason](#reason)
- [Reason (Enum)](#reason-enum)
- [See Also](#see-also)


## Usage

`LvcMergeConflictException` reports a branch merge that cannot complete without a user decision. `LvcBranchMergeOps` raises it with `NO_MERGE_BASE` when the two tips share no ancestor, and `LvcSemanticMergeEngine` raises the manifest, site, chunk, shape, and payload variants when both branches changed the same thing and no `LvcBranchMergeConflictResolution` was supplied; passing a resolution into the merge retries the same operation and answers each conflict with `BASE`, `INCOMING`, or `YOURS` instead of throwing. Extending `IOException` lets it travel through the merge engine's existing `throws IOException` signatures and keeps merge code free of a parallel exception hierarchy. `LvcMergeWorkflow` distinguishes it by type - it opens the merge-conflict dialog rather than reporting a generic failure - while integration tests assert `reason()` to prove which conflict path fired, so the category matters for diagnosis even though the GUI does not branch on it.

---

## Decomposition Diagram

Function-level call decomposition for `LvcMergeConflictException.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcMergeConflictException.java
skinparam packageStyle rectangle

rectangle "LvcMergeConflictException.java" <<FileLevel>> as file_LvcMergeConflictException {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcMergeConflictException {
    component "LvcMergeConflictException.java::<b>LvcMergeConflictException()</b>" <<FunctionLevel>> as m_1
    component "LvcMergeConflictException.java::<b>reason()</b>" <<FunctionLevel>> as m_2
  }
}

@enduml
```

PlantUML sources: [light theme](LvcMergeConflictException_decomposition_light.puml) · [dark theme](LvcMergeConflictException_decomposition_dark.puml)

---

## Fields

- `reason` (`Reason`) - Conflict category assigned once by the constructor; `UNKNOWN` for message-only construction, and no null check is applied, so `reason()` can return `null` if the two-argument constructor is given one.

---

## LvcMergeConflictException (Constructor)

### Signature
```java
public LvcMergeConflictException(String message)
```

### Description
Delegates to `this(Reason.UNKNOWN, message)`, so a throw site that supplies only a message records no specific category. The message is passed unchanged to `IOException` and may be `null`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `message` | `String` | Developer-facing description of the conflict, such as the site id or chunk key involved; may be `null`. |

### Returns
`LvcMergeConflictException` instance.

---

## LvcMergeConflictException (Constructor, Reason)

### Signature
```java
public LvcMergeConflictException(Reason reason, String message)
```

### Description
Calls `super(message)` and then stores the category in the final `reason` field. No null guard is applied to `reason`, so a `null` argument is stored as-is and later returned by `reason()`; every in-tree throw site supplies a constant.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `reason` | `Reason` | Conflict category reported to callers and diagnostics; expected non-null but not enforced. |
| `message` | `String` | Developer-facing description naming the specific site, chunk key, or mask index. |

### Returns
`LvcMergeConflictException` instance.

---

## reason

### Signature
```java
public Reason reason()
```

### Description
Returns the category supplied at construction. The field is final and set once, so repeated calls always return the same constant; the value distinguishes which merge decision point threw, which is what `LvcMergeIntegrationTest` asserts.

### Parameters
None.

### Returns
`Reason` - the conflict category, or `null` only if a `null` was passed to the two-argument constructor.

---

## Reason (Enum)

### Signature
```java
public enum Reason
```

### Description
Nested enum of the merge decisions that require a resolution. Each constant is a plain marker - the enum declares no constructor, fields, or methods - and `LvcSemanticMergeEngine` passes it to the throw site together with a message. When a `LvcBranchMergeConflictResolution` is supplied, the same code paths choose a side instead of throwing, so a constant is observed only in the unresolved case.

| Constant | Meaning |
|----------|---------|
| `UNKNOWN` | No specific category; used by the message-only constructor. |
| `NO_MERGE_BASE` | The two branch tips have no common ancestor, so a three-way merge has no base commit. |
| `MANIFEST_METADATA` | Both branches changed the manifest and the three encoded manifests differ, so no side can supply `format`, `name`, and `content`. |
| `SITE_ADD` | A site absent from the base exists on both branches with different hash references. |
| `SITE_DELETE` | A site present in the base is missing on one branch and still present on the other. |
| `CHUNK_ADD` | A chunk absent from the base exists on both branches with different tracked content. |
| `CHUNK_DELETE` | A chunk present in the base was deleted on one branch and changed on the other. |
| `CHUNK_SHAPE` | The three versions of a chunk disagree on size or tracked mask, so block indices cannot be matched. |
| `BLOCK_PAYLOAD` | The same tracked block index holds different states or payloads on both branches, both differing from the base. |

### Parameters
None.

### Returns
`Reason` - the enum type; one constant per recognized conflict category.

---

## See Also

- **Software Detailed Design:** [LvcMergeConflictException_SDD.md](./LvcMergeConflictException_SDD.md)
