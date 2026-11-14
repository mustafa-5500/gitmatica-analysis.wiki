# MixinServuxLitematicaHandler

> **Software Detailed Documentation:** [MixinServuxLitematicaHandler_SDD.md](./MixinServuxLitematicaHandler_SDD.md)  
> **Source File:** [MixinServuxLitematicaHandler.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/mixin/network/MixinServuxLitematicaHandler.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [gitmatica$captureBulkReply](#gitmaticacapturebulkreply)
- [See Also](#see-also)


## Usage

`MixinServuxLitematicaHandler` captures the raw Servux bulk-entity replies that Litematica's `ServuxLitematicaHandler` receives, before Litematica processes them. Non-empty payloads are handed to [`LvcServuxBulkEntityCache`](../../capture/LvcServuxBulkEntityCache.md), which correlates them with the columns Gitmatica requested and republishes the block-entity and entity data to Gitmatica's capture reader. Mixin applies the class at class load; the hook injects at `HEAD`, so Gitmatica copies every reply that reaches the handler, including ones Litematica later rejects or ignores.

---

## Decomposition Diagram

Function-level call decomposition for `MixinServuxLitematicaHandler.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/mixin/network/MixinServuxLitematicaHandler.java
skinparam packageStyle rectangle

rectangle "MixinServuxLitematicaHandler.java" <<FileLevel>> as file_MixinServuxLitematicaHandler {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_MixinServuxLitematicaHandler {
    component "MixinServuxLitematicaHandler.java::<b>captureBulkReply()</b>" <<FunctionLevel>> as m_1
  }
}

cloud "recordBulkReply()" as ext_1

m_1 --> ext_1
@enduml
```

PlantUML sources: [light theme](MixinServuxLitematicaHandler_decomposition_light.puml) · [dark theme](MixinServuxLitematicaHandler_decomposition_dark.puml)

---

## gitmatica$captureBulkReply

### Signature
```java
@Inject(method = "handleBulkData", at = @At("HEAD"))
private void gitmatica$captureBulkReply(
        int transactionId,
        @Nullable CompoundTag data,
        CallbackInfo callbackInfo)
```

### Description
Injects at the head of `handleBulkData`, the private method through which Litematica's Servux handler receives a bulk-entity reply. A non-null, non-empty `data` tag is passed to `LvcServuxBulkEntityCache.recordBulkReply(data)`; the cache then ignores payloads whose `Task` is not `"BulkEntityReply"`, that lack `chunkX`/`chunkZ`, or whose column has no request pending. The `transactionId` parameter is not used, because Gitmatica keys replies by chunk coordinates. The empty/null guard is evaluated before the call, so a null payload is skipped without touching the cache.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `transactionId` | `int` | Servux transaction identifier; not used by the handler. |
| `data` | `CompoundTag` | Reply payload; may be `null`, and empty tags are ignored. |
| `callbackInfo` | `CallbackInfo` | Injection callback; not inspected or cancelled. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [MixinServuxLitematicaHandler_SDD.md](./MixinServuxLitematicaHandler_SDD.md)
