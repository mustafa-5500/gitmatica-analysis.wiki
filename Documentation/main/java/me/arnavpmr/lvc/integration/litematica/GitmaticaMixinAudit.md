# GitmaticaMixinAudit

> **Software Detailed Documentation:** [GitmaticaMixinAudit_SDD.md](./GitmaticaMixinAudit_SDD.md)  
> **Source File:** [GitmaticaMixinAudit.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaMixinAudit.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [GitmaticaMixinAudit (Constructor)](#gitmaticamixinaudit-constructor)
- [runIfRequested](#runifrequested)
- [See Also](#see-also)


## Usage

`GitmaticaMixinAudit` is a development-only startup check that forces every class targeted by a Gitmatica mixin to be loaded through the mod's class loader, so a Litematica or Minecraft update that removes or renames a target fails immediately with the offending class name instead of surfacing later as a mixin that silently does nothing. It is invoked exactly once from [`Gitmatica`](../../Gitmatica.md)`.onInitialize()` and is inert unless the JVM system property `gitmatica.auditMixins` is `true`; the Gradle property `-PgitmaticaAuditMixins` only adds that system property to the `client` run configuration. Normal players therefore pay no runtime cost and never see the audit, while a development run aborts with an `IllegalStateException` when a target is missing. The class is never instantiated.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaMixinAudit.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaMixinAudit.java
skinparam packageStyle rectangle

rectangle "GitmaticaMixinAudit.java" <<FileLevel>> as file_GitmaticaMixinAudit {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GitmaticaMixinAudit {
    component "GitmaticaMixinAudit.java::<b>GitmaticaMixinAudit()</b>" <<FunctionLevel>> as m_1
    component "GitmaticaMixinAudit.java::<b>runIfRequested()</b>" <<FunctionLevel>> as m_2
  }
}

cloud "info()" as ext_1

m_2 --> ext_1
@enduml
```

PlantUML sources: [light theme](GitmaticaMixinAudit_decomposition_light.puml) · [dark theme](GitmaticaMixinAudit_decomposition_dark.puml)

---

## Fields

- `TARGET_CLASSES` (`String[]`)  -  The 23 fully-qualified binary names of every class a Gitmatica mixin targets, in the order the audit loads them. The array is `private static final` but not immutable in content; it is only read by `runIfRequested`:
  - `fi.dy.masa.litematica.data.EntityDataManager`
  - `fi.dy.masa.litematica.event.KeyCallbacks$KeyCallbackHotkeys`
  - `fi.dy.masa.litematica.gui.GuiMainMenu`
  - `fi.dy.masa.litematica.gui.GuiSchematicSaveBase`
  - `fi.dy.masa.litematica.gui.widgets.WidgetSchematicEntry`
  - `fi.dy.masa.litematica.gui.widgets.WidgetSchematicPlacement`
  - `fi.dy.masa.litematica.gui.widgets.WidgetSchematicVerificationResult$BlockMismatchInfo`
  - `fi.dy.masa.litematica.network.ServuxLitematicaHandler`
  - `fi.dy.masa.litematica.render.OverlayRenderer`
  - `fi.dy.masa.litematica.render.schematic.ChunkRendererSchematicVbo`
  - `fi.dy.masa.litematica.render.schematic.WorldRendererSchematic`
  - `fi.dy.masa.litematica.scheduler.TaskScheduler`
  - `fi.dy.masa.litematica.schematic.placement.PlacementManagerDaemonHandler`
  - `fi.dy.masa.litematica.schematic.placement.PlacementManagerTask`
  - `fi.dy.masa.litematica.schematic.placement.PlacementManagerTaskRebuild`
  - `fi.dy.masa.litematica.schematic.verifier.SchematicVerifier`
  - `net.minecraft.client.gui.render.GuiRenderer`
  - `fi.dy.masa.malilib.render.InventoryOverlay`
  - `net.minecraft.client.gui.Gui`
  - `net.minecraft.client.gui.GuiGraphicsExtractor`
  - `net.minecraft.client.gui.screens.inventory.AbstractContainerScreen`
  - `net.minecraft.client.multiplayer.ClientPacketListener`
  - `net.minecraft.client.multiplayer.MultiPlayerGameMode`

  Nested classes are named with the `$` binary separator (`KeyCallbacks$KeyCallbackHotkeys`, `WidgetSchematicVerificationResult$BlockMismatchInfo`).

---

## GitmaticaMixinAudit (Constructor)

### Signature
```java
private GitmaticaMixinAudit()
```

### Description
Private no-op constructor that prevents instantiation of this static audit helper.

### Parameters
None.

### Returns
`GitmaticaMixinAudit` instance.

---

## runIfRequested

### Signature
```java
public static void runIfRequested()
```

### Description
Checks `Boolean.getBoolean("gitmatica.auditMixins")` and returns without doing anything when it is `false`, which is the normal path for players. When enabled, it obtains the defining class loader of `GitmaticaMixinAudit` and calls `Class.forName(targetClass, false, loader)` for each entry of `TARGET_CLASSES`, deliberately skipping static initialisation. The first `ClassNotFoundException` is rethrown as an `IllegalStateException` whose message is `"Gitmatica mixin audit could not load " + targetClass` with the original exception as cause, aborting mod startup; if every class loads, it logs `"Gitmatica mixin audit loaded {} target classes"` through `Gitmatica.LOGGER` with the array length. The check proves class presence and loadability only - it cannot detect a target whose methods were renamed, because methods are resolved when the mixin is applied, not by `Class.forName`.

### Parameters
None.

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [GitmaticaMixinAudit_SDD.md](./GitmaticaMixinAudit_SDD.md)
