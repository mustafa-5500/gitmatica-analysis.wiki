# LvcTaskCallbacks

> **Software Detailed Documentation:** [LvcTaskCallbacks_SDD.md](./LvcTaskCallbacks_SDD.md)  
> **Source File:** [LvcTaskCallbacks.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcTaskCallbacks.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcTaskCallbacks (Constructor)](#lvctaskcallbacks-constructor)
- [of](#of)
- [See Also](#see-also)


## Usage

`LvcTaskCallbacks` bundles the three terminal outcomes of a Gitmatica task: success with a typed result, failure with the `Exception` that ended the task, and abort when the task stopped without either. GUI workflows build a set with `LvcTaskCallbacks.of(...)` at the moment they construct a task and pass it to the task engine, which stores it in `LvcTaskBase` and delivers one of the three callbacks when the task stops. All three handlers are mandatory -- the compact constructor rejects `null` -- so a call site that does not care about an outcome still passes a no-op or a logging lambda. `LvcTaskBase` invokes the callbacks on the client thread through `Minecraft.getInstance().execute` and suppresses them if the world epoch changed since the task was created.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTaskCallbacks.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcTaskCallbacks.java
skinparam packageStyle rectangle

rectangle "LvcTaskCallbacks.java" <<FileLevel>> as file_LvcTaskCallbacks {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTaskCallbacks {
    component "LvcTaskCallbacks.java::<b>of()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcTaskCallbacks_decomposition_light.puml) · [dark theme](LvcTaskCallbacks_decomposition_dark.puml)

---

## Fields

- `success` (`Consumer<T>`)  -  Receives the task's result value when the task completes successfully; the record component behind the `success()` accessor. Non-null.
- `failure` (`Consumer<Exception>`)  -  Receives the exception recorded by `LvcTaskBase.fail(Exception)`; behind the `failure()` accessor. Non-null, and never called for an `Error` or for a plain abort.
- `aborted` (`Runnable`)  -  Runs when the task is stopped while neither a result nor a failure was recorded, for example after the world-unload fence removed it; behind the `aborted()` accessor. Non-null.

---

## LvcTaskCallbacks (Constructor)

### Signature
```java
public LvcTaskCallbacks(Consumer<T> success, Consumer<Exception> failure, Runnable aborted)
```

### Description
Compact canonical constructor. It null-checks each handler with `Objects.requireNonNull` in component order, using the messages `"success"`, `"failure"`, and `"aborted"`, so a missing handler fails immediately with a `NullPointerException` naming the component. The field assignments are the implicit ones that follow the compact body; no handler is wrapped, copied, or invoked here.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `success` | `Consumer<T>` | Handler for a successful result of type `T`; must be non-null. |
| `failure` | `Consumer<Exception>` | Handler for the task's recorded exception; must be non-null. |
| `aborted` | `Runnable` | Handler for a stop without success or failure; must be non-null. |

### Returns
`LvcTaskCallbacks` instance.

---

## of

### Signature
```java
public static <T> LvcTaskCallbacks<T> of(Consumer<T> success, Consumer<Exception> failure, Runnable aborted)
```

### Description
Convenience factory that returns `new LvcTaskCallbacks<>(success, failure, aborted)`. It exists so call sites can write `LvcTaskCallbacks.of(...)` and let the compiler infer `T` from the task constructor's parameter type. Validation is exactly the compact constructor's, so `null` arguments throw the same `NullPointerException`s.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `success` | `Consumer<T>` | Handler for a successful result of type `T`; must be non-null. |
| `failure` | `Consumer<Exception>` | Handler for the recorded exception; must be non-null. |
| `aborted` | `Runnable` | Handler for an abort; must be non-null. |

### Returns
A new `LvcTaskCallbacks<T>` holding the three handlers.

---

## See Also

- **Software Detailed Design:** [LvcTaskCallbacks_SDD.md](./LvcTaskCallbacks_SDD.md)
