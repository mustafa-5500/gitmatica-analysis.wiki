# LvcDiagnostics

> **Software Detailed Documentation:** [LvcDiagnostics_SDD.md](./LvcDiagnostics_SDD.md)  
> **Source File:** [LvcDiagnostics.java](../../../../../../../src/main/java/me/arnavpmr/lvc/LvcDiagnostics.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcDiagnostics (Constructor)](#lvcdiagnostics-constructor)
- [isDebugEnabled](#isdebugenabled)
- [debug (String)](#debug-string)
- [debug (LvcOperationHandle)](#debug-lvcoperationhandle)
- [info (String)](#info-string)
- [info (LvcOperationHandle)](#info-lvcoperationhandle)
- [warn](#warn)
- [error](#error)
- [operationAcquired](#operationacquired)
- [operationReleased](#operationreleased)
- [taskCreated](#taskcreated)
- [taskCompleted](#taskcompleted)
- [taskAborted](#taskaborted)
- [taskFailed](#taskfailed)
- [operationTag](#operationtag)
- [shortId](#shortid)
- [normalize](#normalize)
- [See Also](#see-also)


## Usage

`LvcDiagnostics` is the logging facade shared by Gitmatica's tasks, workflows, and storage code. Ordinary debug output is gated by the `DEBUG_LOGGING` config through `LvcConfigs.isDebugLoggingEnabled()` and written to the `gitmatica` log4j logger at INFO level with a `[DEBUG] ` prefix, while warnings, errors, and task failures are always emitted. Long-running task classes pass their `LvcOperationHandle` so every line carries the operation id, name, and repository directory, while GUI, config, and repository code use the handle-less overloads. The class is static-only, keeps no state, and may be called from the client thread or from asynchronous task threads, since it delegates all thread safety to log4j.

---

## Decomposition Diagram

Function-level call decomposition for `LvcDiagnostics.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/LvcDiagnostics.java
skinparam packageStyle rectangle

rectangle "LvcDiagnostics.java" <<FileLevel>> as file_LvcDiagnostics {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcDiagnostics {
    component "LvcDiagnostics.java::<b>LvcDiagnostics()</b>" <<FunctionLevel>> as m_1
    component "LvcDiagnostics.java::<b>debug()</b>" <<FunctionLevel>> as m_2
    component "LvcDiagnostics.java::<b>error()</b>" <<FunctionLevel>> as m_3
    component "LvcDiagnostics.java::<b>info()</b>" <<FunctionLevel>> as m_4
    component "LvcDiagnostics.java::<b>isDebugEnabled()</b>" <<FunctionLevel>> as m_5
    component "LvcDiagnostics.java::<b>normalize()</b>" <<FunctionLevel>> as m_6
    component "LvcDiagnostics.java::<b>operationAcquired()</b>" <<FunctionLevel>> as m_7
    component "LvcDiagnostics.java::<b>operationReleased()</b>" <<FunctionLevel>> as m_8
    component "LvcDiagnostics.java::<b>operationTag()</b>" <<FunctionLevel>> as m_9
    component "LvcDiagnostics.java::<b>shortId()</b>" <<FunctionLevel>> as m_10
    component "LvcDiagnostics.java::<b>taskAborted()</b>" <<FunctionLevel>> as m_11
    component "LvcDiagnostics.java::<b>taskCompleted()</b>" <<FunctionLevel>> as m_12
    component "LvcDiagnostics.java::<b>taskCreated()</b>" <<FunctionLevel>> as m_13
    component "LvcDiagnostics.java::<b>taskFailed()</b>" <<FunctionLevel>> as m_14
    component "LvcDiagnostics.java::<b>warn()</b>" <<FunctionLevel>> as m_15
  }
}

cloud "id()" as ext_2
cloud "isDebugLoggingEnabled()" as ext_1
cloud "repositoryDirectory()" as ext_3

m_2 <--> m_5
m_2 <--> m_9
m_2 --> m_4
m_3 --> m_3
m_4 <--> m_9
m_4 --> m_4
m_5 --> ext_1
m_6 <--> m_6
m_7 --> m_2
m_7 <--> m_9
m_8 --> m_2
m_8 <--> m_9
m_9 <--> m_10
m_9 --> ext_2
m_9 <--> m_6
m_9 --> ext_3
m_11 --> m_2
m_11 <--> m_9
m_12 --> m_2
m_12 <--> m_9
m_13 --> m_2
m_13 <--> m_9
m_14 --> m_3
m_14 <--> m_9
m_15 --> m_15
@enduml
```

PlantUML sources: [light theme](LvcDiagnostics_decomposition_light.puml) · [dark theme](LvcDiagnostics_decomposition_dark.puml)

---

## Fields

- `LOGGER` (`Logger`)  -  Log4j logger created with `LogManager.getLogger(LvcReference.MOD_ID)`, so it writes to the shared `"gitmatica"` logger; the field is the only state the class owns.

---

## LvcDiagnostics (Constructor)

### Signature
```java
private LvcDiagnostics()
```

### Description
Private no-op constructor that prevents the static logging facade from being instantiated.

### Parameters
None.

### Returns
`LvcDiagnostics` instance.

---

## isDebugEnabled

### Signature
```java
public static boolean isDebugEnabled()
```

### Description
Returns the cached debug flag from `LvcConfigs.isDebugLoggingEnabled()`. `LvcConfigs.init()` installs a value-change callback on the `DEBUG_LOGGING` option, so the answer reflects the current config value rather than a startup snapshot.

### Parameters
None.

### Returns
`boolean`  -  `true` while debug logging is enabled in the config.

---

## debug (String)

### Signature
```java
public static void debug(String message, Object... args)
```

### Description
Returns immediately when debug logging is disabled. Otherwise it logs `"[DEBUG] " + message` through `LOGGER.info`, with `args` handed to log4j for `{}` substitution; no operation tag is added.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `message` | `String` | Log4j format string; `{}` placeholders are filled from `args`. |
| `args` | `Object...` | Substitution arguments; the last argument is treated as a throwable by log4j only when it is one. |

### Returns
`void`

---

## debug (LvcOperationHandle)

### Signature
```java
public static void debug(LvcOperationHandle handle, String message, Object... args)
```

### Description
Returns immediately when debug logging is disabled. Otherwise it builds an arguments array one slot longer than `args`, stores `operationTag(handle)` in slot 0, copies the caller's arguments from index 1 with `System.arraycopy`, and logs `"[DEBUG] {} " + message` at INFO. The leading `{}` consumes the tag, so the caller's placeholders line up with `args` exactly as in the plain overload.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation whose tag prefixes the line; must be non-null (`operationTag` enforces it). |
| `message` | `String` | Log4j format string placed after the tag. |
| `args` | `Object...` | Substitution arguments for `message`, shifted by one slot internally. |

### Returns
`void`

---

## info (String)

### Signature
```java
public static void info(String message, Object... args)
```

### Description
Logs at INFO unconditionally; it is not gated by the debug config and adds no prefix or tag.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `message` | `String` | Log4j format string. |
| `args` | `Object...` | Substitution arguments. |

### Returns
`void`

---

## info (LvcOperationHandle)

### Signature
```java
public static void info(LvcOperationHandle handle, String message, Object... args)
```

### Description
Logs at INFO unconditionally with the operation tag prepended through a `{}` placeholder. Unlike the debug overloads it builds the tagged array even when debug logging is disabled, because the line itself is always emitted.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation whose tag prefixes the line; must be non-null. |
| `message` | `String` | Log4j format string placed after the tag. |
| `args` | `Object...` | Substitution arguments for `message`, shifted by one slot internally. |

### Returns
`void`

---

## warn

### Signature
```java
public static void warn(String message, Object... args)
```

### Description
Logs at WARN unconditionally through `LOGGER.warn`. Used, for example, by [`LvcGuiMessages`](./gui/LvcGuiMessages.md) to record a mapped task error together with its friendly key and raw exception summary.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `message` | `String` | Log4j format string. |
| `args` | `Object...` | Substitution arguments. |

### Returns
`void`

---

## error

### Signature
```java
public static void error(String message, Object... args)
```

### Description
Logs at ERROR unconditionally through `LOGGER.error`. It is not gated by the debug config and adds no operation tag.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `message` | `String` | Log4j format string. |
| `args` | `Object...` | Substitution arguments. |

### Returns
`void`

---

## operationAcquired

### Signature
```java
public static void operationAcquired(LvcOperationHandle handle)
```

### Description
Emits `operation acquired <tag>` through `debug(String, Object...)`, so it is silent unless debug logging is enabled. The tag is formatted by `operationTag(handle)` before the call.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation that was just acquired; must be non-null. |

### Returns
`void`

---

## operationReleased

### Signature
```java
public static void operationReleased(LvcOperationHandle handle)
```

### Description
Emits `operation released <tag>` through `debug(String, Object...)`; silent unless debug logging is enabled.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Operation that was released; must be non-null. |

### Returns
`void`

---

## taskCreated

### Signature
```java
public static void taskCreated(LvcOperationHandle handle, String taskName)
```

### Description
Emits `task created <tag> task=<taskName>` through `debug(String, Object...)`; silent unless debug logging is enabled.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Owning operation; must be non-null. |
| `taskName` | `String` | Display name of the scheduler task. |

### Returns
`void`

---

## taskCompleted

### Signature
```java
public static void taskCompleted(LvcOperationHandle handle, String taskName)
```

### Description
Emits `task completed <tag> task=<taskName>` through `debug(String, Object...)`; silent unless debug logging is enabled.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Owning operation; must be non-null. |
| `taskName` | `String` | Display name of the scheduler task. |

### Returns
`void`

---

## taskAborted

### Signature
```java
public static void taskAborted(LvcOperationHandle handle, String taskName)
```

### Description
Emits `task aborted <tag> task=<taskName>` through `debug(String, Object...)`; silent unless debug logging is enabled.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Owning operation; must be non-null. |
| `taskName` | `String` | Display name of the scheduler task. |

### Returns
`void`

---

## taskFailed

### Signature
```java
public static void taskFailed(LvcOperationHandle handle, String taskName, Exception failure)
```

### Description
Logs `task failed <tag> task=<taskName>` at ERROR through `LOGGER.error` regardless of the debug config, passing `failure` as the trailing throwable so log4j renders its stack trace. The two `{}` placeholders consume the tag and task name; the throwable is not substituted.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Owning operation; must be non-null. |
| `taskName` | `String` | Display name of the failed scheduler task. |
| `failure` | `Exception` | Failure to print with its stack trace. |

### Returns
`void`

---

## operationTag

### Signature
```java
public static String operationTag(LvcOperationHandle handle)
```

### Description
Formats the stable tag `op=<id8> name="<name>" repo="<absolute path>"`. The id is the first eight characters of the handle's `UUID`, the name is inserted verbatim between quotes, and the repository directory is made absolute and normalized. The method only transforms strings; it does not touch the filesystem.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Handle supplying `id()`, `name()`, and `repositoryDirectory()`; non-null (`Objects.requireNonNull`). |

### Returns
`String`  -  the formatted tag, e.g. `op=1a2b3c4d name="Save Version" repo="C:\...\project"`.

---

## shortId

### Signature
```java
private static String shortId(UUID id)
```

### Description
Returns `id.toString().substring(0, 8)`, the first eight hexadecimal characters of the UUID. There is no null check, so a null id fails with `NullPointerException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `id` | `UUID` | Operation id; assumed non-null by `operationTag`. |

### Returns
`String`  -  the first eight characters of the UUID's canonical text form.

---

## normalize

### Signature
```java
private static String normalize(Path path)
```

### Description
Returns `path.toAbsolutePath().normalize().toString()`. No filesystem access or existence check is performed, and a null path fails with `NullPointerException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `path` | `Path` | Repository directory; assumed non-null by `operationTag`. |

### Returns
`String`  -  the absolute, normalized path text.

---

## See Also

- **Software Detailed Design:** [LvcDiagnostics_SDD.md](./LvcDiagnostics_SDD.md)
