# MixinBlockMismatchInfo

> **Software Detailed Documentation:** [MixinBlockMismatchInfo_SDD.md](./MixinBlockMismatchInfo_SDD.md)  
> **Source File:** [MixinBlockMismatchInfo.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/gui/widget/MixinBlockMismatchInfo.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [gitmatica$beforeHeader](#gitmaticabeforeheader)
- [gitmatica$afterHeader](#gitmaticaafterheader)
- [gitmatica$useChangeHeaders](#gitmaticausechangeheaders)
- [See Also](#see-also)


## Usage

`MixinBlockMismatchInfo` relabels the before/after column headers that Litematica's schematic verification result widget draws for a block mismatch. The two `@ModifyArg` hooks replace the translation keys of the first two `StringUtils.translate(String, Object[])` calls in `BlockMismatchInfo.render` with `gitmatica.gui.label.lvc_change_viewer.before` and `gitmatica.gui.label.lvc_change_viewer.after` whenever the selected placement is a Gitmatica tracking placement, so the verifier widget speaks the same "Before"/"After" vocabulary as the change viewer. Untracked placements keep Litematica's original labels.

---

## Decomposition Diagram

Function-level call decomposition for `MixinBlockMismatchInfo.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/gui/widget/MixinBlockMismatchInfo.java
skinparam packageStyle rectangle

rectangle "MixinBlockMismatchInfo.java" <<FileLevel>> as file_MixinBlockMismatchInfo {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinBlockMismatchInfo {
    component "MixinBlockMismatchInfo.java::<b>afterHeader()</b>" <<FunctionLevel>> as m_1
    component "MixinBlockMismatchInfo.java::<b>beforeHeader()</b>" <<FunctionLevel>> as m_2
    component "MixinBlockMismatchInfo.java::<b>useChangeHeaders()</b>" <<FunctionLevel>> as m_3
  }
}

cloud "isSemanticTrackingPlacement()" as ext_1

m_1 <--> m_3
m_2 <--> m_3
m_3 --> ext_1
@enduml
```

PlantUML sources: [light theme](MixinBlockMismatchInfo_decomposition_light.puml) · [dark theme](MixinBlockMismatchInfo_decomposition_dark.puml)

---

## gitmatica$beforeHeader

### Signature
```java
@ModifyArg(
        method = "render",
        at = @At(
                value = "INVOKE",
                target = "Lfi/dy/masa/malilib/util/StringUtils;translate(Ljava/lang/String;[Ljava/lang/Object;)Ljava/lang/String;",
                ordinal = 0),
        index = 0)
private String gitmatica$beforeHeader(String original)
```

### Description
Rewrites argument 0 of the first `StringUtils.translate(String, Object[])` call in `BlockMismatchInfo.render`. When `gitmatica$useChangeHeaders()` is true it returns `"gitmatica.gui.label.lvc_change_viewer.before"`; otherwise it returns the key the widget passed in, leaving Litematica's header untouched. The translate call's format arguments are not modified.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `original` | `String` | The translation key the widget originally supplied for the before column. |

### Returns
`String` — Gitmatica's before key for tracking placements, otherwise `original`.

---

## gitmatica$afterHeader

### Signature
```java
@ModifyArg(
        method = "render",
        at = @At(
                value = "INVOKE",
                target = "Lfi/dy/masa/malilib/util/StringUtils;translate(Ljava/lang/String;[Ljava/lang/Object;)Ljava/lang/String;",
                ordinal = 1),
        index = 0)
private String gitmatica$afterHeader(String original)
```

### Description
Rewrites argument 0 of the second `StringUtils.translate(String, Object[])` call in `BlockMismatchInfo.render`. When `gitmatica$useChangeHeaders()` is true it returns `"gitmatica.gui.label.lvc_change_viewer.after"`; otherwise it returns `original`. The `ordinal = 1` target is what distinguishes the after column from the before column.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `original` | `String` | The translation key the widget originally supplied for the after column. |

### Returns
`String` — Gitmatica's after key for tracking placements, otherwise `original`.

---

## gitmatica$useChangeHeaders

### Signature
```java
private boolean gitmatica$useChangeHeaders()
```

### Description
Resolves the selected placement from `DataManager.getSchematicPlacementManager().getSelectedSchematicPlacement()` and returns `LvcTrackingOverlayService.isSemanticTrackingPlacement(placement)`. That predicate is false for a null placement and for any schematic file that is not a generated tracking cache under the repository's `.git` directory, so only Gitmatica's own overlay placements get the change-viewer labels.

### Parameters
None.

### Returns
`boolean` — `true` when the selected placement is a Gitmatica semantic tracking placement.

---

## See Also

- **Software Detailed Design:** [MixinBlockMismatchInfo_SDD.md](./MixinBlockMismatchInfo_SDD.md)
