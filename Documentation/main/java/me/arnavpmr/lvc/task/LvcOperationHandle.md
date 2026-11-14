# LvcOperationHandle

> **Software Detailed Documentation:** [LvcOperationHandle_SDD.md](./LvcOperationHandle_SDD.md)  
> **Source File:** [LvcOperationHandle.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcOperationHandle.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcOperationHandle (Constructor)](#lvcoperationhandle-constructor)
- [See Also](#see-also)


## Usage

`LvcOperationHandle` is the identity token for one in-flight LVC operation. `LvcTaskRegistry.tryAcquire` and `LvcTaskRegistry.tryAcquireBackground` create it with a fresh `UUID`, the operation name, and the repository directory, and return it to the GUI workflow, which passes the same instance to the task constructor; task engines then use it for tagged diagnostics and for `LvcOperationJournal.stagingDirectory`. The registry identifies operations by `id()` alone, so callers must hand back the instance they received (or at least its exact id) to `LvcTaskRegistry.release`; a structurally equal copy built from a differently spelled path is not the same operation to the registry. Construction checks only nullness -- the record neither normalizes the path nor verifies that the directory exists or is an LVC repository.

---

## Decomposition Diagram

Function-level call decomposition for `LvcOperationHandle.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcOperationHandle.java
skinparam packageStyle rectangle

rectangle "LvcOperationHandle.java" <<FileLevel>> as file_LvcOperationHandle {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcOperationHandle {
    component "LvcOperationHandle.java::<b>LvcOperationHandle()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcOperationHandle_decomposition_light.puml) · [dark theme](LvcOperationHandle_decomposition_dark.puml)

---

## Fields

- `id` (`UUID`)  -  Unique operation id, generated with `UUID.randomUUID()` when the handle is acquired; behind the `id()` accessor. The registry matches handles on this value, and `LvcOperationJournal.stagingDirectory` uses its string form as the last path segment.
- `name` (`String`)  -  Human-readable operation label such as `"LVC Checkout"` or `"LVC Load Overlay"`; behind the `name()` accessor. Non-null but not validated for blankness, and displayed to users after `LvcTaskRegistry` strips a leading `"LVC "`.
- `repositoryDirectory` (`Path`)  -  Repository working tree the operation is bound to; behind the `repositoryDirectory()` accessor. Non-null; the registry supplies an absolute, normalized path, but the record itself accepts any path and does not resolve it.

---

## LvcOperationHandle (Constructor)

### Signature
```java
public LvcOperationHandle(UUID id, String name, Path repositoryDirectory)
```

### Description
Compact canonical constructor. It runs `Objects.requireNonNull` for `id`, `name`, and `repositoryDirectory` in that order, with the same strings as messages, and then lets the implicit record assignments store the components. There is no UUID generation, trimming, path normalization, or existence check here; those belong to `LvcTaskRegistry`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `id` | `UUID` | Unique token for the operation; must be non-null. |
| `name` | `String` | Operation label used in diagnostics and user messages; must be non-null. |
| `repositoryDirectory` | `Path` | Working tree the operation targets; must be non-null. |

### Returns
`LvcOperationHandle` instance.

---

## See Also

- **Software Detailed Design:** [LvcOperationHandle_SDD.md](./LvcOperationHandle_SDD.md)
