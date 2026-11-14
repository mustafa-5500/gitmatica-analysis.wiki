# LvcWorldAccess

> **Software Detailed Documentation:** [LvcWorldAccess_SDD.md](./LvcWorldAccess_SDD.md)  
> **Source File:** [LvcWorldAccess.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/world/LvcWorldAccess.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcWorldAccess (Constructor)](#lvcworldaccess-constructor)
- [resolveSemanticCaptureWorld](#resolvesemanticcaptureworld)
- [resolveSemanticRestoreWorld](#resolvesemanticrestoreworld)
- [runOnSemanticCaptureWorld](#runonsemanticcaptureworld)
- [unwrapSemanticCaptureException](#unwrapsemanticcaptureexception)
- [See Also](#see-also)


## Usage

`LvcWorldAccess` decides which `Level` semantic LVC work may read or write, and it moves that work onto the integrated server thread when needed. GUI workflows such as `LvcCheckoutWorkflow` and `LvcVersionWorkflow` and the semantic operations in [`LvcSemanticProjectOperations`](../semantic/LvcSemanticProjectOperations.md) call `resolveSemanticCaptureWorld` or `resolveSemanticRestoreWorld` before committing, scanning, checking out, clearing, or merging a site. The class is a stateless utility holder: every member is static and the private constructor prevents instantiation. Callers must pass a non-null `Level`, and write callers must accept that `resolveSemanticRestoreWorld` fails with [`LvcUserActionException`](../LvcUserActionException.md) when no authoritative world exists. The nested functional interface `SemanticWorldAction<T>` carries the work handed to `runOnSemanticCaptureWorld`.

---

## Decomposition Diagram

Function-level call decomposition for `LvcWorldAccess.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/world/LvcWorldAccess.java
skinparam packageStyle rectangle

rectangle "LvcWorldAccess.java" <<FileLevel>> as file_LvcWorldAccess {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcWorldAccess {
    component "LvcWorldAccess.java::<b>LvcWorldAccess()</b>" <<FunctionLevel>> as m_1
    component "LvcWorldAccess.java::<b>resolveSemanticCaptureWorld()</b>" <<FunctionLevel>> as m_2
    component "LvcWorldAccess.java::<b>resolveSemanticRestoreWorld()</b>" <<FunctionLevel>> as m_3
    component "LvcWorldAccess.java::<b>runOnSemanticCaptureWorld()</b>" <<FunctionLevel>> as m_4
    component "LvcWorldAccess.java::<b>unwrapSemanticCaptureException()</b>" <<FunctionLevel>> as m_5
  }
}

cloud "LvcUserActionException()" as ext_2
cloud "getInstance()" as ext_1
cloud "run()" as ext_3

m_2 --> ext_1
m_3 --> ext_1
m_3 --> ext_2
m_4 --> ext_3
m_4 <--> m_5
@enduml
```

PlantUML sources: [light theme](LvcWorldAccess_decomposition_light.puml) · [dark theme](LvcWorldAccess_decomposition_dark.puml)

---

## LvcWorldAccess (Constructor)

### Signature
```java
private LvcWorldAccess()
```

### Description
Private no-op constructor that keeps this constants-free utility class non-instantiable.

### Parameters
None.

### Returns
`LvcWorldAccess` instance.

---

## resolveSemanticCaptureWorld

### Signature
```java
public static Level resolveSemanticCaptureWorld(Level currentWorld)
```

### Description
Returns the integrated server's `ServerLevel` for `currentWorld`'s dimension when the client has a singleplayer server, so capture reads block entities and entities from the authoritative level. When there is no singleplayer server, the server handle is null, or the server has no level for that dimension, the method returns `currentWorld` unchanged. It only reads the client's server fields, loads no chunks, and declares no checked exceptions.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `currentWorld` | `Level` | Client or server level whose dimension selects the capture level; non-null. |

### Returns
`Level`  -  the dimension's `ServerLevel` in singleplayer, otherwise `currentWorld`.

---

## resolveSemanticRestoreWorld

### Signature
```java
public static Level resolveSemanticRestoreWorld(Level currentWorld) throws IOException
```

### Description
Resolves the level that semantic restore operations may modify. A `currentWorld` that already is a `ServerLevel` is returned as-is, so server-thread callers pass straight through; otherwise the method requires a running integrated server and looks up its level for `currentWorld.dimension()`. Every failure condition  -  no singleplayer server, a null server handle, or a dimension missing from the server  -  throws [`LvcUserActionException`](../LvcUserActionException.md) with `Reason.NO_AUTHORITATIVE_WORLD` and a specific message; the declared `IOException` is that exception's superclass.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `currentWorld` | `Level` | Level to write through; supplies the dimension and acts as the `ServerLevel` fast path. Non-null. |

### Returns
`Level`  -  a `ServerLevel` for the current dimension; a client level is never returned on success.

---

## runOnSemanticCaptureWorld

### Signature
```java
public static <T> T runOnSemanticCaptureWorld(Level captureWorld, SemanticWorldAction<T> action) throws Exception
```

### Description
Runs `action` against a level that is safe to read or mutate. When `captureWorld` is a `ServerLevel` and the calling thread is not the server thread, the action is submitted with `MinecraftServer.submit` and the caller blocks on the resulting future; in every other case (a non-server level, or already on the server thread) the action runs inline. Failures of the submitted task are re-raised through `unwrapSemanticCaptureException`, and an `InterruptedException` while waiting restores the interrupt flag and becomes an `IOException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `captureWorld` | `Level` | Level whose server thread should execute the action; typically the result of `resolveSemanticCaptureWorld`. Non-null. |
| `action` | `SemanticWorldAction<T>` | Work to execute; receives the `ServerLevel` after a thread hop and `captureWorld` otherwise. Non-null; its `run` may throw. |

### Returns
`<T> T`  -  the value returned by `action.run`, or the failure propagated as declared by `throws Exception`.

---

## unwrapSemanticCaptureException

### Signature
```java
private static Exception unwrapSemanticCaptureException(Throwable throwable)
```

### Description
Normalizes a failed server task for rethrow. It unwraps one `CompletionException` layer, rethrows `RuntimeException` and `Error` unchanged, returns any other `Exception` for the caller to throw, and wraps a `Throwable` that is neither in a new `IOException` with the message `"Server-authoritative LVC capture failed"`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `throwable` | `Throwable` | Failure cause taken from `ExecutionException.getCause()`. |

### Returns
`Exception`  -  the checked exception to propagate; the `RuntimeException` and `Error` paths throw instead of returning.

---

## See Also

- **Software Detailed Design:** [LvcWorldAccess_SDD.md](./LvcWorldAccess_SDD.md)
