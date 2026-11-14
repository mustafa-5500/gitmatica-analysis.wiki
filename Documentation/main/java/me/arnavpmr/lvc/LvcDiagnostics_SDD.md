# LvcDiagnostics — Software Detailed Design

> **API Documentation:** [LvcDiagnostics.md](./LvcDiagnostics.md)  
> **Source File:** [LvcDiagnostics.java](../../../../../../../src/main/java/me/arnavpmr/lvc/LvcDiagnostics.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `isDebugEnabled()`](#6-isdebugenabled)
- [7. `debug()` (String)](#7-debug-string)
- [8. `debug()` (LvcOperationHandle)](#8-debug-lvcoperationhandle)
- [9. `info()` (String)](#9-info-string)
- [10. `info()` (LvcOperationHandle)](#10-info-lvcoperationhandle)
- [11. `warn()`](#11-warn)
- [12. `error()`](#12-error)
- [13. `operationAcquired()`](#13-operationacquired)
- [14. `operationReleased()`](#14-operationreleased)
- [15. `taskCreated()`](#15-taskcreated)
- [16. `taskCompleted()`](#16-taskcompleted)
- [17. `taskAborted()`](#17-taskaborted)
- [18. `taskFailed()`](#18-taskfailed)
- [19. `operationTag()`](#19-operationtag)
- [20. `shortId()`](#20-shortid)
- [21. `normalize()`](#21-normalize)


## Usage

Task classes, GUI workflows, and repository/storage helpers call `LvcDiagnostics` to emit log lines without each of them configuring a logger. Debug calls are gated by the `DEBUG_LOGGING` config, while `warn`, `error`, and `taskFailed` always reach the log; task lifecycle helpers route through the debug path, so a normal play session produces no per-task logging. The class is stateless and static-only; it may be invoked from the client thread, from the Litematica task scheduler, or from asynchronous JGit work, and log4j provides the synchronization. Handles observed in tags are read once per line and no handle is retained after the call.

---

## 1. Overview

`LvcDiagnostics` is the single logging entry point for the mod. It exists so that debug output can be turned on with one config option, kept visually distinct with a `[DEBUG] ` prefix, and correlated with the operation that produced it through a uniform tag. The prefix is added manually to the message rather than by log4j configuration, which is why debug lines are emitted at INFO level: they remain in the normal log once the config switch enables them instead of depending on a separate log-level setup.

Its second responsibility is the canonical operation tag. `operationTag` renders one line containing the shortened operation id, the operation name, and the absolute repository path, and every handle-aware helper (`debug`, `info`, and the operation/task lifecycle events) reuses that exact format. Because the tag is built from the `LvcOperationHandle` record and never from environment state, two lines from the same operation can be matched even when other operations interleave on other threads.

The class also fixes what must never be silent: `taskFailed` writes at ERROR with the exception attached, even when debug logging is off, so a failed scheduled task always leaves a stack trace. The logger itself is created from `LvcReference.MOD_ID`, which means it is the same `"gitmatica"` logger used by `Gitmatica.LOGGER`; log output from the entrypoint, diagnostics, and mixin audit therefore lands in one category.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcDiagnostics.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

```java
import java.nio.file.Path;
import java.util.Objects;
import java.util.UUID;
import org.apache.logging.log4j.LogManager;
import org.apache.logging.log4j.Logger;
import me.arnavpmr.lvc.config.LvcConfigs;
import me.arnavpmr.lvc.task.LvcOperationHandle;
```

- `java.nio.file.Path`  -  parameter type of `normalize`, which turns a repository directory into the tag text.
- `java.util.Objects`  -  null guard in `operationTag`.
- `java.util.UUID`  -  operation id type consumed by `shortId`.
- `org.apache.logging.log4j` (`LogManager`, `Logger`)  -  logger creation and the emission calls behind every helper.
- [`LvcConfigs`](config/LvcConfigs.md)  -  supplies `isDebugLoggingEnabled`, the cached `DEBUG_LOGGING` state.
- `LvcOperationHandle`  -  the operation identity (id, name, repository directory) that the handle-aware overloads tag.

---

## 3. Class Declaration

```java
public final class LvcDiagnostics
{
```

`final` with only static members and a private constructor: the class is a non-extendable namespace over a single logger, not a stateful diagnostics service.

---

## 4. Instance Fields

```java
private static final Logger LOGGER;
```

| Field | Type | Description |
|-------|------|-------------|
| `LOGGER` | `Logger` | Log4j logger named `"gitmatica"` (`LvcReference.MOD_ID`); created once at class initialization and shared by every helper. |

---

## 5. Constructor

```java
private LvcDiagnostics()
```

Empty and private; it only prevents instantiation. The logger field is initialized by the class initializer before any static method can run.

---

## 6. `isDebugEnabled()`

```java
public static boolean isDebugEnabled()
```

Delegates to `LvcConfigs.isDebugLoggingEnabled()`, which returns a cached `boolean` field rather than reading the config file. `LvcConfigs.init()` calls `updateDebugLogging()` and registers a value-change callback on `Generic.DEBUG_LOGGING`, so the value tracks the option at runtime; this method therefore costs a field read and can be called on hot paths.

---

## 7. `debug()` (String)

```java
public static void debug(String message, Object... args)
```

The cheapest debug path. It reads `isDebugEnabled()` first and returns without touching log4j when the option is off. When it is on, the message prefix is concatenated (`"[DEBUG] " + message`) and passed to `LOGGER.info` together with `args`; log4j performs `{}` substitution, and its usual rule of treating a trailing throwable argument as the exception applies. This overload does not add an operation tag.

---

## 8. `debug()` (LvcOperationHandle)

```java
public static void debug(LvcOperationHandle handle, String message, Object... args)
```

Same gate as the plain overload, but the tag has to be inserted ahead of the caller's arguments, so the method allocates `Object[args.length + 1]`, writes `operationTag(handle)` into index 0, and copies the caller's array into indexes 1 through `args.length` with `System.arraycopy`. It then logs `"[DEBUG] {} " + message` at INFO; the leading `{}` is filled by the tag and the caller's placeholders are filled by the shifted arguments. Because the tag is computed only after the debug check, a disabled config costs no path normalization.

---

## 9. `info()` (String)

```java
public static void info(String message, Object... args)
```

Unconditional INFO emission with no prefix and no operation tag. It is used for milestones that should survive in a normal log without debug logging, such as deleting a project repository or reporting the result of a remote apply, and deliberately bypasses the debug config.

---

## 10. `info()` (LvcOperationHandle)

```java
public static void info(LvcOperationHandle handle, String message, Object... args)
```

Unconditional INFO emission with the operation tag prepended through a `{}` placeholder. The tagged argument array is built before logging regardless of the debug option, because the line is always emitted; the tag therefore appears even when `debug` output is disabled.

---

## 11. `warn()`

```java
public static void warn(String message, Object... args)
```

Direct `LOGGER.warn(message, args)`, never gated. `LvcGuiMessages.showTaskError` uses it to record the operation, fallback key, `expected` flag, reason, friendly key, and raw exception summary while the player sees only the translated text.

---

## 12. `error()`

```java
public static void error(String message, Object... args)
```

Direct `LOGGER.error(message, args)`, never gated, with no tag and no prefix. It is the general error channel; task failures use `taskFailed` instead so the throwable is attached.

---

## 13. `operationAcquired()`

```java
public static void operationAcquired(LvcOperationHandle handle)
```

Emits `operation acquired {}` through the plain `debug(String, Object...)` overload with `operationTag(handle)` as the only argument. Silent unless debug logging is enabled; there is no separate state change or bookkeeping.

---

## 14. `operationReleased()`

```java
public static void operationReleased(LvcOperationHandle handle)
```

Emits `operation released {}` through the plain debug overload with the formatted tag. Silent unless debug logging is enabled, and it pairs with `operationAcquired` so debug logs show the operation's lifetime.

---

## 15. `taskCreated()`

```java
public static void taskCreated(LvcOperationHandle handle, String taskName)
```

Emits `task created {} task={}` through the plain debug overload with the tag and the task name. Silent unless debug logging is enabled; it records that the scheduler accepted a task for the operation.

---

## 16. `taskCompleted()`

```java
public static void taskCompleted(LvcOperationHandle handle, String taskName)
```

Emits `task completed {} task={}` through the plain debug overload. Silent unless debug logging is enabled; successful completion is not logged at INFO.

---

## 17. `taskAborted()`

```java
public static void taskAborted(LvcOperationHandle handle, String taskName)
```

Emits `task aborted {} task={}` through the plain debug overload. Silent unless debug logging is enabled; cancellation is intentionally distinct from `taskFailed` and carries no throwable.

---

## 18. `taskFailed()`

```java
public static void taskFailed(LvcOperationHandle handle, String taskName, Exception failure)
```

Always logs at ERROR -- this method does not consult `isDebugEnabled`. The format string has two `{}` placeholders, filled by `operationTag(handle)` and `taskName`, and `failure` is passed as the trailing argument so log4j prints the exception and its stack trace instead of substituting it. A failure is therefore visible in any log configuration.

---

## 19. `operationTag()`

```java
public static String operationTag(LvcOperationHandle handle)
```

Null-checks `handle` with `Objects.requireNonNull(handle, "handle")`, then concatenates the literal pieces: `"op="`, `shortId(handle.id())`, `" name=\""`, `handle.name()`, `"\" repo=\""`, `normalize(handle.repositoryDirectory())`, and a closing quote. Nothing is escaped, so an operation name containing quotes would appear verbatim in the log line; names are mod-defined constants, not player input. The repository directory is read from the handle on every call, so a handle created for a deleted or moved directory still formats the path it recorded.

---

## 20. `shortId()`

```java
private static String shortId(UUID id)
```

Calls `id.toString()` and takes `substring(0, 8)`. A UUID's canonical text always has at least eight characters, so the substring cannot fail for a non-null id; a null id throws `NullPointerException`, which is acceptable because `operationTag` already rejected a null handle and `LvcOperationHandle` rejects a null id at construction.

---

## 21. `normalize()`

```java
private static String normalize(Path path)
```

Converts the path with `toAbsolutePath().normalize().toString()`. Absolute-path resolution uses the process working directory and performs no existence check, and normalization only removes redundant `.`/`..` segments -- it does not resolve symlinks. A null path throws `NullPointerException`; `LvcOperationHandle` guarantees the stored path is non-null.
