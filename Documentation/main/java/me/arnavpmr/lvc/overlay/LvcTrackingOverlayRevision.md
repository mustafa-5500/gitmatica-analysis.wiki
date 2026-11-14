# LvcTrackingOverlayRevision

> **Software Detailed Documentation:** [LvcTrackingOverlayRevision_SDD.md](./LvcTrackingOverlayRevision_SDD.md)  
> **Source File:** [LvcTrackingOverlayRevision.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayRevision.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcTrackingOverlayRevision (Constructor)](#lvctrackingoverlayrevision-constructor)
- [serializedName](#serializedname)
- [See Also](#see-also)


## Usage

`LvcTrackingOverlayRevision` names the two commit snapshots Gitmatica can render as a tracking overlay: the commit at `HEAD` (`CURRENT`) and that commit's first parent (`PARENT`), the pair the change viewer toggles between. [`LvcTrackingOverlayRevisionResolver`](./LvcTrackingOverlayRevisionResolver.md) turns a value into concrete commit ids, while `LvcTrackingOverlayService` persists `serializedName()` in the overlay descriptor and compares `PARENT.serializedName()` against the stored `revision` to decide whether a tracked placement is showing the parent. The enum is public, but `serializedName()` is package-private and there is no lookup from a raw string, so code outside `me.arnavpmr.lvc.overlay` selects revisions only through the two constants and observes the stored token indirectly via service behavior and the GUI.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTrackingOverlayRevision.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayRevision.java
skinparam packageStyle rectangle

rectangle "LvcTrackingOverlayRevision.java" <<FileLevel>> as file_LvcTrackingOverlayRevision {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTrackingOverlayRevision {
    component "LvcTrackingOverlayRevision.java::<b>serializedName()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcTrackingOverlayRevision_decomposition_light.puml) · [dark theme](LvcTrackingOverlayRevision_decomposition_dark.puml)

---

## Fields

- `CURRENT` (`LvcTrackingOverlayRevision`)  -  The commit at `HEAD`; serialized as `"current"`. This is the default overlay revision when no descriptor marks the placement as a parent overlay.
- `PARENT` (`LvcTrackingOverlayRevision`)  -  The first parent of `HEAD`; serialized as `"parent"`. When `HEAD` is a root commit the parent does not exist, so resolution produces an air schematic instead of a commit.
- `serializedName` (`String`)  -  The persisted token supplied by the constant constructor; exactly `"current"` or `"parent"`, final and never null. It is the on-disk contract for the descriptor's `revision` field.

---

## LvcTrackingOverlayRevision (Constructor)

### Signature
```java
LvcTrackingOverlayRevision(String serializedName)
```

### Description
Enum constructor, invoked once per constant during class initialization with the constant's serialized token. It stores the argument in `serializedName`; there is no validation, normalization, or duplicate check.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `serializedName` | `String` | Persisted token for the constant, `"current"` or `"parent"`. |

### Returns
`LvcTrackingOverlayRevision` instance.

---

## serializedName

### Signature
```java
String serializedName()
```

### Description
Returns this constant's persisted token. `LvcTrackingOverlayService` uses it when constructing overlay descriptors and when comparing a descriptor's `revision` against `"parent"` to classify a placement, so the exact string is a storage contract rather than a display label.

### Parameters
None.

### Returns
`String`  -  `"current"` for `CURRENT`, `"parent"` for `PARENT`; never null.

---

## See Also

- **Software Detailed Design:** [LvcTrackingOverlayRevision_SDD.md](./LvcTrackingOverlayRevision_SDD.md)
