# LvcTaskEpoch

> **Software Detailed Documentation:** [LvcTaskEpoch_SDD.md](./LvcTaskEpoch_SDD.md)  
> **Source File:** [LvcTaskEpoch.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcTaskEpoch.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [capture](#capture)
- [isCurrent](#iscurrent)
- [guard](#guard)
- [See Also](#see-also)


## Usage

`LvcTaskEpoch` is a package-private generation token: it snapshots `LvcTaskRegistry`'s world epoch so a task can tell whether the world it was created for still exists. `LvcTaskBase` captures one in its constructor and consults it in `shouldRemove()` and in its deferred client-thread callback; `LvcAuthoritativeClientSyncTask` and `LvcSparseCommandPasteTask`, which extend Litematica task types directly, capture their own and use `guard(...)` to wrap completion listeners. The value is compared with `isCurrent()` at the moment a callback or refresh is about to run, and the epoch only changes when a world unload aborts active operations.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTaskEpoch.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcTaskEpoch.java
skinparam packageStyle rectangle

rectangle "LvcTaskEpoch.java" <<FileLevel>> as file_LvcTaskEpoch {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTaskEpoch {
    component "LvcTaskEpoch.java::<b>LvcTaskEpoch()</b>" <<FunctionLevel>> as m_1
    component "LvcTaskEpoch.java::<b>capture()</b>" <<FunctionLevel>> as m_2
    component "LvcTaskEpoch.java::<b>guard()</b>" <<FunctionLevel>> as m_3
    component "LvcTaskEpoch.java::<b>isCurrent()</b>" <<FunctionLevel>> as m_4
    component "LvcTaskEpoch.java::<b>onTaskAborted()</b>" <<FunctionLevel>> as m_5
    component "LvcTaskEpoch.java::<b>onTaskCompleted()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "ICompletionListener()" as ext_3
cloud "currentWorldEpoch()" as ext_1
cloud "isCurrentWorldEpoch()" as ext_2

m_1 <--> m_2
m_1 <--> m_1
m_1 --> ext_1
m_1 <--> m_4
m_1 --> ext_2
m_1 <--> m_3
m_1 --> ext_3
m_1 --> m_6
m_1 --> m_5
m_2 <--> m_1
m_2 --> ext_1
m_3 --> ext_3
m_3 --> m_6
m_3 <--> m_4
m_3 --> m_5
m_4 --> ext_2
m_5 <--> m_4
m_5 --> m_5
m_6 <--> m_4
m_6 --> m_6
@enduml
```

PlantUML sources: [light theme](LvcTaskEpoch_decomposition_light.puml) · [dark theme](LvcTaskEpoch_decomposition_dark.puml)

---

## Fields

- `value` (`long`)  -  Epoch counter read from `LvcTaskRegistry.currentWorldEpoch()` at capture time; compared against the registry's current value by `isCurrent()` and exposed by the implicit `value()` accessor.

---

## capture

### Signature
```java
static LvcTaskEpoch capture()
```

### Description
Reads `LvcTaskRegistry.currentWorldEpoch()` and wraps it in a new epoch. The read is synchronized inside the registry, so capture is safe from the tick thread, the client thread or a network callback.

### Parameters
None.

### Returns
`LvcTaskEpoch`  -  a token for the world generation that was current at the call.

---

## isCurrent

### Signature
```java
boolean isCurrent()
```

### Description
Delegates to `LvcTaskRegistry.isCurrentWorldEpoch(this.value)`, which compares the captured counter with the registry's live counter under the registry's lock. It returns `false` once a world unload has incremented the epoch, which is how stale tasks and stale callbacks are detected.

### Parameters
None.

### Returns
`boolean`  -  `true` while the captured epoch still matches the registry.

---

## guard

### Signature
```java
@Nullable
ICompletionListener guard(@Nullable ICompletionListener listener)
```

### Description
Returns `null` for a `null` listener, so `setCompletionListener(null)` stays a no-op instead of installing a wrapper. Otherwise it returns an anonymous `ICompletionListener` that forwards `onTaskCompleted` and `onTaskAborted` to the delegate only when `isCurrent()` is true at callback time; callbacks arriving after a world unload are dropped silently. The wrapper captures the epoch itself, so the decision is always made against the value captured by this instance.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `listener` | `ICompletionListener` | Delegate completion listener, typically passed through from a Litematica task; may be `null`. |

### Returns
`ICompletionListener`  -  the epoch-guarded wrapper, or `null` when the input was `null`.

---

## See Also

- **Software Detailed Design:** [LvcTaskEpoch_SDD.md](./LvcTaskEpoch_SDD.md)
