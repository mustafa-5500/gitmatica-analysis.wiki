# MixinEntityDataManager

> **Software Detailed Documentation:** [MixinEntityDataManager_SDD.md](./MixinEntityDataManager_SDD.md)  
> **Source File:** [MixinEntityDataManager.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/lifecycle/MixinEntityDataManager.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [gitmatica$clearBulkCaptureCache](#gitmaticaclearbulkcapturecache)
- [See Also](#see-also)


## Usage

`MixinEntityDataManager` clears Gitmatica's Servux capture cache whenever Litematica resets its entity data. `EntityDataManager.reset(boolean logout)` runs when the client tears down its per-connection Litematica data, and cached bulk replies are only valid for the connection that produced them. Mixin applies the class at class load; the hook injects at `TAIL`, so Litematica's own cleanup finishes before Gitmatica drops its parallel state.

---

## Decomposition Diagram

Function-level call decomposition for `MixinEntityDataManager.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/lifecycle/MixinEntityDataManager.java
skinparam packageStyle rectangle

rectangle "MixinEntityDataManager.java" <<FileLevel>> as file_MixinEntityDataManager {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinEntityDataManager {
    component "MixinEntityDataManager.java::<b>clearBulkCaptureCache()</b>" <<FunctionLevel>> as m_1
  }
}

cloud "clear()" as ext_1

m_1 --> ext_1
@enduml
```

PlantUML sources: [light theme](MixinEntityDataManager_decomposition_light.puml) · [dark theme](MixinEntityDataManager_decomposition_dark.puml)

---

## gitmatica$clearBulkCaptureCache

### Signature
```java
@Inject(method = "reset", at = @At("TAIL"))
private void gitmatica$clearBulkCaptureCache(boolean logout, CallbackInfo callbackInfo)
```

### Description
Injects at the tail of `EntityDataManager.reset(boolean)` and calls `LvcServuxBulkEntityCache.clear()`, which drops pending requests, recorded replies, and cached block-entity tags for every column. The `logout` flag is not inspected, so every reset clears the cache regardless of which teardown path triggered it. The handler neither reads the callback nor changes the reset's return path.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `logout` | `boolean` | Flag Litematica uses to distinguish a logout from other resets; not used by the handler. |
| `callbackInfo` | `CallbackInfo` | Injection callback; not inspected or cancelled. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [MixinEntityDataManager_SDD.md](./MixinEntityDataManager_SDD.md)
